# Sentinel AI — Database Design

Status: **Phase 0 proposal.** Tables are created incrementally by the phase that needs them; this is the target shape.

## 1. Design decisions

1. **Postgres is the source of truth for every state machine.** Redis/BullMQ deliver work; they never hold state we cannot rebuild. ([ADR-0004](decisions/0004-postgres-as-source-of-truth-for-jobs-and-events.md))
2. **UUIDv7 primary keys**, generated in the application. Time-ordered, so B-tree inserts stay local like a serial, while IDs stay unguessable in URLs. Exception: `scan_events.id` is a `bigserial` because SSE needs a strictly increasing cursor.
3. **Enums as Postgres enums**, mirrored from `as const` objects in `shared/domain`, so the database rejects an invalid status even if application code is wrong.
4. **`user_id` is denormalised onto `scans`** (it is derivable through `repositories`) so every ownership check is a single indexed predicate. Child tables (`findings`, `scan_events`, …) are always reached through a scan the user owns.
5. **Append-only history** for `agent_steps`, `tool_executions`, `scan_events`, `audit_logs`: no updates, no deletes from application code. The worker's DB role enforces it ([ADR-0003](decisions/0003-shared-schema-and-restricted-worker-db-role.md)).
6. **Status changes are conditional updates** (`UPDATE … SET status = $new WHERE id = $id AND status = ANY($allowedFrom)`). Zero rows updated means someone else got there first; the caller treats it as a lost race, not an error.
7. **`timestamptz` everywhere**, set by the database (`now()`), never the client.
8. **JSONB only for genuinely open-ended payloads** (tool input/output, event payloads, model content blocks), always validated by a Zod schema on write and read. Anything we filter or join on is a real column.

## 2. Entity relationships

```mermaid
erDiagram
  users ||--o{ sessions : has
  users ||--o{ repositories : owns
  users ||--o{ scans : owns
  users ||--o{ audit_logs : "actor of"
  repositories ||--o{ scans : "scanned by"
  scans ||--o{ agent_runs : "executed by"
  scans ||--o{ findings : produces
  scans ||--o{ scan_events : emits
  scans ||--o{ approval_requests : raises
  agent_runs ||--o{ agent_steps : "consists of"
  agent_steps ||--o{ tool_executions : "calls"
  tool_executions ||--o{ findings : "evidence for"
  approval_requests }o--|| tool_executions : "gates"
  evaluation_runs ||--o{ evaluation_case_results : contains
  evaluation_case_results }o--o| agent_runs : "records"
```

## 3. Tables

Columns marked † are not null. Every table also has `created_at† timestamptz default now()`.

### users
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| github_user_id† | bigint unique | stable GitHub identity |
| github_login† | text | display only; can change |
| display_name | text | |
| avatar_url | text | |
| updated_at† | timestamptz | |

### sessions
Not in the original list; required by cookie auth.
| Column | Type | Notes |
|---|---|---|
| id† | text PK | SHA-256 of the cookie token — the raw token is never stored |
| user_id† | uuid FK → users on delete cascade | |
| expires_at† | timestamptz | |
| last_seen_at† | timestamptz | idle timeout |
| user_agent, ip | text | for the settings page / audit |

Index: `(user_id)`, `(expires_at)` for cleanup.

### repositories
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| user_id† | uuid FK → users | owner |
| github_repo_id† | bigint | survives renames |
| owner† / name† | text | validated `^[A-Za-z0-9-_.]{1,100}$` |
| default_branch† | text | |
| visibility† | enum `public, private` | |
| authorization_confirmed_at† | timestamptz | the user's assertion (assumption 3) |
| archived_at | timestamptz | soft delete keeps scan history |
| metadata_refreshed_at† | timestamptz | |

Unique: `(user_id, github_repo_id)`. Index: `(user_id, archived_at)`.

### scans
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | also the BullMQ job ID |
| user_id† | uuid FK → users | denormalised owner |
| repository_id† | uuid FK → repositories | |
| requested_ref† | text | what the user typed (branch/tag/SHA) |
| commit_sha† | char(40) | `CHECK (commit_sha ~ '^[0-9a-f]{40}$')`; immutable after insert |
| status† | enum `scan_status` | see §4 |
| cancel_requested_at | timestamptz | |
| failure_reason | enum `scan_failure_reason` | e.g. `repository_too_large`, `budget_exhausted`, `model_refusal`, `internal` |
| config† | jsonb | budgets + model snapshot taken at creation, so later config changes don't alter a running scan |
| report | jsonb | structured report, validated by shared schema |
| started_at, finished_at | timestamptz | |
| updated_at† | timestamptz | |

