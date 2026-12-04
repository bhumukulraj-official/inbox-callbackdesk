# 21 — Feature F2: Approve & Queue WhatsApp Booking Link · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1.md` (F1 golden example green)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F2`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md` (`§ADR-003`, `§ADR-004`), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example modules in `src/domain/leads/` & route/test patterns from `20-feature-F1.md`
**Gate:** `CD-02` (WhatsApp template/language/mode), `CD-04` (consent wording/test contact), `CD-06` (no simulated send) closed or approved assumptions in `SPEC-LOCK.md`
**Human inputs needed:** Approved template text/placeholders & sandbox recipient confirmation (`CD-02`, `CD-04`)
**Produces:** Message preview renderer, operator approval & retry service/routes, `OutboundMessage` enqueueing with unique idempotency key, operator preview/approval UI, F2 unit & integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing CallbackDesk's operator-approved WhatsApp message preview and queued send slice, mirroring F1.

## Context
- `docs/product/PILOT_SPEC.md §2 F2`, `ADR-003`, `ADR-004`, `INTEGRATION_CONTRACT_WHATSAPP.md`:
  - **Lifecycle:** `missed → message_approved` (operator ONLY); provider acceptance → `message_sent`; provider failure → `send_failed`; manual retry `send_failed → message_approved` reuses the exact same `idempotencyKey`.
  - **Strict separation:** worker **cannot** approve its own sends (`assertNotWorkerSelfApproval`); visitor and anonymous cannot view previews or trigger staff sends (`CD-F2-F`).
  - **Validation:** only approved template/version (`WHATSAPP_TEMPLATE_NAME`/`WHATSAPP_TEMPLATE_LANGUAGE`), lead with valid consent and no opt-out, unexpired booking token scoped to that lead.
  - **Idempotency:** key = deterministic hash of `leadId + templateVersion + bookingLinkKey`. Never mark `message_sent` without provider acceptance evidence (`CD-F2-F`).
  - **Empty/error states:** no eligible lead shows no send button while still allowing operator to inspect the approved template; failures show sanitized error & retry button, never "sent".

## Task
1. Build pure domain logic (`src/domain/messaging/`) mirroring F1 style: approved template rendering (`MessagePreview`), idempotency-key builder, eligibility & state-transition validator (`missed` → `message_approved`, `send_failed` → `message_approved`, consent/opt-out & token-expiry checks).
2. Build operator-only preview, approve-and-enqueue, and retry endpoints (`requireOperator` + CSRF + `businessId` check + `AuditEntry`), persisting `MessagePreview` and `OutboundMessage` transactionally and invoking a WhatsApp sender boundary interface (concrete HTTP client wired in `31`, background loop in `35`).
3. Build operator UI view for inspecting approved template preview, approving send, viewing delivery/retryable `send_failed` status, and zero send action when no lead is eligible.
4. Write unit & real-DB integration tests with a boundary fake sender covering `CD-F2-P` and every `CD-F2-F` failure condition.

## Process
1. **Explore (read-only):** inspect F1 golden files, `15` worker/operator guards, and `INTEGRATION_CONTRACT_WHATSAPP.md`.
2. **Plan:** state files, DB transaction boundaries, idempotency key formula, and `CD-F2-P/F` tests in ≤ 6 bullets. Confirm `CD-02`/`CD-04`/`CD-06` gates.
3. **Tests first:** write failing unit & DB integration tests for `CD-F2-P` and `CD-F2-F` (worker self-approval rejected, unapproved template rejected, expired token rejected, opted-out contact rejected, provider timeout leaves `send_failed` not `message_sent`, retry reuses idempotency key).
4. **Implement:** implement domain, service, routes, and UI mirroring F1.
5. **Verify:** run format, lint, typecheck, F2 tests, and `npm audit`.
6. **Self-review:** verify no raw booking token or full phone number written into `AuditEntry` or logs.

## Constraints
- Follow `AGENTS.md` and imitate F1's module layout.
- Standards: `02-STANDARDS.md §S1` (operator-only approval, clinic scope, redacted logs), `§S3` (consent & opt-out enforcement before send), `§S6` (idempotency key & state machine enforcement).
- Do not build: free-form custom WhatsApp text composer, bulk campaign sender, or inbound AI WhatsApp chatbot (`INTEGRATION_CONTRACT_WHATSAPP.md`, `SCOPE.md`).
- Never fake provider acceptance (`CD-06`).

## Acceptance (done means)
- [ ] `CD-F2-P`: operator approves exact template/version for consented lead; boundary send records provider ID & `message_sent`
- [ ] `CD-F2-F`: worker self-approval, unapproved template, expired token, opt-out, invalid recipient, and timeout leave `send_failed` (never `message_sent`); retry reuses same key
- [ ] Empty eligible-lead state displays template safely with zero send button
- [ ] Format, lint, typecheck, F2 tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If transactional state transitions or idempotency reuse conflicts with DB constraints after 3 attempts, stop and report exact SQL/test trace.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & real test output, (3) case IDs covered (`CD-F2-P`, `CD-F2-F`), (4) new dependencies (`none`), (5) assumptions (`CD-02`/`CD-04`/`CD-06`), (6) open questions, (7) **human review focus**: worker self-approval guard, idempotency key, consent gate, `send_failed` semantics. Propose Conventional Commit (`feat(messaging): implement F2 WhatsApp preview, approval and queued send`) and PR summary.

## Stop and ask if
- `CD-02`, `CD-04`, or `CD-06` lacks closure or approved assumption in `SPEC-LOCK.md`.
- Any template placeholder requires clinical or unapproved personal fields.
