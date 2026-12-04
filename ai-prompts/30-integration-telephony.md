# 30 — Integration: Telephony Missed-Call Provider · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1.md` (and `24-feature-F5.md`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/ADR.md` (`§ADR-004`), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`)
**Gate:** `CD-01` (telephony provider, webhook signature format or CSV format) and `CD-06` (provider-denied fallback) closed or approved assumptions in `SPEC-LOCK.md`
**Human inputs needed:** Telephony provider sandbox webhook spec & synthetic test secret (`CD-01`), or signed-off CSV fallback format (`CD-06`)
**Produces:** Concrete telephony signature verifier & payload adapter, stale/replay window check, atomic `WebhookEvent` persistence before `2xx`, HTTP-boundary contract tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior integration engineer implementing CallbackDesk's inbound missed-call telephony boundary per `INTEGRATION_CONTRACT_TELEPHONY.md`.

## Context
- `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`:
  - **Inbound webhook:** verify signature over the **raw unparsed body** using `TELEPHONY_WEBHOOK_SECRET` and `crypto.timingSafeEqual`; validate clinic/number mapping and missed-call event type; reject stale/replayed timestamps (`S1`); persist `WebhookEvent` + `MissedCall` atomically **before returning `2xx`** (`ADR-004`).
  - **Idempotency:** unique `(provider, eventId)`; fallback CSV uses deterministic `clinic + sourceCallId + timestamp hash`. Replaying an event twice produces one `MissedCall` and `200`/`202` idempotent response (`TESTING_STRATEGY.md`).
  - **Limits & fallback:** store ONLY caller E.164 number, call timestamp, source/event ID, and clinic mapping — zero call recording URLs/audio or clinical notes. CSV fallback never simulates WhatsApp sends.

## Task
1. Implement concrete provider adapter (`src/server/integrations/telephony/`) matching `CD-01` in `SPEC-LOCK.md`:
   - Read raw request bytes before any JSON parsing for HMAC/header signature verification (`timingSafeEqual`).
   - Enforce replay timestamp window (reject stale timestamps) and atomic `WebhookEvent` deduplication before `2xx`.
   - Map configured clinic missed-call number to `businessId`; reject unknown clinic/event types with `401`/`403`/`422` and sanitized audit log (`S1 V16`).
2. Wire adapter into F1's intake boundary interface (removing any temporary dev stub while keeping unit tests fast via the interface).
3. Write contract tests using synthetic payloads modelled on the documented provider shape (`INTEGRATION_CONTRACT_TELEPHONY.md`) covering valid event, replayed event, bad signature, tampered body, stale timestamp, unknown clinic, and non-missed-call event filtering (`CD-F1-P`, `CD-F1-F`).

## Process
1. **Explore (read-only):** inspect F1 golden files, `INTEGRATION_CONTRACT_TELEPHONY.md`, and `SPEC-LOCK.md` `CD-01`/`CD-06`.
2. **Plan:** summarize signature header/algorithm, timestamp window, `WebhookEvent` tx order, and contract tests in ≤ 6 bullets. Confirm `CD-01`/`CD-06` gate.
3. **Tests first:** write failing contract tests for raw-body signature mismatch, body mutation after signing, stale timestamp, double replay, unknown clinic, and valid missed-call persistence.
4. **Implement:** implement adapter, wire F1 route (`await req.text()` / raw buffer), and log sanitized outcome.
5. **Verify:** run format, lint, typecheck, F1 + telephony contract tests, and `npm audit`.
6. **Self-review:** ensure zero raw caller phone numbers or `TELEPHONY_WEBHOOK_SECRET` fragments appear in error responses or logs.

## Constraints
- Follow `AGENTS.md` and F1 style.
- Standards: `02-STANDARDS.md §S1` (raw-body `timingSafeEqual`, persist-before-ack, sanitized errors), `§S2` (provider docs treated as API facts only), `§S7` (synthetic payloads at boundary).
- Do not build: outbound dialer, call recording download, IVR/voice agent, or live provider calls from automated unit/CI tests (`SCOPE.md`).
- Live provider credentials never enter git or tests (`DEPLOYMENT.md`).

## Acceptance (done means)
- [ ] Raw-body signature verified with `timingSafeEqual`; body modification or forged header fails closed (`401`)
- [ ] Stale timestamps rejected; duplicate `(provider, eventId)` returns idempotent result with 1 `MissedCall` total (`CD-F1-P` / `CD-F1-F`)
- [ ] `WebhookEvent` + `MissedCall` persisted before `2xx` ack
- [ ] Contract tests pass with synthetic payloads; format, lint, typecheck, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If Next.js body buffering alters raw bytes needed for signature verification after 3 attempts, stop and report the exact header/body bytes received vs expected.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs, (3) case IDs covered (`CD-F1-P`, `CD-F1-F`, `Provider replay`), (4) new dependencies (`none`), (5) assumptions (`CD-01`/`CD-06`), (6) open questions, (7) **human review focus**: raw-body verifier, replay window, unknown-clinic denial, zero recording ingestion. Propose Conventional Commit (`feat(telephony): implement raw-body missed-call webhook integration`) and PR summary.

## Stop and ask if
- `CD-01` provider signature header/algorithm or `CD-06` fallback status is still `OPEN` without approval in `SPEC-LOCK.md`.
- Provider webhook requires fetching external call-recording URLs (`SCOPE.md` forbids recording).
