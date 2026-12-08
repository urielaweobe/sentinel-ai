# ADR-0004: Postgres as source of truth; BullMQ and Redis for delivery only

- Status: Proposed
- Date: 2026-12-08

## Context

Scans are long-running, can pause for hours awaiting approval, must survive worker and API restarts, and must stream progress live. Writing state to Postgres and enqueueing to Redis cannot be one atomic operation.

## Decision

- Every state machine (scan, agent run, approval) lives in Postgres and changes only through conditional updates guarded by the shared transition table.
- BullMQ delivers work: `jobId = scanId` (or `resume:{approvalId}`), so enqueueing twice is a no-op. A job carries IDs only, never state.
- The enqueue-after-commit gap is closed by a **reconciler** that re-enqueues `pending` scans older than 30 s, instead of a transactional outbox table.
- Live events: each change writes a `scan_events` row in the same transaction; Redis pub/sub only wakes SSE handlers, which read new rows from Postgres. SSE `Last-Event-ID` resumes from the table.
- Waiting for approval does not hold a job: the job completes, and a resume job is enqueued when a decision is recorded.

## Alternatives

- **Transactional outbox** — exactly-once enqueue, but another table and relay process; idempotent job IDs make the simpler reconciler sufficient.
- **Postgres-only queue** (`SKIP LOCKED`, e.g. pg-boss) — one fewer moving part, but the brief asks for BullMQ and learning it is a goal.
- **Events only over Redis pub/sub / Streams** — loses events on disconnect or makes Redis a second source of truth.
- **WebSockets** — bidirectional, but nothing flows client→server on this channel; SSE reconnects and resumes natively.

## Consequences

- Redis can be flushed without losing any scan: the reconciler rebuilds the queue from Postgres.
- Event latency depends on pub/sub; a lost message delays one event until the next wake-up or heartbeat poll.
