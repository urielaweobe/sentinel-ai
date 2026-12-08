# Sentinel AI — Agent Runtime

Status: **Phase 0 proposal.** Implemented in Phase 3 (loop, mock provider, checkpoints) and Phase 4 (real tools).

## 1. Shape of a run

A run has two parts, in this order:

1. **Baseline (deterministic, no model).** The worker downloads the snapshot and runs Gitleaks, the dependency audit and Semgrep with the default vendored rule pack. Their findings are normalised and recorded directly. The model cannot skip, suppress or alter this part — it is the main defence against prompt injection hiding known issues ([THREAT_MODEL L1](THREAT_MODEL.md#52-llm--and-content-specific-threats)).
2. **Investigation (agent loop).** The model receives the objective, repository metadata and a summary of baseline findings, submits a bounded plan, then uses allowlisted tools to triage scanner findings, look for issues scanners miss, and finally submits a structured report.

Both parts appear as steps on the live timeline.

## 2. The loop

```
load run (or create) → acquire lease → rebuild conversation from persisted steps
while true:
  check cancellation                        → cancelled
  check budgets (tokens, cost, time, calls) → budget_exhausted
  call model (frozen system + tools + history)
  persist assistant turn (step), update usage
  if stop_reason == refusal                 → fallback or failed(model_refusal)
  if stop_reason == end_turn without submit_report → nudge once via system message, else failed(no_report)
  for each tool_use (concurrently where independent):
    look up tool in registry              → unknown: error result
    validate input with Zod               → invalid: error result
    evaluate policy                       → denied: error result + audit
                                          → requires_approval: park (§6)
    execute with timeout + AbortSignal
    validate + redact + size-cap output
    persist tool_execution (+ findings)
  append ONE user message with every tool_result, persist as step, advance checkpoint
  if submit_report was called and accepted → finalising → succeeded
```

The loop is a plain async function in `agent/src/runtime/` with its collaborators injected: `LlmProvider`, `ToolRegistry`, `RunStore` (persistence), `EventSink`, `Clock`, `Policy`. The BullMQ worker, the tests and the evals harness each supply their own implementations.

## 3. Agent run state machine

```mermaid
stateDiagram-v2
  [*] --> initializing
  initializing --> baseline: snapshot ready
  initializing --> failed: snapshot error / too large
  baseline --> planning: scanners done (individual scanner failures recorded, not fatal)
  planning --> awaiting_model: plan accepted
  awaiting_model --> executing_tools: tool_use
  awaiting_model --> finalizing: submit_report accepted
  awaiting_model --> failed: refusal without fallback / retries exhausted
  executing_tools --> awaiting_model: all results persisted
  executing_tools --> paused: a call requires approval
  paused --> executing_tools: decision recorded (resume job)
  finalizing --> succeeded
  initializing --> cancelled
  baseline --> cancelled
  awaiting_model --> cancelled
  executing_tools --> cancelled
  paused --> cancelled
  awaiting_model --> budget_exhausted
  executing_tools --> budget_exhausted
  budget_exhausted --> [*]
  succeeded --> [*]
  failed --> [*]
  cancelled --> [*]
```

`planning` is not a separate model mechanism: it is the first model turn, which must call `submit_plan` (max 8 steps, each naming the tools it intends to use). The plan is shown on the timeline and recorded; it is advisory — the budgets, not the plan, bound the run.

Mapping to the user-facing scan status: `paused` ⇒ scan `awaiting_approval`; `succeeded` and `budget_exhausted` ⇒ `completed` (the latter with `report.partial = true`); `failed` ⇒ `failed` once run retries are exhausted; `cancelled` ⇒ `cancelled`; every other run state ⇒ `running`.

## 4. Tool registry

Each tool is one file exporting a definition:

```ts
type ToolDefinition<I, O> = {
  name: string
  description: string
  input: ZodType<I>          // converted to JSON Schema for the API; strict, no extra keys
  output: ZodType<O>         // tool output validated before it is recorded or shown to the model
  permission: ToolPermission // 'read_snapshot' | 'run_scanner' | 'write_finding' | 'control'
  timeoutMs: number
  execute(input: I, ctx: ToolContext): Promise<O>
}
```

`ToolContext` exposes only what a tool may touch: the workspace reader (path-checked, size-capped, redacting), the scanner runner, the finding recorder, and an `AbortSignal`. It does not expose the database, environment, network or the policy.

### 4.1 Initial tools

| Tool | Permission | Approval | Notes |
|---|---|---|---|
| `submit_plan` | control | — | Required first call |
| `get_repository_metadata` | read_snapshot | — | From GitHub metadata captured at scan creation |
| `list_files` | read_snapshot | — | Directory + optional glob; capped result count |
| `read_file` | read_snapshot | **Yes** for paths matching the sensitive-path rule (`.env*`, `*.pem`, `id_rsa*`, …) | Line ranges; 256 KB cap; output redacted |
| `list_scanner_findings` | read_snapshot | — | Baseline findings, filterable |
| `run_semgrep` | run_scanner | — | `ruleset` is an **enum** of rule packs vendored into the scanner image; no free-form args |
| `annotate_finding` | write_finding | — | Adds an AI triage note + suggested severity to a scanner finding; never edits the scanner fields |
| `record_finding` | write_finding | — | AI-inferred finding; evidence verified (§4.2) |
| `request_budget_extension` | control | **Always** | Human decides; the model cannot raise its own limits |
| `submit_report` | control | — | Structured report; ends the investigation |

Gitleaks and the dependency audit run only in the baseline: rerunning them yields nothing new.

### 4.2 Evidence verification for `record_finding`

Rejected unless **all** hold: `file_path` exists in the snapshot and passed the path policy; `line_start ≤ line_end ≤ file length`; `evidence` (whitespace-normalised) is a substring of those lines; `cwe_id`, if given, is in the shared CWE list; the input contains no CVE/GHSA identifiers (only scanners supply those). The rejection reason goes back to the model as an error result so it can correct itself, and counts toward the tool-error budget.

### 4.3 Policy

`agent/src/policy/` is plain data plus pure functions — easy to unit-test exhaustively:

- **Allowlist:** the registry is the allowlist. A name not in it is refused.
- **Path rules:** normalise → reject absolute, `..` segments, NUL bytes, symlinks, paths outside the workspace root, and the denylist (`.git/`).
- **Approval rules:** a list of `{ tool, when(input) → boolean, rule }` entries.
- **Redaction:** Gitleaks-compatible patterns plus high-entropy string detection, applied to every tool output before it is persisted or shown to the model.

Policy is loaded at run start and never reachable from a tool or the conversation.

## 5. Checkpoints and resume

**The persisted conversation is the checkpoint.** Every message appended to the conversation is persisted as an `agent_steps` row *before* the next model call, stored verbatim (`request_message` for what we send, `response_content` for what the model returned). `agent_runs.last_step_seq` advances in the same transaction.

Resume:

1. Acquire the lease (`UPDATE agent_runs SET lease_owner = $me, lease_expires_at = now() + 60 s WHERE id = $run AND (lease_expires_at < now() OR lease_owner = $me)`). Renewed every 20 s.
2. Check `system_prompt_hash` matches the current build; if not, fail the run with `incompatible_resume` rather than continue a conversation under different rules.
3. Rebuild `messages` from steps `1..last_step_seq` in order.
4. If the last step is an assistant turn with `tool_use` blocks, look up `tool_executions` by `tool_use_id`: reuse recorded results, execute only the missing ones, then append the single tool-results message.
5. Continue the loop.

Why it must be byte-identical: on the current Claude models each thinking block is cryptographically bound to the conversation prefix that produced it. Editing, reordering or dropping earlier turns — or rebuilding the system prompt or tool list mid-run — invalidates later thinking blocks and can be rejected with a 400. So the conversation is **append-only**: the system prompt and tool set are frozen at run start, operator notices (budget warnings, "you must submit a report now") are appended as mid-conversation `role: "system"` messages instead of edits, and nothing is ever trimmed client-side. If a run ever needs context reduction, it uses the API's server-side context editing, not client-side snipping.

Persisting thinking blocks does not mean storing reasoning: with the API's default `display: "omitted"` their text is empty and only an opaque signature is kept, which the API needs to accept the history back.

**Idempotency summary:** model calls are at-least-once (a crash between response and persist repeats one call); tool executions are at-least-once and read-only; recording is exactly-once via `(agent_run_id, tool_use_id)` and `(scan_id, fingerprint)` uniqueness.

**Retries:** a failed model call retries with exponential backoff and jitter (SDK retries first, then ours) up to the per-step and per-run retry limits. A failed tool call is returned to the model as an error result — the model decides whether to try something else; the runtime never blindly re-runs a deterministic failure. A run that dies in a non-resumable way (e.g. `incompatible_resume`) may be retried as a new `agent_run` attempt if the scan's attempt budget (default 2) allows.

## 6. Human-in-the-loop approval

1. Policy returns `requires_approval` for a call. Other calls in the same assistant turn execute normally and their results are persisted. If several calls in one turn need approval, they are asked one at a time.
2. In one transaction: `approval_requests(pending)`, the gated `tool_executions` row as `pending`, scan → `awaiting_approval`, run → `paused`, event.
3. The worker finishes the BullMQ job and releases the lease. No worker slot is held while a human decides.
4. The user approves or denies. The API records it and enqueues a resume job (`jobId = resume:{approvalId}` — idempotent).
5. On resume, the gated call executes (approved) or becomes an error result "denied by reviewer" / "approval expired" (denied/expired). Then the single tool-results message is appended and the loop continues.

The approval card shows the server-rendered operation and the triggering rule; the model's justification is shown separately and labelled as model-written.

## 7. Budgets

Limits are fixed in `scans.config` at creation and copied to `agent_runs.limits`. Checked **before** every model call and tool call:

| Budget | Check |
|---|---|
| Tokens | `used + max_tokens_for_next_call ≤ limit` |
| Cost | `used_cost + worst_case_cost(next_call) ≤ limit`, priced from a per-model price table in config (input, output, cache read, cache write) |
| Tool calls | count of executed tool calls |
| Wall clock | elapsed since `started_at`, excluding time paused for approval |
| Retries | per step and per run |

At 80 % of any budget a system message tells the model how much remains and to start concluding. At the limit the run stops with `budget_exhausted:<kind>`; baseline findings and any accepted AI findings are kept, and a partial report is generated deterministically from them.

## 8. Claude API usage

Verified against the current Claude API reference as of December 2026; re-checked when Phase 3 starts.

- **Manual loop on the Messages API** via the official TypeScript SDK — not the SDK's tool runner and not Managed Agents, because we need approval pauses, per-call persistence and policy checks between every step ([ADR-0002](decisions/0002-custom-agent-loop-on-messages-api.md)).
- **Model:** `claude-opus-5-5` by default, from server config.
- **Thinking:** adaptive. It cannot be disabled on this model; depth is controlled with `output_config.effort`. We set effort explicitly (starting at `high` for this agentic work; the model's default is `medium`) and tune it with evals in Phase 7. Thinking display stays at the default `omitted`.
- **Tool choice:** `auto` only — forcing a specific tool is rejected by this model. Tools use `strict: true` so the API guarantees schema-valid input; we still validate with Zod because the server is the boundary, not the API.
- **Streaming** with `finalMessage()` to avoid HTTP timeouts on long turns.
- **Parallel tool calls** allowed; all results go back in one user message.
- **Refusals:** check `stop_reason` before reading content. Server-side fallback is enabled so a refusal can be retried on the fallback model; usage is priced per the model that actually answered.
- **Prompt caching:** the frozen system prompt + tools are a stable prefix with a cache breakpoint; `cache_read_input_tokens` is tracked in usage and cost.

## 9. LLM provider abstraction and mock

```ts
interface LlmProvider {
  readonly model: string
  createMessage(req: ProviderRequest, signal: AbortSignal): Promise<ProviderResponse>
}
```

Request and response types are the SDK's own message types, so the mock cannot drift from the real shape. The **mock provider** is driven by a script: an ordered list of turns, each a function from "the tool results just received" to "the assistant content to return". Scripts live next to the eval fixtures, so a fixture can deterministically exercise: a happy path, invalid tool input, an unknown tool, a policy violation, an approval, a refusal, a budget exhaustion, and a crash-and-resume. No test except an opt-in eval suite calls the real API.

## 10. Events

Every runtime transition emits a typed event (`shared/domain/scan-events.ts`, a discriminated union): `run.started`, `baseline.scanner.started|finished|failed`, `plan.submitted`, `model.turn.started|finished`, `tool.started|finished|failed|denied`, `approval.requested|decided`, `budget.warning`, `finding.recorded`, `run.retrying`, `run.finished`. The timeline renders these; it never sees prompts, raw tool outputs or thinking blocks.
