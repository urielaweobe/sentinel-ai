# Sentinel AI — Architecture

Status: **Phase 0 proposal, awaiting review.** Nothing here is implemented yet.

Related documents:

- [THREAT_MODEL.md](THREAT_MODEL.md) — trust boundaries, threats, controls
- [DATABASE.md](DATABASE.md) — schema, indexes, state transitions, transactions
- [AGENT_RUNTIME.md](AGENT_RUNTIME.md) — agent loop, state machine, tools, budgets, checkpoints
- [API.md](API.md) — HTTP and SSE contracts
- [ROADMAP.md](ROADMAP.md) — phased plan and progress
- [decisions/](decisions/) — architecture decision records (ADRs)

---

## 1. What the system does

A developer registers a GitHub repository they are authorised to review, picks a branch or commit, and starts a scan. Sentinel pins the scan to an immutable commit SHA, downloads that snapshot into an isolated workspace, and runs an agent that combines deterministic scanners (Semgrep, Gitleaks, a dependency auditor) with LLM-assisted analysis. The developer watches progress live, approves any sensitive step the agent asks for, and reviews the resulting findings and report.

## 2. Requirements

### 2.1 Functional

| ID | Requirement |
|---|---|
| F1 | Users sign in and only ever see their own repositories, scans and findings. |
| F2 | Register a public GitHub repository by URL; validate the URL and fetch metadata (default branch, visibility, size). |
| F3 | Start a scan on a branch or commit; the server resolves it to a 40-character commit SHA and stores that, never the branch name alone. |
| F4 | Scans move through `pending → running ⇄ awaiting_approval → completed / failed / cancelled`. |
| F5 | Live progress over SSE: steps completed, current activity, retries, errors, pending approvals. Reconnecting clients miss nothing. |
| F6 | Cancel a scan at any non-terminal state. |
| F7 | The agent plans, selects allowlisted tools, executes them within budgets, and stops on completion or a limit. |
| F8 | Sensitive operations pause the scan until a human approves or denies them. |
| F9 | Findings carry the fields in [DATABASE.md §findings](DATABASE.md#findings), with deterministic and AI-inferred findings distinguished, and AI evidence verified against the snapshot. |
| F10 | Generate a structured report per scan. |
| F11 | Run an evaluation suite against labelled fixtures and show the results in the dashboard. |
| F12 | Private repositories via a scoped GitHub App installation (later phase). |

### 2.2 Non-functional

| Area | Target |
|---|---|
| Security | Repository content, tool output and model output are untrusted. Read-only by default. Credentials never reach the browser, the model, or scanner containers. |
| Reliability | A worker crash loses at most the in-flight step; the scan resumes from its last checkpoint. Job processing is idempotent. Retries are bounded. |
| Cost control | Every agent run has hard limits on tokens, cost, wall-clock time, tool calls and retries, enforced in code, not in the prompt. |
| Latency | SSE events visible in the browser within ~1 s of being recorded. |
| Observability | Structured JSON logs with request/scan/run IDs from Phase 1; OpenTelemetry traces and token/cost metrics in Phase 7. |
| Testability | The whole agent loop runs against a deterministic mock LLM; most tests make no paid API calls. |
| Accessibility | WCAG 2.2 AA for the dashboard; keyboard-operable; both themes meet contrast. |
| Portability | `docker compose up` plus `pnpm dev` gives a working local stack. |

### 2.3 Explicitly out of scope (for now)

- Modifying repositories, opening PRs, or auto-fixing code.
- Executing repository code, install scripts, build steps or tests.
- Multi-tenant organisations and team sharing (single-user ownership only).
- Languages beyond what Semgrep's and the dependency auditor's stock rules cover.

## 3. System context

```mermaid
flowchart LR
  user([Developer browser])
  subgraph sentinel[Sentinel AI]
    fe[frontend<br/>React SPA]
    api[backend<br/>Fastify API]
    worker[agent<br/>worker process]
    runner[scanner containers<br/>no network, read-only]
    pg[(PostgreSQL)]
    redis[(Redis<br/>BullMQ + pub/sub)]
    ws[(ephemeral<br/>workspace volume)]
  end
  gh[(GitHub API)]
  claude[(Claude API)]

  user -- HTTPS, session cookie --> fe
  fe -- REST + SSE --> api
  api -- read/write --> pg
  api -- enqueue, publish --> redis
  api -- repo metadata --> gh
  worker -- consume jobs, publish events --> redis
  worker -- restricted DB role --> pg
  worker -- tarball of pinned SHA --> gh
  worker -- Messages API --> claude
  worker -- launch with fixed argv --> runner
  worker -- extract snapshot --> ws
  runner -- read-only mount --> ws
```

### 3.1 Components and responsibilities

| Component | Owns | Does not |
|---|---|---|
| **frontend/** | Rendering, client-side validation (shared Zod schemas), server state via TanStack Query, UI-only state via Zustand (theme, timeline filters). | Hold secrets, enforce authorisation, talk to GitHub or Claude. |
| **backend/** | Authentication, authorisation, all user-facing writes, scan lifecycle transitions initiated by users (create, cancel, approve), enqueueing jobs, SSE fan-out, rate limiting, audit log, DB migrations. | Run the agent or scanners. |
| **agent/** | The agent runtime (as a library) and the worker process that consumes scan jobs: snapshot download, tool execution, scanner orchestration, checkpoints, events. | Serve HTTP to users. Read users or sessions tables. |
| **shared/** | Zod schemas for API contracts, domain types, enums/state machines, constants, Drizzle table definitions (server-only subpath export). | Contain runtime logic with side effects. |
| **evals/** | Fixture repositories with labels, the eval runner (imports the agent runtime as a library), metrics, JSON reports matching a shared schema. | Depend on the backend at runtime. |
| **infra/** | Docker Compose, Dockerfiles, scanner images, CI workflow sources. | — |
| **docs/** | This documentation, ADRs, roadmap. | — |

Why the agent is a library plus a thin worker: the evals harness and the tests drive the same loop in-process with a mock provider, while production drives it from BullMQ. One runtime, two entry points. See [ADR-0002](decisions/0002-custom-agent-loop-on-messages-api.md).

## 4. Key flows

### 4.1 Create and run a scan

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant A as API
  participant P as Postgres
  participant Q as Redis/BullMQ
  participant W as Worker
  participant G as GitHub
  participant C as Claude

  B->>A: POST /api/scans {repositoryId, ref}
  A->>G: resolve ref → commit SHA
  A->>P: tx: insert scan(pending) + scan_event + audit_log
  A->>Q: add job (jobId = scan id)
  A-->>B: 201 {scan}
  B->>A: GET /api/scans/:id/events (SSE)
  W->>Q: take job
  W->>P: tx: scan pending→running, create agent_run, event
  W->>G: download tarball for SHA (allowlisted host)
  W->>W: extract into workspace (size, path, symlink checks)
  loop until done or budget exhausted
    W->>C: messages.create (frozen system + tools, history)
    C-->>W: tool_use
    W->>W: validate args against Zod + policy
    W->>W: execute tool (scanner containers if needed)
    W->>P: tx: agent_step + tool_execution + findings + event
    W->>Q: publish wake-up on scan channel
    A-->>B: SSE event
  end
  W->>P: tx: run→succeeded, scan→completed, report, event
```

### 4.2 Pause for approval

When the agent requests a tool whose policy says `requiresApproval`, the worker persists an `approval_request`, moves the scan to `awaiting_approval`, and **finishes the BullMQ job** rather than holding a worker slot while a human decides. Approving or denying through the API records the decision and enqueues a resume job. Details in [AGENT_RUNTIME.md §6](AGENT_RUNTIME.md#6-human-in-the-loop-approval).

### 4.3 Cancellation

The API sets `cancel_requested_at`. A `pending` or `awaiting_approval` scan is cancelled immediately in the same transaction. A `running` scan is cancelled cooperatively: the worker checks between steps, aborts the in-flight Claude request with an `AbortSignal`, and kills any scanner container. A Redis message makes the worker notice within a second instead of at the next step boundary.

### 4.4 Live events (SSE)

Postgres is the source of truth for events; Redis pub/sub is only a wake-up signal.

1. Every state change writes a `scan_events` row (monotonic `bigserial` id) **in the same transaction** as the change.
2. After commit, the writer publishes `{scanId, eventId}` on `scan:{id}`.
3. The SSE handler, on connect, replays `scan_events where id > Last-Event-ID`, then subscribes and reads new rows each time it is woken.

A lost pub/sub message delays an event until the next one or the 15 s heartbeat poll; it never loses it. See [ADR-0004](decisions/0004-postgres-as-source-of-truth-for-jobs-and-events.md).

### 4.5 Recovery after a worker restart

BullMQ marks the job stalled once its lock expires and redelivers it. The new worker loads the agent run, rebuilds the conversation from persisted steps byte-for-byte, and continues from the last completed step. A tool call whose result was not persisted is executed again; that is safe because every tool is read-only and results are keyed by `(agent_run_id, tool_use_id)`, so it is recorded once. Details in [AGENT_RUNTIME.md §5](AGENT_RUNTIME.md#5-checkpoints-and-resume).

## 5. Failure scenarios

| # | Scenario | Detection | Behaviour |
|---|---|---|---|
| 1 | API commits the scan but crashes before enqueueing | Reconciler finds `pending` scans with no job older than 30 s | Re-enqueues; `jobId = scanId` makes duplicates no-ops |
| 2 | Worker crashes mid-step | BullMQ stalled-job check | Redelivered; resumes from checkpoint (§4.5) |
| 3 | Worker crashes after the Claude response but before persisting it | Same | Repeats the model call. The lost call's tokens are not recorded — a known gap, bounded to one call per crash |
| 4 | Same job delivered twice concurrently | Conditional `UPDATE … WHERE status = …` returns 0 rows; lease columns on `agent_runs` | Second worker exits without doing work |
| 5 | Claude API 429/5xx/overloaded | SDK error types | SDK retries (default 2), then the step retries with backoff up to the run's retry budget, then the run fails with a recorded reason |
| 6 | Claude returns `refusal` | `stop_reason` | Recorded as a step; retried on the server-side fallback model (enabled by default); if that also refuses, the run fails with reason `model_refusal` |
| 7 | Model emits invalid tool input or an unknown tool | Zod validation / registry lookup | Returned to the model as an `is_error` tool result; counts toward the tool-error budget |
| 8 | Scanner hangs or exhausts memory | Container timeout, OOM exit code | Container killed; tool result is an error; the scan continues with remaining tools |
| 9 | Repository too large or a zip bomb | Size from metadata; streaming byte and file-count caps during extraction | Scan fails early with `repository_too_large` |
| 10 | Approval never answered | `expires_at` on the approval | Treated as denied; the run continues without that operation |
| 11 | Budget exhausted mid-run | Budget check before each model call and tool call | Run stops with `budget_exhausted`; deterministic findings so far are kept; report marked partial |
| 12 | Redis unavailable | Health check, BullMQ connection errors | Scan creation returns 503; the API stays up for reads; SSE falls back to DB polling |
| 13 | Postgres unavailable | Health check | API returns 503; workers pause consumption |
| 14 | SSE client disconnects | — | Reconnects with `Last-Event-ID`; replay from DB |
| 15 | Prompt injection in repository content | Eval fixtures; tool policy rejects out-of-policy calls | Worst case is a worse report, not a privilege escalation — see the threat model |

## 6. Project structure

```
sentinel-ai/
├── CLAUDE.md                 project conventions for agents and humans
├── package.json              root scripts only (dev, typecheck, lint, test)
├── pnpm-workspace.yaml
├── biome.json
├── tsconfig.base.json        strict settings every package extends
├── frontend/                 Vite + React SPA
│   └── src/
│       ├── app/              router, providers, layout
│       ├── features/         repositories/, scans/, findings/, approvals/, evals/, settings/
│       ├── components/ui/    shadcn/ui components (generated, owned)
│       └── lib/              api client, query client
├── backend/                  Fastify API
│   ├── src/
│   │   ├── app.ts            buildApp() — used by server.ts and tests
│   │   ├── server.ts         listen()
│   │   ├── config.ts         Zod-validated env
│   │   ├── modules/          auth/, repositories/, scans/, approvals/, events/, evals/
│   │   │                     each: routes.ts (transport) + service.ts (logic) + __tests__/
│   │   └── plugins/          db, redis, auth, rate-limit, error handler
│   └── drizzle/              generated SQL migrations
├── agent/
│   └── src/
│       ├── runtime/          the loop, budgets, checkpoints — no BullMQ, no process globals
│       ├── llm/              LlmProvider interface; anthropic.ts and mock.ts
│       ├── tools/            registry + one file per tool
│       ├── policy/           allowlist, approval rules, path and redaction rules
│       ├── scanners/         container runner + output normalisers
│       ├── workspace/        tarball download and safe extraction
│       └── worker.ts         BullMQ consumer that drives runtime/
├── shared/
│   └── src/
│       ├── api/              request/response Zod schemas per endpoint
│       ├── domain/           enums, state machines, finding types
│       └── db/               Drizzle tables (exported via "@sentinel/shared/db", server-only)
├── evals/
│   ├── fixtures/<name>/      synthetic repos + labels.json
│   └── src/                  runner, metrics, report writer
├── infra/
│   ├── docker-compose.yml    postgres, redis (Phase 1); scanner images (Phase 4)
│   └── scanners/             pinned scanner Dockerfiles
└── docs/
```

Package names: `@sentinel/frontend`, `@sentinel/backend`, `@sentinel/agent`, `@sentinel/shared`, `@sentinel/evals`.

Where the Drizzle tables live is a judgement call explained in [ADR-0003](decisions/0003-shared-schema-and-restricted-worker-db-role.md): both the backend and the worker need them, and `shared/` is the only package both import.

## 7. Technology notes

Versions are chosen at the start of Phase 1 by checking each package's current stable release and peer-dependency ranges; nothing is pinned in this document on purpose.

| Choice | Why | Watch out for |
|---|---|---|
| Fastify | Schema-first routes, fast, good plugin model for auth/rate limiting. | Use a Zod type provider so the route schema *is* the shared Zod schema. |
| Drizzle | SQL-shaped, typed, generates plain SQL migrations you can review. | Migrations are generated, then reviewed and committed — never pushed straight to a database. |
| BullMQ | Retries, backoff, stalled-job recovery, job-ID dedupe on Redis. | It is the delivery mechanism, not the state store (ADR-0004). |
| SSE | One-directional server→client stream over plain HTTP; built-in reconnect with `Last-Event-ID`. | Browsers' `EventSource` cannot set headers — cookie auth works, bearer tokens do not. |
| TanStack Query + Zustand | Query owns server state; Zustand only for UI state. | Never copy query data into Zustand. |
| Anthropic TypeScript SDK | Official client; typed errors, retries, streaming helpers. | Model: `claude-opus-5-5` by default, configurable. Thinking cannot be disabled on it; forced `tool_choice` is rejected. See AGENT_RUNTIME §8. |
| Biome | One tool for lint + format; fast. | Fewer plugins than ESLint; React-hooks rules are covered. |

## 8. Assumptions

Please confirm or correct these — several change the design.

1. **Single-user ownership.** Each repository and scan belongs to one user; no orgs or sharing. Authorisation is "row belongs to the session's user".
2. **Sign-in via GitHub OAuth** with an httpOnly session cookie and sessions stored in Postgres. It is the natural identity for a GitHub-centric tool and makes Phase 4's private-repo access a smaller step. A local-only dev login is *not* planned unless you want one.
3. **"Authorised repository" means** the user asserts they may scan it (checkbox + audit log) for public repos; for private repos, authorisation is proven by the GitHub App installation in Phase 4.
4. **Repository snapshots come from the GitHub tarball endpoint** for the pinned SHA, not `git clone` — no hooks, no submodules, no LFS. Submodules are not scanned.
5. **Scanners run as Docker containers launched by the worker**, with no network, read-only mounts and resource limits. This means the worker can reach the Docker daemon, which is effectively root on the host — acceptable locally, documented as a production limitation with alternatives (THREAT_MODEL §6).
6. **Dependency audit uses OSV data**: the auditor runs offline against a database refreshed by a separate step with egress only to the OSV host, so the scanner container itself stays network-less. To be verified against the tool's current offline mode in Phase 4.
7. **One model per run**, `claude-opus-5-5` by default, chosen per scan from server config — not user-supplied free text.
8. **Size limits:** repositories up to 100 MB compressed / 20k files; single files read by the model up to 256 KB. Tunable config, starting values only.
9. **Local-first deployment.** Phase 8 documents deployment options; no cloud account is assumed.
10. **Node.js current Active LTS**, pnpm via Corepack, PostgreSQL and Redis current stable images.
