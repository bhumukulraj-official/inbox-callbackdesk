# 24 — Feature F5: Front-Desk CSV & ICS Appointment Export · CallbackDesk

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `23-feature-F4.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F5`, `§3 CD-04`), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md` (`§ADR-004`), `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S3`, `§S6`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`)
**Gate:** `CD-04` (whether full phone numbers are permitted in exports; default is masked) closed or approved assumption in `SPEC-LOCK.md`
**Human inputs needed:** Confirmation of `CD-04` export contact masking rule and approved resource/clinician label (`CD-03`)
**Produces:** CSV & RFC-5545 ICS pure serializers, `ExportBatch` service/routes (`booked → exported`), private file download handler, operator export UI, F5 unit & integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing CallbackDesk's clinic-scoped, privacy-safe CSV and ICS export slice.

## Context
- `docs/product/PILOT_SPEC.md §2 F5` & `ARCHITECTURE.md`:
  - **Actor:** clinic operator (`requireOperator`, `businessId`-scoped) ONLY; anonymous, visitor, and cross-clinic exports denied (`CD-F5-F`).
  - **Output:** `ExportBatch(id, businessId, rangeStart, rangeEnd, format, status, rowCount, checksum, createdBy)` + CSV/ICS output containing appointment reference, clinic date/time (`CLINIC_TIME_ZONE`), approved clinician/resource if configured, contact masked by default (`CD-04`), and status.
  - **State rules:** successful export transitions exported `booked` appointments to `exported`; empty date range shows a true empty state (zero fabricated rows); failed export leaves appointments `booked` and `ExportBatch` retryable without data corruption (`CD-F5-F`).
  - **Security (`02-STANDARDS.md §S1`):** neutralize CSV spreadsheet formula injection (`=`, `+`, `-`, `@`, `\t`, `\r` prefixing), sanitize ICS field newlines, and keep files out of public directories (private download stream hardened in `33`).

## Task
1. Build pure domain serializers (`src/domain/exports/`) mirroring F1: CSV serializer (with formula-injection neutralization & masked-phone helper), RFC-5545 ICS serializer (UTC `DTSTAMP`, clinic-timezone `DTSTART`/`DTEND`, escaped text), and SHA-256 checksum calculator.
2. Build export service & routes (`POST /api/exports`, `GET /api/exports/[batchId]/download`) checking `requireOperator`, validating date range (`rangeStart <= rangeEnd`, bounded range), writing `ExportBatch` + transitioning `booked → exported` transactionally only when non-empty and serialization/storage succeeds (`CD-F5-P` / `CD-F5-F`).
3. Build operator export UI: date range selector, CSV/ICS trigger, empty-range notice, batch history table with checksum/status, and retry button on failed batches.
4. Write unit tests (CSV formula neutralization, ICS structure, phone masking default, empty-range guard) and real-DB integration tests for `CD-F5-P` and `CD-F5-F`.

## Process
1. **Explore (read-only):** inspect F1 anchor, `14` `ExportBatch` model, `23` `Appointment`, and `SPEC-LOCK.md` `CD-04`.
2. **Plan:** state serialization rules, storage interface (hardened in `33`), transactional `booked → exported` rule, and `CD-F5-P/F` tests in ≤ 6 bullets. Confirm `CD-04` gate.
3. **Tests first:** write failing unit & integration tests for `CD-F5-P` (CSV & ICS contents, masked phone, `booked → exported`, checksum, `AuditEntry`) and `CD-F5-F` (empty range returns empty state with 0 fabricated rows, failed write leaves `booked`, visitor/anonymous/cross-clinic export denied, unapproved full phone excluded, CSV formula cell neutralized).
4. **Implement:** implement serializers, export service, routes, and UI cleanly.
5. **Verify:** run format, lint, typecheck, F5 tests, and `npm audit`.
6. **Self-review:** verify zero full phone numbers appear unless `CD-04` explicitly permits and zero files written under `public/`.

## Constraints
- Follow `AGENTS.md` and F1's structure.
- Standards: `02-STANDARDS.md §S1` (clinic-scoped auth, CSV injection defense, private export path), `§S3` (masked contact default), `§S6` (UTC/IST timestamps, bounded date range).
- Do not build: PDF/DOCX exports, third-party EHR/practice-management sync, or automated email attachments (`SCOPE.md`).

## Acceptance (done means)
- [ ] `CD-F5-P`: operator exports range as valid CSV & ICS with opaque ref, clinic time, approved resource, masked phone, checksum, and `exported` state
- [ ] `CD-F5-F`: empty range produces true empty state; failed export stays retryable and keeps `booked`; visitor/anon/cross-clinic denied; unapproved full phone excluded
- [ ] CSV cells beginning with `=`, `+`, `-`, `@` are neutralized cleanly
- [ ] Format, lint, typecheck, F5 tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If ICS timezone formatting or transactional export-failure rollback proves flaky after 3 attempts, stop and report the exact failure output.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & real test output, (3) case IDs covered (`CD-F5-P`, `CD-F5-F`), (4) new dependencies (`none`), (5) assumptions (`CD-04`), (6) open questions, (7) **human review focus**: phone-masking toggle gating, CSV formula neutralization, private download auth. Propose Conventional Commit (`feat(exports): implement F5 CSV and ICS appointment export`) and PR summary.

## Stop and ask if
- `CD-04` export phone-masking decision is unconfirmed in `SPEC-LOCK.md`.
- Any requested export field includes clinical notes or unapproved PII.
