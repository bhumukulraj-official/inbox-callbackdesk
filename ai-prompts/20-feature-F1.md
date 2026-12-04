# 20 — Feature F1: Missed-Call Lead Intake · CallbackDesk

**Stage:** Build (**Golden Example — `21+` imitates this module structure and style**)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `16-cross-cutting-foundations.md` (mandatory before any `20+` prompt)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F1`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/` auth & cross-cutting foundation modules (`15`, `16`)
**Gate:** `CD-01` (telephony webhook vs call-log CSV format) and `CD-06` (provider-denied fallback) closed or approved assumptions in `SPEC-LOCK.md`
**Human inputs needed:** Sample synthetic missed-call webhook or approved CSV fixture matching `CD-01`
**Produces:** Lead intake domain module, webhook receiver & operator CSV import route/action, clinic lead list UI, booking token issuance, F1 unit & real-DB integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing CallbackDesk's F1 lead intake slice as the codebase's golden example.

## Context
- **Your result becomes the golden example, so keep it clean, idiomatic, and typical of how this codebase should look:** plain domain functions in `src/domain/leads/`, thin HTTP/Next.js route handlers, server-side clinic scope (`businessId`), explicit Zod validation, and readable behaviour tests.
- `docs/product/PILOT_SPEC.md §2 F1` & `INTEGRATION_CONTRACT_TELEPHONY.md`:
  - **Input:** caller phone (normalized E.164), call timestamp, source/event ID, clinic/number mapping (webhook or operator CSV up to `CALL_LOG_IMPORT_MAX_ROWS`).
  - **Output:** `MissedCall` in `missed` state + signed single-lead booking token (`bookingTokenHash` persisted; raw token never logged).
  - **Dedupe:** unique `(businessId, sourceEventId)`; CSV fallback derives deterministic key `clinic + sourceCallId + timestamp hash`. Duplicate event/row returns existing lead cleanly without creating a second lead.
  - **States/Errors:** empty lead list shows approved connection/import instructions; invalid signature, unknown clinic, malformed row, or outage rejects with sanitized evidence and creates zero fake leads; anonymous import and cross-clinic events denied.

## Task
1. Build pure domain logic (`src/domain/leads/`) for event normalization, CSV row validation/fallback key derivation, state initialization (`missed`), and deduplication handling.
2. Build server service & routes:
   - Signed inbound missed-call webhook route verifying raw-body signature via a clean telephony verifier boundary interface (provider specifics hardened in `30`), checking clinic mapping, persisting before `200`/`201` ack, and deduplicating idempotently (`CD-F1-P` / `CD-F1-F`).
   - Clinic-operator-only CSV call-log import endpoint (`requireOperator`, CSRF, size/row cap `CALL_LOG_IMPORT_MAX_ROWS`, malformed row rejection) (`CD-F1-P` / `CD-F1-F`).
   - Clinic-scoped operator lead list view (`GET` + UI page) showing masked phones by default and empty-state setup/import instructions.
3. Write unit tests (pure normalization/CSV validation/dedupe key) and real-DB integration tests covering `CD-F1-P` and `CD-F1-F`.

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `14` schema, `15` auth/token modules, and `16` logger/E.164/error helpers.
2. **Plan:** reply with ≤ 6 bullets naming exact golden-example files, DB transaction/dedupe flow, and `CD-F1-P/F` tests. Verify `CD-01`/`CD-06` gate status.
3. **Tests first:** write failing unit and integration tests for `CD-F1-P` (valid signed webhook + valid CSV creates `missed` lead + hashed token) and `CD-F1-F` (bad signature, unknown clinic, duplicate event, malformed CSV, anonymous/cross-clinic import denied). Show fail output.
4. **Implement:** write minimal, idiomatic domain, service, route, and UI code matching `AGENTS.md`.
5. **Verify:** run format, lint, typecheck, F1 unit & integration tests, and `npm audit`.
6. **Self-review:** strip any unnecessary abstractions or comments; verify zero phone numbers/tokens in logs.

## Constraints
- Follow `AGENTS.md`. Set the standard for readability, small plain functions, and domain naming (`MissedCall`, `sourceEventId`, `businessId`).
- Standards: `02-STANDARDS.md §S1` (raw-body signature, operator-only CSV import, clinic isolation, zero PII in logs), `§S5` (no fake leads on outage), `§S6` (E.164, UTC storage, uniform error envelope), `§S7` (real DB integration tests).
- Do not build: call recording fields, voice agent integration, clinical triage tags, or multi-clinic onboarding (`SCOPE.md`).
- Never edit `AGENTS.md`, CI workflows, or existing tests.

## Acceptance (done means)
- [ ] `CD-F1-P`: valid signed webhook or approved CSV row creates 1 `MissedCall` (`missed`) with E.164 phone, `sourceEventId`, and hashed booking token
- [ ] `CD-F1-F`: bad signature, unknown clinic, malformed CSV, duplicate event, cross-clinic event, and anonymous/visitor CSV import are rejected/deduplicated safely
- [ ] Empty lead state renders connection/import instructions cleanly
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If webhook raw-body handling in Next.js App Router or DB unique-conflict handling stalls after 3 attempts, stop and report exact error and framework behaviour.

## Output contract
Finish with a **verification report**: (1) files changed (explicitly mark golden example paths), (2) exact commands & outputs, (3) case IDs covered (`CD-F1-P`, `CD-F1-F`), (4) new dependencies (`none`), (5) assumptions (`CD-01`/`CD-06`), (6) open questions, (7) **human review focus**: golden code style, raw-body signature boundary, CSV limits, log redaction. Propose Conventional Commit (`feat(leads): implement F1 missed-call lead intake and CSV import`) and PR summary.

## Stop and ask if
- `CD-01` or `CD-06` lacks an approved assumption or schema in `SPEC-LOCK.md`.
- Any requested intake field includes call audio or clinical content (`SCOPE.md`).
