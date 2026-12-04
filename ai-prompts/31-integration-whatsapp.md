# 31 — Integration: WhatsApp Provider & Delivery Webhook · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `30-integration-telephony.md` (and `21-feature-F2.md`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ADR.md` (`§ADR-004`), `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S5`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`) and `21-feature-F2.md`
**Gate:** `CD-02` (WhatsApp provider, business number, template/language, sandbox/live mode), `CD-04` (consent/test contacts), `CD-06` (no simulated acceptance) closed or approved assumptions in `SPEC-LOCK.md`
**Human inputs needed:** Sandbox API docs/shape & test recipient configuration (`CD-02`, `CD-04`); never commit live tokens
**Produces:** Concrete WhatsApp HTTP client (timeout, template pin, sanitized error), inbound delivery/status webhook route, `WebhookEvent` dedupe, boundary fake server contract tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior integration engineer implementing CallbackDesk's outbound WhatsApp client and delivery status callback per `INTEGRATION_CONTRACT_WHATSAPP.md`.

## Context
- `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`:
  - **Outbound send:** calls `WHATSAPP_API_BASE_URL` using `WHATSAPP_ACCESS_TOKEN` & `WHATSAPP_PHONE_NUMBER_ID` with pinned `WHATSAPP_TEMPLATE_NAME` & `WHATSAPP_TEMPLATE_LANGUAGE`. Sandbox/test recipient mode enforced until `CD-02` live approval.
  - **Idempotency & failure:** passes `OutboundMessage.idempotencyKey`; provider timeout, rate limit (`429`), invalid recipient, or template denial returns a typed transient/permanent failure leaving `send_failed` and **never** `message_sent` (`CD-F2-F`).
  - **Inbound status webhook:** verifies `WHATSAPP_WEBHOOK_SECRET` over the raw body (`timingSafeEqual`), deduplicates provider event IDs atomically, maps provider message ID back to `OutboundMessage`, and persists delivery/failure status before `2xx` ack.
  - **Consent & privacy:** rejects send if opt-out recorded (`39` deepens); logs exclude tokens, full phones, and full message text.

## Task
1. Implement concrete WhatsApp HTTP client (`src/server/integrations/whatsapp/`):
   - Strict `AbortSignal.timeout(...)` on outbound calls; zero unbounded waits (`S5`).
   - Template/version/language pinning from config + explicit sandbox-recipient allowlist check when `WHATSAPP_MODE=sandbox`.
   - Classify responses into `accepted` (with `providerMessageId`), `transient_error` (retryable: timeout, `429`, `5xx`), or `permanent_error` (stop for operator review: denied template, invalid number, auth failure); sanitize provider error messages before DB storage.
2. Implement inbound WhatsApp delivery/status webhook route verifying raw-body signature (`timingSafeEqual`), deduplicating by provider event ID in PostgreSQL, and updating `OutboundMessage` status idempotently.
3. Write HTTP-boundary contract tests (local fake HTTP server / `msw`-free `http.createServer` or fetch fake at HTTP boundary — never mocking the client module itself) covering `CD-F2-P`, `CD-F2-F`, timeout, rate limit, template denial, forged webhook signature, and replayed delivery status.

## Process
1. **Explore (read-only):** inspect `21` F2 sender boundary, `INTEGRATION_CONTRACT_WHATSAPP.md`, and `SPEC-LOCK.md` `CD-02`.
2. **Plan:** outline request/response mapping, sandbox guard, transient-vs-permanent taxonomy, delivery webhook dedupe, and contract tests in ≤ 6 bullets. Confirm `CD-02`/`CD-04`/`CD-06` gates.
3. **Tests first:** write failing HTTP-boundary contract tests for accepted send, timeout-after-accept, `429` transient error, `400` invalid template permanent error, raw-body webhook forgery, and duplicate delivery callback.
4. **Implement:** build client and webhook handler cleanly; wire into `21` sender boundary.
5. **Verify:** run format, lint, typecheck, WhatsApp contract tests, and `npm audit`.
6. **Self-review:** verify no `WHATSAPP_ACCESS_TOKEN`, template payload PII, or raw phone numbers appear in `sanitizedError` or stdout logs.

## Constraints
- Follow `AGENTS.md` and F1 patterns.
- Standards: `02-STANDARDS.md §S1` (raw-body `timingSafeEqual`, server secrets, sanitized errors), `§S3` (opt-out check), `§S5` (timeouts & graceful degradation), `§S7` (HTTP boundary fake, synthetic shapes).
- Do not build: free-form text send, inbound chat webhook processing/bot, or bulk template broadcast (`INTEGRATION_CONTRACT_WHATSAPP.md`).
- Never simulate send success in production/staging paths (`CD-06`).

## Acceptance (done means)
- [ ] `CD-F2-P`: valid approved send records `providerId` and handles delivery status webhook idempotently
- [ ] `CD-F2-F`: timeout, `429`, bad template, invalid recipient, and sandbox mismatch fail safely into retryable/permanent `send_failed` (never `message_sent`)
- [ ] Forged delivery webhook returns `401`; replayed status event processes once
- [ ] Format, lint, typecheck, HTTP-boundary tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If provider payload parsing or sandbox mode checks conflict with `SPEC-LOCK.md` after 3 attempts, stop and report exact payload fields and test output.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs, (3) case IDs covered (`CD-F2-P`, `CD-F2-F`, `Timeout/retry safety`), (4) new dependencies (`none`), (5) assumptions (`CD-02`/`CD-04`/`CD-06`), (6) open questions, (7) **human review focus**: raw-body webhook signature, error sanitization, sandbox guard, timeout config. Propose Conventional Commit (`feat(whatsapp): implement WhatsApp provider client and delivery webhook`) and PR summary.

## Stop and ask if
- `CD-02` provider API shape, template name/language, or `CD-06` send decision is missing from `SPEC-LOCK.md`.
- Client requests inbound conversational bot handling (`SCOPE.md` exclusion).
