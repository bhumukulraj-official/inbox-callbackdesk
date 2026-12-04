# 10 — Discovery & Spec Lock · CallbackDesk

**Stage:** Start
**Mode:** Plan then Agent (read-only on product/docs; writes state ledger only)  ·  **Fresh chat:** yes
**Run after:** None (first prompt in suite)
**Attach / @-reference:** `README.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `internal-files/*`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** `CD-01`, `CD-02`, `CD-03`, `CD-04`, `CD-06`, `CD-07`, `CD-08`
**Human inputs needed:** Owner/studio answers to open decisions `CD-01`–`CD-04` and `CD-06`–`CD-08` (or explicit approval of proposed defaults)
**Produces:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md` (status update only)

## Role
You are a staff engineer preparing a bounded ₹35,000 CallbackDesk pilot before any implementation begins.

## Context
- `docs/product/PILOT_SPEC.md §3` lists `CD-01`–`CD-04`, `CD-06`, `CD-07` as build/acceptance blockers, `CD-05` as resolved, and `CD-08` as a commercial gate.
- `docs/architecture/ADR.md` locks Next.js + PostgreSQL + bounded worker + signed single-lead booking tokens, while `docs/operations/DEPLOYMENT.md` only *proposes* Prisma (`npx prisma migrate deploy`), Vitest/test runner, and `EXPORT_STORAGE_DIR`.
- `docs/product/SCOPE.md` limits pilot to 1 clinic/operator/number/template, yet `docs/architecture/ARCHITECTURE.md` and `docs/engineering/TESTING_STRATEGY.md` require `businessId` isolation and cross-clinic denial proof.
- `docs/product/PILOT_SPEC.md §3` (`CD-03`) mentions reschedule rules while state rules only define `missed → message_approved → message_sent → slot_picked → booked → exported` plus `send_failed` and cancellation.

## Task
Produce `ai-prompts/_state/SPEC-LOCK.md` only (do not edit `docs/` or `internal-files/`, and write zero product code). Include:
1. Open-decision ledger (`CD-01`–`CD-08`) plus technical gaps (ORM choice, operator auth method, booking token TTL, private export path, retention days).
2. Conservative default for every unclosed item marked `ASSUMPTION — needs owner approval`.
3. Confirmation table of CallbackDesk's 14 risk flags (`FILE_UPLOAD`, `INBOUND_WEBHOOK`, `PERSONAL_DATA`, `SCHEDULER`, `PUBLIC_UI` = `YES`; `PAYMENTS`, `LLM`, `EXTERNAL_FETCH`, `MINORS`, `MULTI_TENANT` [SaaS UI out, `businessId` scoping in], `REALTIME`, `PDF_OR_DOCX_EXPORT`, `EXTERNAL_API_EXPOSED`, `SENSITIVE_DATA` [no clinical records; clinic-contact safeguards active] = `NO`) and data classification.
4. Up to 7 sharp questions blocking M1/build readiness for the client owner & studio lead.

## Process
1. **Explore (read-only):** read every attached planning doc and verify all `CD-*` IDs, state transitions, and env proposals.
2. **Plan:** summarize the ledger structure in ≤ 6 bullets and confirm no `docs/` or source files will be touched.
3. **Write `SPEC-LOCK.md`:** draft the complete open-decision table, conservative defaults, risk flags, and ≤ 7 owner questions.
4. **Verify:** cross-check every claim against `docs/` line-by-line; update `ai-prompts/_state/PROGRESS.md`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Keep scope strictly within `docs/product/SCOPE.md`.
- Standards: `02-STANDARDS.md §S1` (clinic isolation & token scope), `§S3` (DPDP notice/retention defaults & minor confirmation under `CD-04`), `§S6` (UTC/IST, E.164, optimistic version).
- Do not build: voice agent, call recording, clinical records, multi-branch SaaS, WhatsApp bots, payment checkout, or simulated provider acceptance.
- Do not invent provider names, webhook formats, or template wording; record unknowns as `OPEN` + `ASSUMPTION`.
- Never edit `docs/` or `internal-files/`.

## Acceptance (done means)
- [ ] `ai-prompts/_state/SPEC-LOCK.md` covers `CD-01`–`CD-08`, technical gaps, 14 risk flags, and data classification
- [ ] Every unclosed decision has an explicit `ASSUMPTION — needs owner approval` default and owner
- [ ] At most 7 concise, concrete questions posed for client owner / studio lead
- [ ] Zero files touched outside `ai-prompts/_state/SPEC-LOCK.md` and `ai-prompts/_state/PROGRESS.md`

## Failure budget
If doc references appear contradictory after re-reading `PILOT_SPEC.md`, `ARCHITECTURE.md`, and `SCOPE.md`, stop and record the exact contradiction in `SPEC-LOCK.md` without guessing a business policy.

## Output contract
Finish with a **verification report**: (1) files changed, (2) checks/cross-references verified, (3) case IDs addressed (`none — spec lock`), (4) new dependencies (`none`), (5) assumptions proposed, (6) the ≤ 7 owner questions, (7) **human review focus**: owner answers required before running `11-plan.md` and `14+`. Propose one Conventional Commit (`docs(state): lock open decisions and risk baseline`) and PR summary.

## Stop and ask if
- Any file outside `ai-prompts/_state/` would need edits.
- The owner wants to expand scope beyond single-clinic missed-call booking (route to `91-change-request.md`).
