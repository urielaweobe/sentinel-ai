# ADR-0001: pnpm monorepo with separately runnable apps

- Status: Proposed
- Date: 2026-12-08

## Context

The frontend, API, worker and eval harness share API contracts, domain types and state machines. They must run independently, and each must be testable on its own.

## Decision

One repository, pnpm workspaces, top-level folders `frontend/`, `backend/`, `agent/`, `shared/`, `evals/`, `infra/`, `docs/`. Each app has its own `package.json`, `tsconfig.json` (extending a strict `tsconfig.base.json`) and tests. `shared/` is consumed as TypeScript source through workspace dependencies; no build step for it in development.

No Turborepo/Nx: root scripts using `pnpm -r --parallel` are enough at this size. Revisit if CI time becomes a problem.

## Alternatives

- **Separate repositories** — contract changes would need coordinated releases; too much ceremony for one developer.
- **Turborepo / Nx** — task caching and graph tooling we don't yet need; adds concepts to learn before they pay off.

## Consequences

- A change to a shared schema is type-checked against every consumer in one `pnpm typecheck`.
- Workspace boundaries are conventions plus lint rules (Biome `noRestrictedImports`), not hard isolation: the frontend is forbidden from importing `@sentinel/shared/db` and the agent runtime.
