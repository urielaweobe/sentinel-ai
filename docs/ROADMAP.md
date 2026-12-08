# Sentinel AI — Roadmap

Each phase ships as a stack of small PRs, one behavioural step each, and stops for review at the end. Status: ⬜ not started · 🟨 in progress / in review · ✅ done.

## Phase 0 — Architecture and planning 🟨

Deliverables: [ARCHITECTURE.md](ARCHITECTURE.md), [THREAT_MODEL.md](THREAT_MODEL.md), [DATABASE.md](DATABASE.md), [AGENT_RUNTIME.md](AGENT_RUNTIME.md), [API.md](API.md), [ADRs 0001–0006](decisions/), `CLAUDE.md`.

Acceptance: assumptions in ARCHITECTURE §8 confirmed or corrected; ADRs moved from Proposed to Accepted.

## Phase 1 — Project foundation ⬜

Planned PR stack:

1. Workspace tooling: pnpm workspaces, `tsconfig.base.json` (strict), Biome, root scripts, Node version pin.
2. `shared` package: domain enums, scan transition table with exhaustive unit test, env-schema helper.
3. `infra/docker-compose.yml`: Postgres + Redis with health checks.
4. `backend` scaffold: `buildApp()`, Zod-validated config, structured logging with request IDs, error handler, `/health/live` and `/health/ready`, tests via `app.inject`.
5. `agent` scaffold: worker process that connects to Redis, validates config, exits cleanly on SIGTERM; health log.
6. `frontend` scaffold: Vite + React + Router + Tailwind + shadcn/ui + TanStack Query; app shell with theme toggle and an API health indicator; Vitest + RTL test.
7. CI: typecheck, lint, test on push.

Acceptance:
- `docker compose -f infra/docker-compose.yml up -d && pnpm install && pnpm dev` starts all three apps.
- `/health/ready` returns 200 only when Postgres and Redis are reachable, 503 otherwise.
- Each app refuses to start with a clear message when a required env var is missing.
- `pnpm typecheck`, `pnpm lint`, `pnpm test` pass; CI runs them.

## Phase 2 — Backend and scan lifecycle ⬜

GitHub OAuth + sessions; Drizzle migrations for users, sessions, repositories, scans, scan_events, audit_logs; repository registration with metadata; scan creation with SHA resolution; BullMQ enqueue + reconciler; worker claims and completes a scan with a no-op run; cancel; SSE with replay; first UI flow: sign in → add repo → start scan → watch status.

Acceptance: integration tests per route including cross-user 404s; a killed API between commit and enqueue still gets the scan processed; SSE resumes after reconnect without gaps or duplicates.

## Phase 3 — Agent runtime ⬜

Loop, tool registry, policy, mock provider, agent_runs/steps/tool_executions/approvals tables, checkpoints and resume, budgets, retries, cancellation, Claude provider, structured events. Tools operate on a local fixture workspace with mock implementations.

Acceptance: scripted mock runs cover happy path, invalid input, unknown tool, policy denial, approval approve/deny/expire, refusal, each budget kind, and crash-then-resume producing the same result as an uninterrupted run. One real-API smoke run behind an explicit flag.

## Phase 4 — Security analysis ⬜

Tarball download with safe extraction; scanner images (Semgrep, Gitleaks, dependency audit) with isolation flags; output normalisers; baseline phase; `record_finding` evidence verification; dedupe by fingerprint; structured report; GitHub App for private repos.

Acceptance: each scanner normaliser tested against recorded real output; a container attempting network access fails; traversal/symlink/zip-bomb archives rejected; fabricated AI evidence rejected.

## Phase 5 — Frontend experience ⬜

Dashboard, repositories, scan creation, history, live timeline, findings list and detail, approval interface, settings, dark/light themes, responsive layouts, loading/empty/error states, accessibility checks, Playwright journeys.

## Phase 6 — Reliability and AI security ⬜

Harden limits and permissions; prompt-injection fixtures; secret-redaction coverage; isolation verification; failure-recovery, authorisation and cancellation test matrix.

## Phase 7 — Evaluations and observability ⬜

Eval harness and labelled fixtures; metrics (completion, precision/recall, tool-selection accuracy, injection resistance, unauthorised tool attempts, recovery, time, tokens, cost); OpenTelemetry traces; token/cost tracking; evaluation dashboard; effort-level tuning.

## Phase 8 — Deployment and documentation ⬜

CI/CD, deployment options (including the scanner-isolation production path), final architecture docs, README, trade-offs, security limitations, demo walkthrough.
