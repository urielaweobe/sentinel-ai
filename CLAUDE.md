# Sentinel AI

Autonomous AI security review agent: register a GitHub repo, scan a pinned commit, watch the agent live, approve sensitive steps, review findings. Portfolio and learning project — explain architectural decisions, don't just emit code.

## Where things are decided

- **Changing architecture, a package boundary or a data flow** → read `docs/ARCHITECTURE.md`; a decision that changes it gets a new ADR in `docs/decisions/` (supersede, never edit an accepted ADR).
- **Touching the agent loop, tools, policy, budgets or checkpoints** → read `docs/AGENT_RUNTIME.md`.
- **Touching tables, migrations or status transitions** → read `docs/DATABASE.md`.
- **Touching an endpoint or SSE event** → read `docs/API.md`; the Zod schema in `shared/src/api/` is the contract.
- **Anything that handles repository content, model output, secrets, auth or egress** → read `docs/THREAT_MODEL.md`.
- **Starting or finishing a phase** → update `docs/ROADMAP.md`.

## Hard rules

These are security boundaries, not style. A change that weakens one needs an ADR and explicit approval.

- Repository content, scanner output and model output are **untrusted data**. They never become instructions, shell commands, URLs we fetch, or file paths outside the workspace.
- The model gets **read-only, allowlisted tools** only. No tool executes repository code, installs dependencies, takes free-form shell arguments, writes to a repository, or reaches the network.
- Policy, budgets and the tool set are **server config fixed at run start**. Nothing reachable from the conversation can change them.
- Deterministic scanner findings are recorded **without passing through the model**.
- AI-inferred findings must pass evidence verification (path, line range, substring). CVE/GHSA IDs come from scanners only.
- Secrets — ours and those found in repos — are **redacted** before any log, event, finding, DB row or model input. Raw detected secrets are never stored.
- Credentials live only in server environments, validated at boot. The browser, the model and scanner containers never see them.
- Every user-reachable query is **scoped by `user_id`**; other users' rows return 404.
- The agent conversation is **append-only**: system prompt and tools frozen per run; operator notices are appended `role: "system"` messages; persisted steps are replayed byte-for-byte on resume.
- State lives in **Postgres**; Redis/BullMQ only deliver. Status changes are conditional updates guarded by the transition table in `shared/src/domain/`.

## Conventions

- TypeScript strict everywhere; no `any` without a reason in the PR body.
- Business logic in `service.ts` / `runtime/`, transport in `routes.ts` / `worker.ts`. Services take dependencies as parameters so tests inject fakes.
- Enums and constant groups are `as const` objects in `shared/src/domain/`; types derive from them.
- Server state in TanStack Query; Zustand holds UI-only state and never a copy of server data.
- Tests use the mock LLM provider. Only the opt-in eval suite calls the real Claude API.
- Ask before adding a dependency or doing anything destructive.

## Working agreement

- One phase at a time; stop for approval at the end of each.
- Phase start: objective, proposed implementation, concepts to understand, trade-offs, acceptance criteria.
- Phase end: what was built, files changed, actual test and typecheck output, open issues, decisions, manual verification steps, suggested commit message.
- Never claim a feature works without having run it.

## Git

- Commit as the repo-local identity (`git config --local user.email` = the personal address). Never commit or push as the `uriel-paystack` account.
- `gh` is not authenticated for this repo: push the branch and hand over the compare link (`https://github.com/urielaweobe/sentinel-ai/compare/main...<branch>?expand=1`) for a PR to be opened by hand.

## Commands

Added in Phase 1 — the root `package.json` scripts are the source of truth once they exist.
