# Sentinel AI — API Contracts

Status: **Phase 0 proposal.** Every request and response body is a Zod schema in `shared/src/api/`; the backend validates against it and the frontend parses responses with it. This document lists the surface; the schemas are the contract.

## Conventions

- Base path `/api`. JSON only (`content-type: application/json` required on bodies).
- Auth: httpOnly session cookie. Mutating requests also require an `Origin` matching the configured app origin.
- IDs are UUIDv7 strings. Timestamps are ISO-8601 UTC.
- Lists are cursor-paginated: `?limit=25&cursor=<opaque>` → `{ items, nextCursor }`.
- Errors: `{ error: { code: string, message: string, requestId: string, details?: unknown } }`. `code` values are a shared enum (`validation_failed`, `not_found`, `conflict`, `rate_limited`, `unauthenticated`, `forbidden`, `unavailable`, `internal`). Other users' resources return `404 not_found`, never `403`.
- Every response carries `x-request-id`.

## Health

| Method | Path | Notes |
|---|---|---|
| GET | `/health/live` | Process is up |
| GET | `/health/ready` | Postgres and Redis reachable |

## Auth (Phase 2)

| Method | Path | Notes |
|---|---|---|
| GET | `/api/auth/github` | Starts OAuth (state + PKCE stored server-side) |
| GET | `/api/auth/github/callback` | Creates session, redirects to app |
| GET | `/api/auth/me` | Current user or 401 |
| POST | `/api/auth/logout` | Revokes session |

## Repositories

| Method | Path | Body / query | Response |
|---|---|---|---|
| POST | `/api/repositories` | `{ url, authorizationConfirmed: true }` | `201 Repository` — `409` if already registered |
| GET | `/api/repositories` | pagination | `{ items: Repository[] }` |
| GET | `/api/repositories/:id` | | `Repository` |
| GET | `/api/repositories/:id/refs` | `?query=` | `{ branches: Ref[] }` for the scan form |
| POST | `/api/repositories/:id/refresh` | | `Repository` |
| DELETE | `/api/repositories/:id` | | `204` (archives) |

`url` must match `^https://github\.com/[A-Za-z0-9-]{1,39}/[A-Za-z0-9-_.]{1,100}/?$`. The server parses owner/name and constructs the GitHub API URL itself.

## Scans

| Method | Path | Body / query | Response |
|---|---|---|---|
| POST | `/api/scans` | `{ repositoryId, ref }` | `201 Scan` with resolved `commitSha` |
| GET | `/api/scans` | `?repositoryId&status&cursor` | `{ items: ScanSummary[] }` |
| GET | `/api/scans/:id` | | `Scan` (status, timings, usage, report if done) |
| POST | `/api/scans/:id/cancel` | | `202 Scan` — idempotent |
| GET | `/api/scans/:id/timeline` | | `ScanEvent[]` (the same events SSE sends, for non-live views) |
| GET | `/api/scans/:id/report` | | `Report` |

## Live events (SSE)

`GET /api/scans/:id/events` — `text/event-stream`.

```
id: 1042
event: tool.finished
data: {"type":"tool.finished","scanId":"…","at":"…","tool":"read_file","durationMs":38,"status":"succeeded"}
```

- Replays from `Last-Event-ID` (header or `?after=`), then streams live.
- `: heartbeat` comment every 15 s.
- The stream ends with a `scan.finished` event when the scan reaches a terminal state.
- `data` is the shared `ScanEvent` discriminated union.

## Findings

| Method | Path | Body / query | Response |
|---|---|---|---|
| GET | `/api/scans/:id/findings` | `?severity&kind&reviewStatus&cursor` | `{ items: Finding[] }` |
| GET | `/api/findings/:id` | | `Finding` with source tool execution summary |
| PATCH | `/api/findings/:id` | `{ reviewStatus }` | `Finding` |

## Approvals

| Method | Path | Body | Response |
|---|---|---|---|
| GET | `/api/approvals` | `?status=pending` | `{ items: ApprovalRequest[] }` across the user's scans |
| GET | `/api/approvals/:id` | | `ApprovalRequest` |
| POST | `/api/approvals/:id/decision` | `{ decision: 'approve' \| 'deny', note? }` | `ApprovalRequest` — `409` if already decided or expired |

## Evaluations (Phase 7)

| Method | Path | Response |
|---|---|---|
| GET | `/api/evaluations` | `{ items: EvaluationRunSummary[] }` |
| GET | `/api/evaluations/:id` | `EvaluationRun` with case results |
| POST | `/api/evaluations/import` | Admin-only; accepts an evals JSON report |

## Rate limits

Defaults in [THREAT_MODEL §8](THREAT_MODEL.md#8-rate-limits-and-budgets-starting-values). Exceeding one returns `429 rate_limited` with `retry-after`.
