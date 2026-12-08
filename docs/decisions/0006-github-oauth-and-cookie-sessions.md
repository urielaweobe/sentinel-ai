# ADR-0006: GitHub OAuth sign-in with server-side cookie sessions

- Status: Proposed
- Date: 2026-12-08

## Context

Users manage GitHub repositories; private-repository access comes later. The browser must never hold credentials usable against GitHub or Claude. SSE through `EventSource` cannot send an `Authorization` header.

## Decision

Sign in with a GitHub OAuth App (state + PKCE). On callback, create a row in `sessions` keyed by the SHA-256 of a random token and set the token as an `httpOnly; Secure; SameSite=Lax` cookie. The GitHub OAuth access token is used once to read the user's identity and is not stored. Private-repository access in Phase 4 uses a GitHub App installation instead (per-repository, read-only, short-lived tokens minted per scan).

## Alternatives

- **JWT in localStorage** — readable by any XSS, cannot be revoked without a denylist, and does not work with `EventSource`.
- **Email/password** — we would own password storage and resets for no product benefit.
- **Auth-as-a-service** — less to learn; the brief lists authentication as a skill to build.

## Consequences

- Sessions are revocable server-side and visible on the settings page.
- Local development needs a GitHub OAuth App with a localhost callback (documented in Phase 2).
