# ADR-0005: Tarball snapshots and isolated scanner containers

- Status: Proposed
- Date: 2026-12-08

## Context

Scanners parse attacker-controlled files. Cloning with git runs no repository code by default but brings hooks configuration, submodules and LFS into play. Dependency auditing must not install packages or run lifecycle scripts.

## Decision

- Fetch the snapshot with GitHub's tarball endpoint for the pinned commit SHA, streamed into a fresh per-run workspace with caps on total bytes and file count; reject absolute paths, `..` segments, symlinks and hardlinks.
- Run each scanner as a Docker container from a pinned image digest: `--network none`, `--read-only`, workspace mounted read-only, output to a tmpfs, non-root user, `--cap-drop ALL`, `--security-opt no-new-privileges`, CPU/memory/PID limits, hard timeout. Arguments are a fixed argv per scanner; the only model-influenced value is an enum (Semgrep rule pack name).
- Semgrep rule packs are vendored into the image (no registry download at scan time). The dependency auditor reads lockfiles and runs against an offline vulnerability database refreshed by a separate job.

## Alternatives

- **Run scanners directly in the worker process** — no isolation between a parser bug and the worker's credentials.
- **`git clone --depth 1`** — workable, but the tarball has a smaller surface and needs no git binary.
- **gVisor/Firecracker** — stronger isolation, deferred to the deployment phase.

## Consequences

- The worker needs access to the Docker daemon, which is root-equivalent on the host (THREAT_MODEL §6). Accepted for local and demo use; production alternatives documented.
- Submodules are not scanned.
