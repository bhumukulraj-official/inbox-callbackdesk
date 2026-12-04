# 54 — Concurrency, Idempotency & Resilience Tests · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `53-negative-security-privacy-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ADR.md` (`§ADR-002`, `§ADR-004`), `docs/product/PILOT_SPEC.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S5`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Integration & worker tests (`23`, `30`, `31`, `35`, `51`)
**Gate:** none
**Human inputs needed:** Disposable real PostgreSQL test DB
**Produces:** Deterministic concurrency, replay & failure-resilience test suite (`tests/resilience/`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior distributed-systems/backend engineer stress-testing CallbackDesk's PostgreSQL transactions, idempotency keys, and provider failure modes.

## Context
- `docs/engineering/TESTING_STRATEGY.md` ("State, provider and concurrency checks") explicitly requires proving:
  1. **Double last-slot race (`CD-F3-P`, `CD-F4-F`):** two parallel requests with different valid lead tokens attempt to book the final capacity (`capacity = 1`) of the same slot — exactly **one** succeeds (`booked`), the loser gets `409` and sees truthful zero remaining capacity.
  2. **Double-click booking confirmation (`CD-F4-F`):** concurrent/repeated confirm calls for the same lead/slot produce **one** `Appointment` only.
  3. **Webhook double replay (`CD-F1-F`):** telephony missed-call webhook replayed twice concurrently/sequentially creates **one** `MissedCall`; WhatsApp delivery status webhook replayed twice produces **one** terminal status update.
  4. **Provider timeout after acceptance (`CD-F2-F`):** WhatsApp boundary fake accepts first request on server side but times out before HTTP response reaches worker, then worker retries using the exact same `idempotencyKey` — fake records **zero duplicate sends** and final status reconciles safely without creating two messages.
  5. **Concurrent worker ticks & double cancellation (`CD-F2-F`, `CD-F4-F`):** two worker invocations race on `OutboundMessage` (only one sends); two concurrent cancellations on one `booked` appointment release slot capacity **once** (`version` guard `409`).
- `02-STANDARDS.md §S7`: deterministic injected clock and ID generator; zero `sleep` waits.

## Task
1. Author `tests/resilience/` exercising real PostgreSQL transactions (`Promise.all` parallel requests/calls) and deterministic HTTP boundary fakes with injected clock/IDs.
2. Verify connection-pool exhaustion/timeout does not leave partial state (clean rollback on simulated DB failure mid-booking leaves slot capacity unchanged, `CD-F4-F`).
3. Run the resilience suite 5 times consecutively in CI/local check to confirm deterministic pass behavior.

## Process
1. **Explore (read-only):** inspect `23` booking tx, `30`/`31` webhook dedupe, `35` worker claim, and `TESTING_STRATEGY.md`.
2. **Plan:** list the 6 concurrency/replay/timeout scenarios and deterministic clock/ID setup in ≤ 6 bullets.
3. **Write tests (add-only):** implement parallel PostgreSQL race & timeout-after-accept tests with explicit `CD-F*` case IDs.
4. **Verify:** run resilience tests repeatedly (5x), plus format, lint, typecheck, and `npm audit`.
5. **Self-review:** ensure zero `sleep` calls, zero flaky timing hacks, and clean DB rollback on failure.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2/S7` anti-cheating rules (real DB races, never fake concurrency with sequential mocks, never weaken assertions).
- If any race creates 2 bookings, 2 leads, 2 WhatsApp sends, or double-released slot capacity, stop and fix via `90-bugfix.md`.

## Acceptance (done means)
- [ ] Last-slot parallel race yields exactly 1 `booked` + 1 `409` refresh (`CD-F3-P`, `CD-F4-F`)
- [ ] Double-click confirmation & double-cancel yield 1 appointment & 1 capacity release (`CD-F4-F`)
- [ ] Telephony & WhatsApp webhook replays yield single effect (`CD-F1-F`, `CD-F2-F`)
- [ ] Timeout-after-acceptance retry reuses `idempotencyKey` with zero duplicate provider sends (`CD-F2-F`)
- [ ] 5 consecutive runs pass deterministically; format, lint, typecheck, `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If PostgreSQL serialization retries or lock contention causes intermittent failure across 5 runs, stop and report exact SQL isolation level & error codes (`40001`/`40P01`) before editing product code via `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files added, (2) 5x consecutive command outputs, (3) case IDs covered (`CD-F1-F`, `CD-F2-F`, `CD-F3-P`, `CD-F4-F`), (4) new dependencies (`none`), (5) concurrency defects exposed (if any), (6) open questions, (7) **human review focus**: transaction isolation/locking behaviour, timeout-after-accept idempotency proof. Propose Conventional Commit (`test(resilience): add concurrency, replay and timeout tests`) and PR summary.

## Stop and ask if
- Any concurrency race fails and needs a schema/transaction fix via `90-bugfix.md`.
- Provider API docs (`CD-02`) do not support idempotency keys natively and require reconciliation logic.
