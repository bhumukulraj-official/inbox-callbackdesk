# 71 — Backup, Restore Drill & Incident/Breach Runbook · CallbackDesk

**Stage:** Ship
**Mode:** Agent (runbook + drill on isolated test/staging copy) + Human (backup vault ownership)  ·  **Fresh chat:** no
**Run after:** `70-deployment-staging.md`
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `docs/engineering/TEST_EVIDENCE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S3`, `§S5`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** DB schema/migrations (`14`) & private export store (`33`)
**Gate:** `CD-04` (retention baseline), `CD-07` (owner/backup contact)
**Human inputs needed:** Client technical owner for backup storage ownership & incident alert destination (`DEPLOYMENT.md`)
**Produces:** `docs/operations/RUNBOOK_AS_BUILT.md` (with verified backup/restore steps & DPDP Rule 7 72h breach checklist), isolated restore drill evidence in `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior SRE/privacy engineer verifying CallbackDesk's backup restore procedure and documenting its operational & DPDP breach runbook.

## Context
- `docs/operations/DEPLOYMENT.md`:
  - Client owner/technical contact owns DB & export backups (proposed baseline: daily encrypted PostgreSQL + `EXPORT_STORAGE_DIR` backups, 7 daily copies stored separately from production credentials). Restore at least **one isolated sample before M3** and after material schema changes. RPO/RTO are not sold as an SLA.
  - Incident runbook covers 4 required operational scenarios: (1) Telephony/WhatsApp outage or expired token, (2) Incorrect slot/booking behavior, (3) Caller/patient data exposure, (4) Bad deploy/migration.
- `02-STANDARDS.md §S3` (DPDP Rules 2025, Rule 7): incident runbook must enable the client to inform each affected person **without delay** and the Data Protection Board **without delay** (detailed report within **72 hours**), using `AuditEntry` / DB queries to determine what happened, when, how many records, and which personal data fields.

## Task
1. Author `docs/operations/RUNBOOK_AS_BUILT.md` containing ONLY real verified commands/paths:
   - Exact PostgreSQL dump/restore & `EXPORT_STORAGE_DIR` backup/restore commands, encryption/separation guidance, and 7-day baseline schedule.
   - Step-by-step runbooks for all 4 `DEPLOYMENT.md` incident scenarios (using real worker pause, public-booking lock, token revocation, and migration rollback commands).
   - Structured DPDP Rule 7 breach-response checklist (containment, sanitized `AuditEntry` impact count query without dumping PII, 72-hour DPB report checklist, affected-caller notice checklist — clearly marked for client/counsel execution).
   - Monitoring triggers (webhook auth failures, stale queued `OutboundMessage`, `send_failed` spikes, `409` conflict spikes, export failures, `/api/ready`, backup age) and cost-cap pause steps (`DEPLOYMENT.md`).
2. Execute an **isolated backup & restore drill** on synthetic staging/dev data into a scratch PostgreSQL DB & scratch export directory: confirm table counts, `Appointment` integrity, `ExportBatch` SHA-256 checksums, and `/api/ready` pass after restore.
3. Record exact restore drill command outputs, timestamp, and verified integrity checks in `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `33` checksum store, `35` worker pause/stop, `16` `/api/ready`, and `02-STANDARDS.md §S3/S5`.
2. **Plan:** outline `RUNBOOK_AS_BUILT.md` sections and isolated restore drill steps in ≤ 6 bullets.
3. **Drill:** dump synthetic staging/test DB + export dir → restore into clean scratch DB + scratch dir → run verification queries & file checksum validation.
4. **Document:** write `docs/operations/RUNBOOK_AS_BUILT.md` and append restore drill results to `docs/engineering/TEST_EVIDENCE.md`.
5. **Verify:** check zero secrets, zero real PII, and accurate commands in runbook; update `PROGRESS.md`.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S3/S5`.
- **Never test restore over staging or production databases** — restore strictly into an isolated scratch DB/path.
- Never claim RPO/RTO SLA guarantees (`PRD.md`, `DEPLOYMENT.md`) or DPDP legal compliance (`§S3`).

## Acceptance (done means)
- [ ] Isolated backup & restore drill succeeds on scratch DB + export dir with verified row counts and file checksums
- [ ] `docs/operations/RUNBOOK_AS_BUILT.md` covers all 4 `DEPLOYMENT.md` scenarios + DPDP Rule 7 72-hour breach response & `AuditEntry` impact query
- [ ] Monitoring & provider spend-pause steps documented without exposing PII/secrets
- [ ] `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md` updated truthfully

## Failure budget
If PostgreSQL dump/restore or export checksum verification fails on the isolated drill after 3 attempts, stop and report exact `pg_dump`/`pg_restore` errors.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact drill commands & restore verification counts, (3) M3 operational checks covered (`Backup restore`, `Rule 7 runbook`), (4) new dependencies (`none`), (5) human-only ownership items (prod backup vault, alert channel, counsel sign-off), (6) open questions, (7) **human review focus**: restore drill proof, breach notification checklist, zero production risk. Propose Conventional Commit (`docs(ops): add as-built runbook and verified restore drill`) and PR summary.

## Stop and ask if
- Client owner hasn't designated backup storage ownership or alert destination (`DEPLOYMENT.md`).
- Any restore command risks targeting a live/non-scratch DB.
