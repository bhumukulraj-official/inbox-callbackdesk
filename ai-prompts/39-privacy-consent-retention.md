# 39 — Privacy, Consent, Opt-Out & Retention · CallbackDesk

**Stage:** Build (`PERSONAL_DATA = YES`: `02-STANDARDS.md §S3` DPDP Act 2023 / Rules 2025 technical hooks)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F2`, `§3 CD-04`), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1/F2/worker modules (`20`, `21`, `35`)
**Gate:** `CD-04` (consent wording, test contacts, export phone masking) closed or approved assumption in `SPEC-LOCK.md`
**Human inputs needed:** Clinic owner's plain-language notice text & clinic grievance contact details (`CD-04`); counsel review note (technical hooks only — never claim statutory compliance)
**Produces:** Standalone plain-language notice & privacy link, affirmative `ConsentRecord` capture (no pre-ticked boxes), one-step opt-out/withdrawal endpoint & UI, visitor/operator data access/correction/erasure-anonymisation service, retention cleanup extension, data inventory draft, privacy tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior privacy-engineering/backend developer implementing CallbackDesk's DPDP technical hooks (`02-STANDARDS.md §S3`).

## Context
- `02-STANDARDS.md §S3` (DPDP Act 2023 & Rules 2025; core obligations noted for 13 May 2027) is stricter than `PILOT_SPEC.md` alone (`00-PLAYBOOK.md §7`):
  - **Notice & consent (Rule 3):** standalone plain-language notice stating what data is collected (`callerPhone`, appointment slot/contact), exact purpose ("missed-call follow-up & appointment booking"), `noticeVersion`, rights/erasure path, and clinic grievance contact. Affirmative consent only (zero pre-ticked boxes); record `{ actor, purpose, noticeVersion, channel, timestamp }`.
  - **Withdrawal / opt-out (`INTEGRATION_CONTRACT_WHATSAPP.md`):** withdrawal must be as easy as giving consent and immediately suppress future WhatsApp sends (`21`/`35` check consent & opt-out before sending).
  - **Rights & retention:** provide operator & token-scoped visitor mechanisms to view, correct, or request erasure/anonymisation of contact data while retaining anonymized `AuditEntry` logs (Rule 6: 1-year security log retention without raw PII). Extend worker retention job (`35`) for approved lead/consent retention windows.
  - **Minors check (Rule 10):** confirm `SPEC-LOCK.md` status (`CD-04`); never silently collect minor parental-consent data without counsel sign-off.

## Task
1. Build standalone public privacy notice page (`/privacy`) displaying clinic identity, itemized personal data, specific booking purpose, `noticeVersion`, grievance contact, and withdrawal instructions (`CD-04`).
2. Add affirmative consent/opt-out service & UI (`src/domain/privacy/`, routes & visitor booking opt-out link):
   - Record affirmative `ConsentRecord` entries (zero pre-checked checkboxes).
   - Provide one-click/one-step opt-out/withdrawal (token-scoped for visitor + operator manual opt-out button) updating `ConsentRecord` and immediately blocking pending/future `OutboundMessage` sends (`CD-F2-F`).
3. Implement operator-assisted & token-scoped data correction / erasure-anonymisation flow: anonymize `MissedCall.callerPhone` & `Appointment.patientContact` (preserving slot accounting & PII-free `AuditEntry`) when legally/clinically releasable per `CD-04`.
4. Extend `35` retention cleanup to purge/anonymize stale unbooked leads & expired exports past clinic-approved retention days while keeping PII-free `AuditEntry` records.
5. Draft `ai-prompts/_state/DATA-INVENTORY.md` (inputs for `72` handover): fields, tables, purpose, retention, processors (hosting/DB, telephony, WhatsApp). Write unit & real-DB tests for opt-out suppression, affirmative consent, anonymisation, and retention cleanup.

## Process
1. **Explore (read-only):** inspect `14` `ConsentRecord`/`AuditEntry`, `21`, `35`, `INTEGRATION_CONTRACT_WHATSAPP.md`, and `SPEC-LOCK.md` `CD-04`.
2. **Plan:** outline consent/opt-out flow, anonymisation boundary, retention policy, and privacy tests in ≤ 6 bullets. Confirm `CD-04` gate.
3. **Tests first:** write failing tests proving (a) opted-out lead blocks F2 approval & worker send (`CD-F2-F`), (b) withdrawal requires single clear action without login barrier for valid token, (c) erasure anonymizes phone fields while preserving slot/audit integrity without PII, and (d) retention cleanup respects `AuditEntry` preservation.
4. **Implement:** build privacy notice, consent/opt-out routes, anonymisation service, retention extension, and data inventory draft.
5. **Verify:** run format, lint, typecheck, privacy tests, and `npm audit`.
6. **Self-review:** verify zero claims of "DPDP compliant" appear anywhere in UI/docs (label items for client counsel review) and zero PII leaked during anonymisation logs.

## Constraints
- Follow `AGENTS.md` and F1 style.
- Standards: `02-STANDARDS.md §S3` (Rule 3 notice/consent/withdrawal, access/correction/erasure, Rule 6 retention & PII-free logs, Rule 10 minor-flag check), `§S1` (clinic & token auth on erasure/correction).
- Do not build: marketing consent toggles, cookie ad trackers, or automated legal compliance certificates (`SCOPE.md`).

## Acceptance (done means)
- [ ] Standalone `/privacy` notice renders itemized data, purpose, `noticeVersion`, grievance contact, and withdrawal instructions (`CD-04`)
- [ ] Opt-out / withdrawal immediately prevents F2 approval and worker WhatsApp sends (`CD-F2-F`)
- [ ] Access, correction, and erasure/anonymisation preserve DB referential integrity and PII-free `AuditEntry` logs
- [ ] Retention job tested against synthetic expired leads/exports; `DATA-INVENTORY.md` drafted without claiming legal compliance
- [ ] Format, lint, typecheck, privacy tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If anonymisation breaks unique constraints or foreign keys on `MissedCall`/`Appointment` after 3 attempts, stop and propose a forward migration plan rather than loosening DB constraints.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs, (3) case IDs covered (`CD-F2-F` opt-out block, `§S3` privacy technical hooks), (4) new dependencies (`none`), (5) assumptions (`CD-04` notice/retention), (6) items requiring client legal counsel review, (7) **human review focus**: opt-out send block, erasure/anonymisation SQL, `/privacy` wording, retention window. Propose Conventional Commit (`feat(privacy): add DPDP notice, consent opt-out, erasure and retention`) and PR summary.

## Stop and ask if
- `CD-04` notice wording, grievance contact, or pediatric/minor status is completely missing in `SPEC-LOCK.md`.
- Client expects retention rules that contradict Rule 6 security logging.
