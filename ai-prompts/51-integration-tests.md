# 51 — Integration & Provider Boundary Tests · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ADR.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Integration tests from `14`–`39`
**Gate:** Disposable test PostgreSQL instance available
**Human inputs needed:** Local test `DATABASE_URL` (synthetic only)
**Produces:** Comprehensive real-DB + route-handler + HTTP-boundary provider contract test suite (`tests/integration/`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior test/backend engineer verifying CallbackDesk's route handlers, PostgreSQL transactions, file storage, and provider HTTP boundaries together.

## Context
- `02-STANDARDS.md §S7`: integration tests MUST use a real disposable PostgreSQL schema/container and exercise real Next.js route handlers/services together, using fakes **only at HTTP/provider boundaries** with synthetic payloads modelled on `INTEGRATION_CONTRACT_TELEPHONY.md` and `INTEGRATION_CONTRACT_WHATSAPP.md`.
- `docs/engineering/TESTING_STRATEGY.md` requires proving end-to-DB integrity across F1–F5, including persist-before-acknowledge, delivery webhook mapping, CSV/ICS file storage checksums, worker claims, and opt-out enforcement.

## Task
1. Audit integration coverage across every route handler, DB service, storage adapter, and worker processor (`14`–`39`).
2. Add missing real-PostgreSQL + HTTP-boundary tests (embedding `CD-F1-P/F` through `CD-F5-P/F` IDs) proving:
   - Signed telephony webhook → DB `WebhookEvent` + `MissedCall` (`missed`) → operator `MessagePreview` + approval (`message_approved`) → worker claim + boundary fake WhatsApp HTTP accept (`message_sent`) + delivery webhook update → visitor token slot pick (`slot_picked`) → transactional booking (`booked`) → private CSV/ICS export (`exported`) with checksum download (`CD-F1-P`..`CD-F5-P`).
   - Contract-level error paths: unknown clinic webhook, malformed CSV, denied WhatsApp template / `429` rate limit (`send_failed`), past slot, empty export range, failed storage write leaving `booked`, opt-out suppressing worker send (`CD-F1-F`..`CD-F5-F`).
3. Ensure each test isolates DB state cleanly (truncation/transaction rollback per test) so tests never depend on run order.

## Process
1. **Explore (read-only):** inspect existing integration tests, test DB setup, and HTTP route handlers.
2. **Plan:** map untested integration seams and HTTP boundary fake cases in ≤ 6 bullets.
3. **Tests first (add-only):** author integration & contract tests from docs/contracts without mocking internal services.
4. **Verify:** run full integration test suite against real PostgreSQL + format, lint, typecheck, and `npm audit`.
5. **Self-review:** check tests do not rely on execution order, network access, or sleeps, and contain zero real phone numbers or live secrets.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2/S7` anti-cheating rules (real DB, fakes only at system edges, zero `.skip`/`.only`, zero test weakening).
- Never hit real telephony or WhatsApp endpoints from integration tests.
- Never alter existing passing assertions.

## Acceptance (done means)
- [ ] Real PostgreSQL integration tests exercise F1–F5 routes, DB constraints, file storage, and worker end-to-end with boundary fakes
- [ ] Synthetic provider contract payloads match `INTEGRATION_CONTRACT_TELEPHONY.md` & `INTEGRATION_CONTRACT_WHATSAPP.md`
- [ ] Tests pass reliably in arbitrary/repeated runs without `sleep` or external network access
- [ ] Format, lint, typecheck, integration suite, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If DB cleanup between integration tests causes lock conflicts or flaky ordering after 3 attempts, stop and report exact fixture lifecycle logs.

## Output contract
Finish with a **verification report**: (1) files added, (2) exact commands & outputs, (3) case IDs covered (`CD-F1-P/F`..`CD-F5-P/F`), (4) new dependencies (`none`), (5) defects exposed (if any), (6) open questions, (7) **human review focus**: real-DB vs fake boundary separation, synthetic contract payloads, order independence. Propose Conventional Commit (`test(integration): complete real-DB and provider contract tests`) and PR summary.

## Stop and ask if
- Any route or contract behaviour fails against the docs and needs a `90-bugfix.md` fix.
- Disposable PostgreSQL test environment cannot start cleanly.
