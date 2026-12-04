# 22 — Feature F3: Visitor Signed-Token Slot Selection · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `21-feature-F2.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F3`, `§3 CD-03`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md` (`§ADR-003`), `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S4`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`) and `15` visitor token verifier
**Gate:** `CD-03` (clinic hours, slot duration/capacity, timezone, reschedule rule) closed or approved assumption in `SPEC-LOCK.md`
**Human inputs needed:** Representative clinic hours/slot rules (`CD-03`)
**Produces:** Clinic slot management (operator config/publish), visitor token-scoped availability & slot-selection API/domain logic (`message_sent → slot_picked`), public booking page UI, F3 unit & real-DB integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing CallbackDesk's clinic slot setup and visitor signed-token slot selection slice.

## Context
- `docs/product/PILOT_SPEC.md §2 F3`:
  - **Actor:** visitor with valid signed booking token (plus clinic operator configuring clinic hours/slots).
  - **Validation:** token must be unexpired, cryptographically valid, match `MissedCall.bookingTokenHash`, and scope strictly to one lead/clinic (`CD-F3-F`). Slots must belong to the lead's clinic (`businessId`), be in the future, and have remaining capacity (`capacity > active non-cancelled bookings`).
  - **State transition:** `message_sent → slot_picked` (or updating selection while `slot_picked` prior to booking confirmation if `CD-03` allows).
  - **Empty/error states:** zero open future slots renders truthful no-availability message with clinic-approved contact path; expired/cross-lead token or stale/full slot rejects cleanly (`401`/`403`/`409`) and reloads truthful current availability (`CD-F3-F`). Sequential IDs (`slotId`, `callId`, `appointmentId`) never grant access.

## Task
1. Build pure domain logic (`src/domain/slots/`) mirroring F1: future slot availability calculator (UTC comparison, `CLINIC_TIME_ZONE` display), slot rule validation, and `message_sent → slot_picked` guard.
2. Build operator-only clinic hours/slot publishing endpoints (`requireOperator`, CSRF, `businessId`-scoped) so representative future slots exist.
3. Build visitor token-scoped availability & `selectSlot` endpoints/actions verifying signed token on every read/write, rate-limited (`S1`), never leaking other leads' appointments or clinic settings (`CD-F3-P` / `CD-F3-F`).
4. Build mobile-first public booking page (`/book/[token]` or token query/fragment per `PLAN.md` — prefer URL path/POST body avoiding token leakage in Referer/logs!) showing clinic hours/slots, empty no-slots state, and expired/stale-capacity error feedback.
5. Write unit tests (timezone, past-slot exclusion, capacity edge cases) and real-DB integration tests for `CD-F3-P` & `CD-F3-F`.

## Process
1. **Explore (read-only):** inspect F1 anchor, `14` `Slot` model, `15` token verifier, and `SPEC-LOCK.md` `CD-03`.
2. **Plan:** summarize files, token route safety (avoiding Referer leaks), slot capacity calculation, and `CD-F3-P/F` tests in ≤ 6 bullets. Confirm `CD-03` gate.
3. **Tests first:** write failing unit & integration tests for `CD-F3-P` and `CD-F3-F` (expired token, wrong-lead token, tampered token, sequential ID probe, past slot, zero-capacity slot, unknown clinic, no-slots empty state).
4. **Implement:** build domain, operator slot API, public booking endpoints, and mobile-first slot UI.
5. **Verify:** run format, lint, typecheck, F3 tests, and `npm audit`.
6. **Self-review:** check zero caller PII exposed on slot listing and zero raw booking token logged in server stdout or error responses.

## Constraints
- Follow `AGENTS.md` and F1's module/test style.
- Standards: `02-STANDARDS.md §S1` (token scoping, rate limit, zero sequential-ID access), `§S4` (mobile-first slot buttons ≥ 24px, explicit labels), `§S6` (UTC stored, `CLINIC_TIME_ZONE` shown, `409` on stale capacity).
- Do not build: patient self-signup, multi-branch clinic selector, clinical symptom intake form, or online payments (`SCOPE.md`).

## Acceptance (done means)
- [ ] `CD-F3-P`: valid signed token views clinic's future available slots and selects one (`slot_picked`)
- [ ] `CD-F3-F`: expired, forged, or swapped-lead token, past slot, unknown clinic, and exhausted-capacity slot are denied; stale slot refreshes availability cleanly
- [ ] Zero-slot state shows truthful empty message + clinic contact path (no fabricated slots)
- [ ] Format, lint, typecheck, F3 tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If timezone slot calculation or token-route caching in Next.js App Router produces stale availability after 3 attempts, stop and report route caching config and test failure.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & real test output, (3) case IDs covered (`CD-F3-P`, `CD-F3-F`), (4) new dependencies (`none`), (5) assumptions (`CD-03`), (6) open questions, (7) **human review focus**: token scoping on slot routes, capacity query correctness, no-cache headers on availability. Propose Conventional Commit (`feat(slots): implement F3 clinic slot setup and visitor slot selection`) and PR summary.

## Stop and ask if
- `CD-03` clinic hours, slot capacity, or timezone remains unresolved in `SPEC-LOCK.md`.
- Public slot page needs dynamic caching behaviour that could serve stale capacity.
