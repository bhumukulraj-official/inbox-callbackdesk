# 53 — Negative, Security & Privacy Tests · CallbackDesk

**Stage:** Test (**RUN IN A FRESH CHAT — write directly from `docs/` & `02-STANDARDS.md`, NOT by copying implementation logic**)
**Mode:** Agent  ·  **Fresh chat:** **YES**
**Run after:** `52-e2e-acceptance.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Route inventory / OpenAPI-free endpoint list (read route paths only; derive expectations strictly from `docs/`)
**Gate:** `CD-04` (masked contact default in exports) closed or approved assumption in `SPEC-LOCK.md`
**Human inputs needed:** Mandatory human security review of every test written in this stage (`02-STANDARDS.md §S2`)
**Produces:** Independent negative security & privacy test suite (`tests/security/`), `ai-prompts/_state/PROGRESS.md`

## Role
You are an application security engineer writing adversarial black-box/grey-box tests for CallbackDesk directly from its specifications in a fresh context.

## Context
- `02-STANDARDS.md §S2`: security-critical tests (auth, role checks, clinic scoping, webhook crypto, validation, privacy redaction) MUST be written from `docs/` in a **fresh chat**, independent of implementation code, and **human-reviewed**.
- `docs/product/PILOT_SPEC.md §2`, `ARCHITECTURE.md`, `TESTING_STRATEGY.md`:
  - **4 Roles vs Forbidden Actions:**
    - Clinic A operator vs Clinic B leads, previews, outbound messages, slots, appointments, exports, audit logs (must deny `403`/`404`).
    - Visitor (Lead 1 token) vs Lead 2 token/slots/appointment, operator endpoints, CSV import, WhatsApp approve/send, exports (must deny `401`/`403`/`404`). Sequential ID probes (`callId`, `slotId`, `appointmentId`, `batchId`) must fail (`CD-F3-F`, `CD-F4-F`).
    - Worker principal vs operator approval (`missed → message_approved`) & clinic/slot configuration (`CD-F2-F`).
    - Anonymous vs leads, previews, CSV import, slots without token, appointments, exports (`CD-F1-F`, `CD-F5-F`).
  - **Webhooks & files:** forged/missing/replayed/stale signatures on telephony & WhatsApp webhooks (`401`/`403`); binary/oversized/malformed CSV upload (`CD-F1-F`); CSV formula cells (`=CMD|...`); path traversal (`../../.env`) on export download (`CD-F5-F`).
  - **Privacy & logs (`§S1 V16`, `§S3`):** raw `bookingToken`, `SESSION_SECRET`, `WHATSAPP_ACCESS_TOKEN`, full WhatsApp message text, and unmasked caller phones must NOT appear in stdout logs, API error bodies, or unapproved exports (`CD-F5-F`). Note: `EXTERNAL_FETCH = NO` (no user-URL SSRF surface exists; verify no open redirect or arbitrary URL fetch params exist).

## Task
1. Inspect ONLY `docs/`, `02-STANDARDS.md`, `SPEC-LOCK.md`, and endpoint paths/schemas to know request shapes — do NOT read internal security implementation details to tailor assertions around bugs.
2. Author comprehensive negative tests in `tests/security/` covering every matrix cell above, embedding `CD-F1-F`–`CD-F5-F` and `§S1`/`§S3` references:
   - Role × endpoint denial matrix (Operator A vs Clinic B, Visitor vs operator/other-visitor, Worker vs approve/config, Anonymous vs everything protected).
   - Auth/session abuses (missing CSRF token, stale/logged-out cookie reuse, login rate limit `429`).
   - Token tampering, wrong-lead token substitution, expired token, sequential ID brute force (`CD-F3-F`, `CD-F4-F`).
   - Raw-body webhook forgery/body-tamper/stale-timestamp on both telephony & WhatsApp routes.
   - CSV masquerade/oversize/row-overflow (`CD-F1-F`), CSV formula injection check (`CD-F5-P`), export path traversal (`../`), and hidden/masked phone verification (`CD-F5-F`).
   - Stdout log capture & error-response inspection proving zero secrets, raw booking tokens, or raw E.164 phones leak during error/failure flows.
3. Run the suite. **If any security test fails because the app allows a forbidden action, DO NOT weaken the test — stop and report the vulnerability.**

## Process
1. **Explore (docs-first):** read `PILOT_SPEC.md`, `ARCHITECTURE.md`, `TESTING_STRATEGY.md`, `INTEGRATION_CONTRACT_*.md`, and `02-STANDARDS.md §S1/S3`.
2. **Plan:** output the full Role × Action negative matrix and threat tests in ≤ 6 bullets.
3. **Write negative tests:** create `tests/security/*.test.ts` strictly asserting expected `401`/`403`/`404`/`409`/`422`/`429` denials and zero leaks.
4. **Verify:** run security suite, full test suite, format, lint, typecheck, and `npm audit`.
5. **Self-review:** flag any failing test as a real security defect (never soften assertions) and request mandatory human review.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2` test integrity rules: NEVER edit product code in this prompt if a security test fails (log defect & fix via `90-bugfix.md`), and NEVER weaken a negative test.
- Run in a fresh chat with synthetic data only.

## Acceptance (done means)
- [ ] Every role (`operator` cross-clinic, `visitor`, `worker`, `anonymous`) tested against every forbidden action (`CD-F1-F`–`CD-F5-F`)
- [ ] Webhook signature forgery, CSRF bypass, token tamper/swap/expiry, sequential ID probe, CSV masquerade/formula injection, and path traversal tested
- [ ] Captured stdout logs & error payloads verified free of raw tokens, secrets, full payloads, and unapproved phones
- [ ] Format, lint, typecheck, security suite pass (or defects reported cleanly without weakening tests); `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If any security test fails due to an app flaw, STOP immediately and list every failing test as a security finding to resolve via `90-bugfix.md` — zero edits to tests to make them pass.

## Output contract
Finish with a **verification report**: (1) files added, (2) commands & outputs, (3) case IDs covered (`CD-F1-F`–`CD-F5-F`, `S1`/`S3` negative checks), (4) new dependencies (`none`), (5) vulnerabilities discovered (if any), (6) open questions, (7) **human review focus (MANDATORY):** verify test matrix completeness against `PILOT_SPEC.md §2` & `TESTING_STRATEGY.md`. Propose Conventional Commit (`test(security): add independent negative security and privacy suite`) and PR summary.

## Stop and ask if
- Any security test fails against the current implementation (escalate as defect).
- Route paths cannot be determined without reading implementation security logic.
