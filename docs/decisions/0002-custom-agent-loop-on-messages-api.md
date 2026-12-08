# ADR-0002: Custom agent loop on the Claude Messages API

- Status: Proposed
- Date: 2026-12-08

## Context

The agent must pause for human approval mid-run, validate every tool call against server-side policy, persist each step so it can resume after a crash, enforce hard budgets, and run deterministically against a mock model in tests and evals. It must never run shell commands or code from the repository.

## Decision

Write the loop ourselves on the Messages API using the official TypeScript SDK (`@anthropic-ai/sdk`). The loop is a library in `agent/src/runtime/` with injected collaborators (LLM provider, tool registry, persistence, events, clock, policy). The BullMQ worker, the tests and the evals harness each drive it.

## Alternatives

- **SDK tool runner** (`client.beta.messages.toolRunner`) — removes loop boilerplate, but approval pauses that release the worker, per-call persistence and resume from a checkpoint all cut across the loop it owns. The manual loop is the documented choice when human-in-the-loop approval and conditional execution are required.
- **Claude Managed Agents** — Anthropic hosts the loop and a sandbox. It is the simpler choice for many agents, but here the learning objective is the runtime itself, the sandbox's general-purpose bash and file tools are a larger capability surface than our read-only allowlist, and the mock-provider testing strategy requires owning the loop.
- **Claude Agent SDK** — a full coding-agent harness with built-in Bash/Write tools; the opposite of least privilege for this use case.

## Consequences

- We own retries, budgets, checkpoints and the conversation format, and must keep it append-only so resumed conversations remain valid (AGENT_RUNTIME §5).
- The `LlmProvider` interface uses the SDK's own message types, so the mock cannot drift from the real API.
- Upgrading models means re-checking the API reference for request-shape changes (e.g. forced tool choice and disabled thinking are both rejected by the current default model).
