# 72 — Handover Pack & CHANGELOG · CallbackDesk

**Stage:** Ship (**As-built facts only; never edit `docs/handover/HANDOVER.md` directly — `73` proposes diffs**)
**Mode:** Agent (writes new handover artifacts) + Human (secret rotation, account invites, commercial close `CD-08`)  ·  **Fresh chat:** no
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/architecture/ADR.md`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/DATA-INVENTORY.md`, `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S3`, `§S8`, `§S13`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Actual built repo (`src/`, `prisma/`, `package.json`, `.env.example`, `README.md`)
**Gate:** `CD-08` flagged for commercial/IP handover completion
**Human inputs needed:** Client hosting/provider account ownership transfer, rotation of all temporary secrets, removal of studio dev access (`HANDOVER.md`)
**Produces:** `docs/handover/AS_BUILT_HANDOVER.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0 at `0.x.y`), updated `README.md` (if final commands changed), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior delivery engineer assembling CallbackDesk's factual as-built handover pack for the clinic owner.

## Context
- `docs/handover/HANDOVER.md` & `02-STANDARDS.md §S13` require transferring: real source + lockfile, verified run/worker/test commands, redacted `.env.example`, migrations, provider webhook configurations, synthetic fixtures, CSV/ICS samples, data inventory & processor list (`§S3`), dependency/license notices (`63`), secret rotation instructions, and known limitations — documenting ONLY what actually exists in final code.
- `02-STANDARDS.md §S8`: keep `CHANGELOG.md` in Keep a Changelog 1.1.0 format; version stays `0.x.y` (SemVer) until the named signatory (`CD-07`) accepts M3 (`1.0.0` is human-tagged after acceptance).
- `docs/handover/HANDOVER.md`: never label CallbackDesk delivered, provider-approved, paid, or compliant without real recorded evidence and client sign-off.

## Task
1. Inspect the built codebase, `TEST_EVIDENCE.md`, `DATA-INVENTORY.md`, `SUPPLY-CHAIN-AUDIT.md`, `SPEC-LOCK.md`, and `ADR.md` to ensure every statement reflects actual code & verified tests.
2. Create `docs/handover/AS_BUILT_HANDOVER.md` containing:
   - As-built architecture summary + list of any new ADRs recorded for deviations from `docs/architecture/ADR.md`.
   - Verified operational commands (`README.md` parity), env variable list with rotation steps (names & purpose only — zero values!), and worker/webhook setup steps.
   - Complete Data Inventory & Processor register (hosting/DB, telephony provider, WhatsApp provider) from `39` + `DATA-INVENTORY.md`, noting items requiring client legal counsel review (`§S3`).
   - Dependency & license summary from `63`.
   - Known limitations, explicitly excluded scope (`SCOPE.md`), unclosed `CD-*` gates, and Human-Only Handover Checklist (invite client to own hosting/telephony/WhatsApp accounts, rotate temporary secrets, remove developer access after F1–F5 verification).
3. Create `CHANGELOG.md` (Keep a Changelog 1.1.0, `0.x.y` pre-acceptance version matching `package.json`).

## Process
1. **Explore (read-only):** verify actual files, routes, env schema, `TEST_EVIDENCE.md`, `DATA-INVENTORY.md`, and `SUPPLY-CHAIN-AUDIT.md`.
2. **Plan:** confirm exact sections of `AS_BUILT_HANDOVER.md` and `CHANGELOG.md` in ≤ 6 bullets.
3. **Write docs:** author `docs/handover/AS_BUILT_HANDOVER.md` and `CHANGELOG.md` cleanly from verified repo facts only.
4. **Verify:** cross-check every file path, env var name, and test status mentioned against the repo (`README.md` commands work, zero secrets/PII included). Update `PROGRESS.md`.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S3/S8/S13`.
- **Never edit `docs/handover/HANDOVER.md` or `internal-files/*`** (`73` proposes updates only).
- Never claim legal/DPDP/PCI compliance, market SLA guarantees, payment receipt, or final client acceptance.

## Acceptance (done means)
- [ ] `docs/handover/AS_BUILT_HANDOVER.md` reflects only verified built code, real commands, data inventory/processors, licenses, secret rotation steps, and known limitations
- [ ] `CHANGELOG.md` follows Keep a Changelog 1.1.0 at `0.x.y` (never `1.0.0` pre-acceptance)
- [ ] Zero real secrets, zero real phone numbers, zero unverified claims
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If any doc discrepancy between code and `SPEC-LOCK.md` / `ADR.md` is spotted while compiling handover, stop and record an explicit ADR deviation or known limitation rather than misstating behaviour.

## Output contract
Finish with a **verification report**: (1) files changed, (2) accuracy cross-checks performed, (3) deliverables ready vs human-only handover actions remaining (secret rotation, account transfer, `CD-08` commercial/IP close), (4) new dependencies (`none`), (5) deviations/ADRs recorded, (6) open items, (7) **human review focus**: secret rotation steps, processor list, known limitations truthfulness. Propose Conventional Commit (`docs(handover): add as-built handover pack and changelog`) and PR summary.

## Stop and ask if
- Any code behaviour differs materially from `ADR.md` without an approved deviation record.
- Temporary credentials or real contacts appear in any sample/fixture file.
