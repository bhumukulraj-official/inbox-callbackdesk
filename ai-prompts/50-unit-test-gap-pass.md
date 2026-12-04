# 50 — Unit Test Gap Pass · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `39-privacy-consent-retention.md` (all `12`–`39` build slices complete)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S7`), `src/domain/**/*`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Existing unit tests from `16`–`39`
**Gate:** none
**Human inputs needed:** None
**Produces:** Missing unit tests for pure domain modules (`src/domain/**/*`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior test engineer closing branch and edge-case gaps across CallbackDesk's pure domain logic without mocking the units under test.

## Context
- `02-STANDARDS.md §S7`: pure domain logic, validators, state transitions (every legal AND illegal transition), slot/timezone math, CSV/ICS serializers, E.164 normalization/masking, token expiry, idempotency keys, and backoff calculation must run fast with zero I/O, deterministic injected clock/IDs, and zero `sleep`.
- `docs/product/PILOT_SPEC.md` & `TESTING_STRATEGY.md` define exact states: `missed`, `message_approved`, `message_sent`, `send_failed`, `slot_picked`, `booked`, `exported`, `cancelled`.

## Task
1. Run coverage across `src/domain/**/*` purely as a diagnostic map to find untested branches and illegal state transitions (do not chase an arbitrary percentage).
2. Add crisp, deterministic unit tests (embedding `CD-F1`–`CD-F5` IDs) for every uncovered branch:
   - Exhaustive state-machine transition table covering every `(currentState × action)` pair — legal transitions succeed and every illegal transition fails (`State invariants`).
   - E.164 normalization & phone masking (`+91` edge cases, invalid short/alpha numbers).
   - CSV parser/formula-injection sanitizer (`=`, `+`, `-`, `@`, `\t`, `\r`) and RFC-5545 ICS escaping/timezone conversion (`CLINIC_TIME_ZONE`).
   - Slot future/capacity math, single-appointment-per-lead validation, cancellation single-release math, backoff cap/jitter bounds, and opt-out eligibility checks.
3. Verify existing tests remain untouched (add-only rule).

## Process
1. **Explore (read-only):** inspect coverage report and `src/domain/**/*` + existing unit tests.
2. **Plan:** list specific untested domain branches and new unit test cases in ≤ 6 bullets.
3. **Tests first:** write tests derived directly from `PILOT_SPEC.md` & `INTEGRATION_CONTRACT_*.md` specifications (never copying expected values blindly from buggy code; report any bug discovered).
4. **Verify:** run unit suite, coverage diagnostic, format, lint, typecheck, and `npm audit`.
5. **Self-review:** check zero `sleep`, zero network/DB calls in unit tests, and readable failure messages.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2/S7` anti-cheating rules:
  - Never hard-code values lifted from implementation bugs, snapshot entire payloads, add `.skip`/`.only`, mock the domain function under test, swallow exceptions, or delete/weaken existing assertions.
- If a test reveals a real product bug, stop and fix via `90-bugfix.md` rather than bending the test to pass.

## Acceptance (done means)
- [ ] Exhaustive legal and illegal state-transition tests pass across all CallbackDesk states
- [ ] Pure E.164, CSV/ICS escaping, timezone, capacity, backoff, and consent-eligibility branches covered deterministically
- [ ] Zero existing tests edited/deleted/skipped; unit suite runs with zero I/O and zero `sleep`
- [ ] Format, lint, typecheck, unit tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If deterministic clock/ID injection is missing from a domain module after 2 checks, stop and report which module couples to `Date.now()`/`crypto` directly so it can be refactored cleanly via `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) test files added, (2) commands & outputs (with domain branch summary), (3) case IDs covered (`CD-F1`–`CD-F5` unit checks, `State transitions`), (4) new dependencies (`none`), (5) defects found (if any), (6) open questions, (7) **human review focus**: state-machine transition matrix completeness & zero test weakening. Propose Conventional Commit (`test(unit): close domain and state-machine branch gaps`) and PR summary.

## Stop and ask if
- Any domain test uncovers a specification ambiguity or real bug needing a code fix.
