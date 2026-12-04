# 14 — Database Schema, Constraints & Synthetic Seed · CallbackDesk

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `13-ci-guardrails.md` (`ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `12-scaffold.md` ORM choice pinned)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/product/PILOT_SPEC.md`, `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `package.json`, `prisma/` (or selected schema dir from `PLAN.md`)
**Gate:** `CD-03` (clinic hours/slot capacity/timezone/cancellation rule — closed or approved assumption in `SPEC-LOCK.md`); ORM confirmed in `PLAN.md`
**Human inputs needed:** Local disposable PostgreSQL URL for test/dev migration verification; `CD-03` clinic parameters
**Produces:** Database schema, initial reversible migration, DB constraint/invariant tests, synthetic seed script (`prisma/seed.ts` or equivalent), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend engineer designing CallbackDesk's transactional PostgreSQL schema with database-enforced invariants.

## Context
- `docs/architecture/ARCHITECTURE.md` & `ADR-002` define: `MissedCall`, `MessagePreview`, `OutboundMessage`, `Slot`, `Appointment`, `ExportBatch`, `AuditEntry`, plus clinic/operator configuration (`Clinic`, `Operator`) and consent/webhook deduplication (`ConsentRecord`, `WebhookEvent`).
- Required invariants:
  - Every clinic-owned table carries `businessId` and foreign keys blocking cross-clinic joins (`TESTING_STRATEGY.md` cross-clinic proof).
  - Unique `(businessId, sourceEventId)` on `MissedCall`; unique `(provider, eventId)` on `WebhookEvent` (`ADR-004`).
  - Unique `idempotencyKey` on `OutboundMessage`; state enum covers `missed`, `message_approved`, `message_sent`, `send_failed`, `slot_picked`, `booked`, `exported`, `cancelled`.
  - Unique active appointment per `callId` (partial unique index where status != `cancelled`, unless `CD-03` explicitly permits multiple).
  - `Slot.capacity >= 0` check constraint and `version` integer column on `Slot` and `Appointment` for optimistic concurrency (`02-STANDARDS.md §S6`).
  - UTC `timestamptz` everywhere; E.164 phone strings; opaque CUID/UUID public IDs (no sequential IDs).

## Task
1. Author the PostgreSQL schema & reversible initial migration with all tables, foreign keys, check constraints (`capacity >= 0`, `attempts >= 0`), partial unique active-appointment index, and hot-lookup indexes (`(businessId, status)`, `(businessId, startsAt)`, `(status, nextAttemptAt)`).
2. Add synthetic-only seed script creating 2 synthetic clinics (primary pilot clinic + secondary isolation-test clinic), synthetic operators, slots, and zero real phone numbers (`+919000000001`-range test fixtures only).
3. Write integration tests against a real disposable PostgreSQL DB proving DB constraints reject duplicate `(businessId, sourceEventId)`, duplicate `OutboundMessage.idempotencyKey`, second active appointment for one lead, and negative slot capacity.

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `SPEC-LOCK.md`, `ARCHITECTURE.md`, `ADR.md`, and existing scaffold config.
2. **Plan:** reply with ≤ 6 bullets listing tables, unique/check constraints, partial indexes, and synthetic seed fixtures. Confirm `CD-03` gate status.
3. **Tests first:** write real-DB schema constraint tests (expecting DB constraint error on duplicate event ID, duplicate idempotency key, double active appointment, negative capacity). Verify fail before migration.
4. **Implement:** write schema, generate migration, and write idempotent synthetic seed script.
5. **Verify:** run migration on fresh disposable DB, run seed twice (idempotent), run format, lint, typecheck, and DB constraint tests.
6. **Self-review:** inspect generated SQL migration to verify PostgreSQL constraints/indexes match `ADR-002` and `02-STANDARDS.md §S6`.

## Constraints
- Follow `AGENTS.md`. Never put real caller numbers, real patient names, or production credentials in seed data.
- Standards: `02-STANDARDS.md §S3` (`ConsentRecord` fields: actor, purpose, noticeVersion, channel, timestamp, withdrawnAt; zero clinical data), `§S6` (UTC `timestamptz`, opaque IDs, `version` columns, DB-level unique/check constraints, reversible migrations).
- Do not build: clinical record columns, call audio fields, payment/invoice tables, or multi-tenant billing tables.
- Do not edit applied migrations after committing; create forward migrations if fixing later.

## Acceptance (done means)
- [ ] Clean migration applies and rolls back cleanly on disposable PostgreSQL
- [ ] DB constraints proven by passing tests: unique `(businessId, sourceEventId)`, unique `idempotencyKey`, unique active appointment per `callId`, `capacity >= 0`
- [ ] All tables use `timestamptz` (UTC), opaque IDs, and `businessId` clinic scoping (where applicable)
- [ ] Synthetic seed script runs idempotently with zero real PII (`TESTING_STRATEGY.md`)
- [ ] Format, lint, typecheck, and DB tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If migration generation, partial unique index syntax, or test-DB connection fails after 3 attempts, stop and report the PostgreSQL version, generated SQL, and exact error.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run (`migrate`, `seed`, `format`, `lint`, `typecheck`, `test`) and results, (3) case IDs covered (`CD-F1-F` dedupe constraint, `CD-F4-F` single-active-appointment constraint, `State invariants`), (4) new dependencies (`none`), (5) assumptions made (`CD-03`), (6) open questions, (7) **human review focus**: migration SQL, unique/check constraints, synthetic seed data. Propose Conventional Commit (`feat(db): add PostgreSQL schema, constraints and synthetic seed`) and PR summary.

## Stop and ask if
- `CD-03` slot capacity or multi-appointment policy is unresolved in `SPEC-LOCK.md`.
- No disposable PostgreSQL instance is available for migration/constraint testing.
