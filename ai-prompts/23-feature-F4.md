# 23 — Feature F4: Transactional Appointment Save & Confirmation · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F3.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F4`, `§3 CD-03`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md` (`§ADR-002`, `§ADR-004`), `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`) and `22` slot selection
**Gate:** `CD-03` (cancellation/reschedule rule & single active appointment rule) closed or approved assumption in `SPEC-LOCK.md`
**Human inputs needed:** `CD-03` cancellation window & reschedule policy confirmation
**Produces:** Transactional appointment confirmation & cancellation domain/services, routes, visitor confirmation screen + operator appointment view/cancel action, F4 unit & concurrency integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend/full-stack TypeScript engineer implementing CallbackDesk's race-free transactional booking and audited cancellation slice.

## Context
- `docs/product/PILOT_SPEC.md §2 F4`, `ADR-002`, `ADR-004`:
  - **Lifecycle:** `slot_picked → booked`; cancellation transitions appointment to `cancelled` and releases slot capacity **exactly once**; failed save leaves capacity untouched and returns retryable error.
  - **Concurrency & idempotency:** Revalidate booking token, lead status (`slot_picked`), one-active-appointment constraint, and slot remaining capacity **inside a single PostgreSQL transaction** (`SELECT ... FOR UPDATE` on `Slot` + optimistic `version` check returning `409` on conflict). Double-click/retry with confirmation idempotency key returns the existing `booked` confirmation without creating two appointments (`CD-F4-F`).
  - **Confirmation output:** opaque appointment reference (non-sequential), clinic name, date/time in `CLINIC_TIME_ZONE`, masked/approved lead contact; no confirmation screen when unbooked (`CD-F4-P`).
  - **Permissions:** visitor cannot alter/cancel another visitor's appointment (`CD-F4-F`); operator cancellation requires a non-empty reason and writes an `AuditEntry`; visitor cancellation follows `CD-03` strictly.

## Task
1. Build pure domain logic (`src/domain/appointments/`) mirroring F1: state transitions (`slot_picked → booked`, `booked → cancelled`), opaque reference generator, capacity delta guard (release once), and `CD-03` cancellation window rule.
2. Build transactional booking confirmation service (`confirmAppointment`) locking the `Slot` row in PostgreSQL, checking active appointment count against `Slot.capacity`, handling idempotent double-submit on same `callId`, and returning `409` cleanly when last slot loses a race (`CD-F4-P` / `CD-F4-F`).
3. Build cancellation endpoints/actions: operator cancel (`requireOperator`, CSRF, non-empty reason required, `AuditEntry`), and visitor self-cancel (token-scoped, only if enabled by `CD-03`), ensuring repeated cancel cannot increment capacity twice (`version` guard).
4. Build visitor confirmation view & operator appointment list/cancel modal with explicit empty/error/retry states.
5. Write unit tests & real-DB transactional race integration tests proving `CD-F4-P` and `CD-F4-F`.

## Process
1. **Explore (read-only):** inspect F1 anchor, `14` `Appointment`/`Slot` constraints, `22` slot selection, and `SPEC-LOCK.md` `CD-03`.
2. **Plan:** state transaction isolation/locking strategy, idempotency handling, and `CD-F4-P/F` tests in ≤ 6 bullets. Confirm `CD-03` gate.
3. **Tests first:** write failing unit & real-DB tests for `CD-F4-P` and `CD-F4-F` (two parallel confirmations on last capacity slot -> 1 `200`/`201` + 1 `409`; double-submit same lead -> 1 appointment; failed tx rollback keeps capacity unchanged; visitor modifying another appointment denied; operator cancel without reason denied; double cancel releases capacity once).
4. **Implement:** write domain, transactional DB service, routes, and UI mirroring F1.
5. **Verify:** run format, lint, typecheck, F4 tests, and `npm audit`.
6. **Self-review:** inspect SQL/ORM tx lock order to avoid deadlocks and verify `AuditEntry` redacts contact PII.

## Constraints
- Follow `AGENTS.md` and F1's patterns.
- Standards: `02-STANDARDS.md §S1` (token/clinic authorization, audited cancel), `§S6` (DB transaction, optimistic `version` `409`, opaque reference), `§S7` (real PostgreSQL race test).
- Do not build: clinical notes, diagnosis/triage fields, billing/co-pay fields, or automatic SMS/email reminders outside scope (`SCOPE.md`).

## Acceptance (done means)
- [ ] `CD-F4-P`: transactional save creates 1 `booked` appointment and renders confirmation with clinic, time (`CLINIC_TIME_ZONE`), and opaque reference
- [ ] `CD-F4-F`: concurrent last-slot race allows 1 winner only; retry/double-click yields 1 appointment; rollback leaves capacity consistent; cross-visitor alter denied; operator cancel requires reason & releases capacity once
- [ ] Empty state renders no confirmation when not `booked`
- [ ] Format, lint, typecheck, F4 tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If PostgreSQL transaction locking or Prisma/ORM `SELECT FOR UPDATE` / optimistic version handling fails under parallel test calls after 3 attempts, stop and report the SQL trace and lock contention logs.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & real test output, (3) case IDs covered (`CD-F4-P`, `CD-F4-F`), (4) new dependencies (`none`), (5) assumptions (`CD-03`), (6) open questions, (7) **human review focus**: transaction lock order, single-release cancellation guard, `409` conflict UX. Propose Conventional Commit (`feat(appointments): implement F4 transactional booking and audited cancellation`) and PR summary.

## Stop and ask if
- `CD-03` cancellation/reschedule or multiple-bookings-per-lead policy is unclear.
- Deadlock or lock timeout occurs in PostgreSQL integration tests.
