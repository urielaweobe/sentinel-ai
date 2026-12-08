# ADR-0003: Drizzle schema in `shared`, restricted DB role for the worker

- Status: Proposed
- Date: 2026-12-08

## Context

Both the API and the worker read and write Postgres. The worker processes untrusted repository content and talks to the model; if it were compromised it should not be able to read other users' sessions or accounts.

## Decision

1. Drizzle table definitions live in `shared/src/db/`, exported only through the `@sentinel/shared/db` subpath. The backend owns migrations (`backend/drizzle/`) and runs them.
2. The worker connects as a separate Postgres role, `sentinel_worker`, created by a migration, with grants limited to what it needs: `SELECT` on `repositories`, `scans`, `agent_runs`, `agent_steps`, `tool_executions`, `findings`, `approval_requests`; `UPDATE` on `scans`, `agent_runs`, `tool_executions`, `approval_requests` (status and lease columns) and `findings.ai_assessment`; `INSERT` on `agent_runs`, `agent_steps`, `tool_executions`, `findings`, `approval_requests`, `scan_events`, `audit_logs`. No access to `users` or `sessions`; no `DELETE` anywhere.

## Alternatives

- **Worker calls the API over an internal HTTP interface** — strongest boundary (the worker holds no DB credentials) but adds an internal auth scheme, latency on every step, and a second set of endpoints to maintain. Overkill now; the DB role gives most of the benefit.
- **Schema owned by `backend`, imported by `agent`** — makes the worker depend on the API package, coupling two independently deployed apps.

## Consequences

- One schema definition, type-checked against both consumers.
- Grants must be updated in a migration whenever the worker needs a new table; an integration test asserts the worker role cannot read `sessions`.
