# 35 — Background Worker & Bounded Retry Queue · CallbackDesk

**Stage:** Build (`SCHEDULER = YES`: PostgreSQL-backed outbound worker & retention job)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `33-files-and-storage.md` (and `21-feature-F2.md`, `31-integration-whatsapp.md`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ADR.md` (`§ADR-004`), `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`) and `31-integration-whatsapp.md`
**Gate:** `CD-02`, `CD-06` closed or approved in `SPEC-LOCK.md`
**Human inputs needed:** Confirmation of worker process model on target host (`DEPLOYMENT.md` `npm run worker`)
**Produces:** Worker entrypoint (`src/worker/index.ts`), PostgreSQL `OutboundMessage` job claimer & processor, bounded exponential backoff + jitter, permanent-failure `send_failed` transition, graceful shutdown (`SIGTERM`/`SIGINT`), worker unit & DB integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend engineer building CallbackDesk's reliable PostgreSQL-backed provider worker (`npm run worker`).

## Context
- `docs/architecture/ADR.md §ADR-004` & `DEPLOYMENT.md`:
  - `OutboundMessage` jobs represent operator-approved WhatsApp sends (`missed → message_approved` happened via human operator only).
  - Worker polls at `WORKER_POLL_INTERVAL_SECONDS`, claims due `queued`/`retrying` rows atomically (`FOR UPDATE SKIP LOCKED` or atomic lease) so two worker ticks never send the same message twice.
  - Transient errors retry using bounded exponential backoff + jitter up to `PROVIDER_MAX_ATTEMPTS`; hitting max attempts or permanent error stops retries, sets `send_failed` with `sanitizedError`, and surfaces for manual operator review (`CD-F2-F`).
  - Worker **must validate** `validateWorkerEnv()`, handle `SIGTERM`/`SIGINT` by finishing the active batch cleanly, and **cannot approve its own messages** (`assertNotWorkerSelfApproval`).
  - Also runs periodic cleanup of expired private export batches older than `EXPORT_RETENTION_DAYS` (`39` adds consent/lead retention policy).

## Task
1. Implement pure scheduling & backoff utilities (`src/domain/worker/backoff.ts`) using injected clock & randomness (`S7`) so retries are 100% deterministic in tests.
2. Implement `processDueOutboundMessages(workerPrincipal, deps)` claiming due `OutboundMessage` rows atomically in PostgreSQL, verifying lead is still `message_approved` and consented/not opted-out, invoking `31` WhatsApp client with `idempotencyKey`, and updating `message_sent` vs `retrying` vs `send_failed` (`CD-F2-P`, `CD-F2-F`).
3. Implement `cleanupExpiredExports(now)` deleting expired export files from `EXPORT_STORAGE_DIR` and marking batches expired cleanly without breaking `Appointment` history.
4. Wire `src/worker/index.ts` (`npm run worker`) with `validateWorkerEnv()`, structured stdout logging (no PII), and graceful `SIGTERM`/`SIGINT` drain.
5. Write unit tests (backoff cap, jitter bounds, max-attempts transition to `send_failed`) and real-DB worker integration tests (concurrent worker claims, transient retry → success, permanent failure → `send_failed`, worker blocked from `missed → message_approved`, expired export cleanup).

## Process
1. **Explore (read-only):** inspect `12` worker stub, `21`, `31`, `33`, `ADR-004`, and `DEPLOYMENT.md`.
2. **Plan:** outline atomic claim query, lease/state model, backoff formula, shutdown loop, and worker tests in ≤ 6 bullets.
3. **Tests first:** write failing unit & DB integration tests for concurrent claim exclusivity, backoff/jitter, max-attempt exhaustion (`send_failed`), transient recovery, and self-approval denial (`CD-F2-F`).
4. **Implement:** implement domain backoff, job processor, export cleanup, and `npm run worker` loop.
5. **Verify:** run format, lint, typecheck, worker tests, and `npm audit`.
6. **Self-review:** verify zero infinite retry loops, zero `sleep` inside unit tests, and clean exit on `SIGTERM`.

## Constraints
- Follow `AGENTS.md` and F1 style.
- Standards: `02-STANDARDS.md §S1` (worker least privilege — cannot approve sends), `§S5` (bounded backoff with jitter, graceful shutdown, fail-fast env), `§S7` (injected clock & RNG).
- Do not build: Redis/BullMQ/Kafka clusters (explicitly PostgreSQL-backed per `ADR-004`) or automated outreach campaigns (`SCOPE.md`).

## Acceptance (done means)
- [ ] Two concurrent `processDueOutboundMessages` calls never double-send the same `OutboundMessage`
- [ ] Transient failure retries with bounded exponential backoff + jitter; permanent/exhausted error stops in `send_failed` with sanitized error (`CD-F2-F`)
- [ ] Worker principal blocked from approving unapproved `missed` leads (`CD-F2-F`)
- [ ] `npm run worker` starts cleanly with `validateWorkerEnv()` and drains gracefully on `SIGTERM`; expired export cleanup verified
- [ ] Format, lint, typecheck, worker tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If PostgreSQL `SKIP LOCKED` raw/ORM query typing or graceful shutdown hook hangs after 3 attempts, stop and report exact SQL/process behavior.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs, (3) case IDs covered (`CD-F2-P`, `CD-F2-F`, `Worker resilience`), (4) new dependencies (`none`), (5) assumptions made, (6) open questions, (7) **human review focus**: atomic claim SQL, max-attempt boundary, `SIGTERM` drain, worker privilege check. Propose Conventional Commit (`feat(worker): add PostgreSQL outbound WhatsApp worker and export cleanup`) and PR summary.

## Stop and ask if
- Target hosting (`10`/`SPEC-LOCK.md`) cannot run a long-lived worker process and requires a cron/scheduled endpoint ADR change.
- Any retry policy conflicts with WhatsApp provider rate-limit headers.