Indexes: `(user_id, created_at desc)` for history; `(repository_id, created_at desc)`; partial `(status, created_at) where status in ('pending','running','awaiting_approval')` for the reconciler and active-scan cap.

### agent_runs
One execution attempt of the agent for a scan. A worker restart **resumes** the same run; a new run is created only if a run fails in a way that cannot be resumed and the scan still has retry budget.
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| scan_id† | uuid FK → scans | |
| attempt† | int | 1-based; unique with `scan_id` |
| status† | enum `agent_run_status` | see [AGENT_RUNTIME.md §3](AGENT_RUNTIME.md#3-agent-run-state-machine) |
| model† | text | e.g. `claude-opus-5-5`; or `mock:<script>` |
| system_prompt_hash† | text | the frozen prompt + tool set; resume refuses to continue if it changed |
| limits† | jsonb | token/cost/tool/time/retry limits |
| usage† | jsonb | running totals: input, output, cache read/write tokens, cost micros, tool calls, retries |
| last_step_seq† | int | the checkpoint: highest fully persisted step |
| lease_owner | text | worker ID holding the run |
| lease_expires_at | timestamptz | |
| stop_reason | text | `completed`, `budget_exhausted:<kind>`, `cancelled`, `error:<code>` |
| started_at, finished_at | timestamptz | |

Unique: `(scan_id, attempt)`; partial unique `(scan_id) where status not in (terminal states)` — at most one live run per scan.

### agent_steps
One model turn and its consequences. Append-only.
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| agent_run_id† | uuid FK → agent_runs | |
| seq† | int | unique with `agent_run_id` |
| kind† | enum `model_turn, tool_results, system_notice` | mirrors the message the step appended |
| request_message† | jsonb | the message appended to the conversation by this step, stored verbatim so resume is byte-identical |
| response_content | jsonb | the assistant content blocks exactly as returned (including opaque thinking blocks with empty text and their signature) |
| stop_reason | text | `tool_use`, `end_turn`, `refusal`, `max_tokens`, … |
| decision_summary | text | short, structured "why" the model supplied in its tool call — not reasoning |
| usage | jsonb | per-call tokens and cost |
| duration_ms | int | |

### tool_executions
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| agent_run_id† | uuid FK | |
| agent_step_id† | uuid FK → agent_steps | the step whose `tool_use` requested it |
| tool_use_id† | text | from the model; unique with `agent_run_id` → idempotent recording |
| tool_name† | text | |
| input† | jsonb | validated arguments |
| policy_decision† | enum `allowed, denied, requires_approval` | |
| status† | enum `pending, running, succeeded, failed, denied, skipped` | |
| output | jsonb | redacted, size-capped |
| error_code | text | |
| attempt† | int | |
| started_at, finished_at | timestamptz | |

### findings
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| scan_id† | uuid FK | |
| tool_execution_id | uuid FK | the scanner run or `record_finding` call that produced it |
| fingerprint† | text | hash of (source rule, normalised path, normalised evidence); unique with `scan_id` → dedupe |
| title† | text | |
| severity† | enum `critical, high, medium, low, info` | |
| category† | text | from a fixed list in shared |
| cwe_id | text | `^CWE-\d+$`, checked against shared list |
| vulnerability_ids | text[] | CVE/GHSA — **only** from scanner output |
| file_path | text | relative to repo root |
| line_start, line_end | int | |
| evidence† | text | redacted snippet |
| explanation† | text | |
| remediation† | text | |
| confidence† | enum `high, medium, low` | |
| source† | enum `semgrep, gitleaks, dependency_audit, ai` | |
| kind† | enum `deterministic, ai_inferred` | derived from source; a column so it can be filtered |
| evidence_verified† | bool | AI findings: path/line/substring check passed |
| ai_assessment | jsonb | the model's triage of a scanner finding (note, suggested severity, confidence) via `annotate_finding`; scanner columns are never changed |
| review_status† | enum `open, confirmed, false_positive, accepted_risk` | default `open` |
| reviewed_by, reviewed_at | | |

Indexes: unique `(scan_id, fingerprint)`; `(scan_id, severity)`; `(scan_id, review_status)`.

### approval_requests
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| scan_id† | uuid FK | |
| agent_run_id† | uuid FK | |
| tool_execution_id† | uuid FK unique | the gated call |
| policy_rule† | text | which rule required approval |
| operation† | jsonb | server-rendered description: tool, validated args |
| model_justification | text | shown separately, labelled as model-written |
| status† | enum `pending, approved, denied, expired, cancelled` | |
| decided_by | uuid FK → users | |
| decided_at | timestamptz | |
| expires_at† | timestamptz | |

Partial index `(expires_at) where status = 'pending'` for the expiry sweeper; partial unique `(scan_id) where status = 'pending'` — one open question at a time per scan.

### scan_events
Append-only feed behind SSE.
| Column | Type | Notes |
|---|---|---|
| id† | bigserial PK | SSE event ID / cursor |
| scan_id† | uuid FK | |
| type† | text | discriminator from shared `ScanEvent` union |
| payload† | jsonb | validated by that union |

Index `(scan_id, id)`.

### evaluation_runs
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| suite† | text | e.g. `core`, `prompt-injection` |
| provider† | text | `mock` or a model ID |
| git_sha† | char(40) | code version evaluated |
| status† | enum `running, completed, failed` | |
| metrics† | jsonb | aggregate metrics (shared schema) |
| started_at†, finished_at | | |

### evaluation_case_results
Not in the original list; per-fixture rows make the dashboard drill-down possible.
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| evaluation_run_id† | uuid FK | |
| case_id† | text | fixture name |
| agent_run_id | uuid FK | if run through the DB-backed runtime |
| passed† | bool | |
| metrics† | jsonb | TP/FP/FN, tool accuracy, tokens, cost, duration |

### audit_logs
| Column | Type | Notes |
|---|---|---|
| id† | uuid PK | |
| actor_type† | enum `user, worker, system` | |
| actor_user_id | uuid FK | |
| action† | text | `repository.registered`, `scan.created`, `approval.decided`, `policy.violation`, `auth.login`, … |
| target_type, target_id | text, uuid | |
| request_id | text | correlates with logs |
| ip | inet | |
| details† | jsonb | redacted |

Index `(actor_user_id, created_at desc)`, `(target_type, target_id)`.

## 4. State transitions

### scan_status

```mermaid
stateDiagram-v2
  [*] --> pending: API creates
  pending --> running: worker claims
  pending --> cancelled: user cancels
  running --> awaiting_approval: tool needs approval
  awaiting_approval --> running: approved / denied / expired → resume job
  awaiting_approval --> cancelled: user cancels
  running --> completed: run finishes (incl. budget-exhausted partial report)
  running --> failed: unrecoverable error or retries exhausted
  running --> cancelled: worker honours cancel request
  completed --> [*]
  failed --> [*]
  cancelled --> [*]
```

Allowed transitions live in `shared/domain/scan-state.ts` as a single `as const` table; both the backend and worker use it to build the `WHERE status = ANY(…)` guard, and a unit test enumerates every pair.

## 5. Transaction boundaries

Every row below commits in **one transaction**; side effects outside Postgres happen **after** commit.

| Operation | In the transaction | After commit |
|---|---|---|
| Register repository | insert `repositories`, `audit_logs` | — |
| Create scan | insert `scans(pending)`, `scan_events(scan.created)`, `audit_logs` | enqueue job; publish |
| Claim scan | `scans` pending→running; insert `agent_runs`; event | publish |
| Persist model turn | insert `agent_steps`; update `agent_runs.usage, last_step_seq` | publish |
| Persist tool result | upsert `tool_executions` by `(agent_run_id, tool_use_id)`; insert `findings … on conflict (scan_id, fingerprint) do nothing`; insert tool-results `agent_steps`; update `last_step_seq`; event | publish |
| Request approval | insert `approval_requests`; `tool_executions` status; `scans` running→awaiting_approval; event; audit | complete BullMQ job; publish |
| Decide approval | `approval_requests` pending→approved/denied (conditional); event; audit | enqueue resume job |
| Cancel | set `cancel_requested_at`; if pending/awaiting → `cancelled` + cancel open approval; event; audit | remove job; publish cancel signal |
| Finish run | `agent_runs` → terminal; `scans` → terminal + `report`; event | publish; delete workspace |

The enqueue-after-commit gap (failure scenario 1) is closed by the reconciler rather than a transactional outbox: `jobId = scanId` makes re-enqueueing idempotent, so a periodic "enqueue every `pending` scan older than 30 s" is enough and needs no extra table.

## 6. Data retention

- Workspaces: deleted when the run ends; a sweeper removes any older than 1 hour.
- `agent_steps.response_content` and tool outputs: kept with the scan; deleted with it.
- Deleting a repository soft-archives it; hard delete of a user cascades through everything they own.
