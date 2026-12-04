# 73 — M1–M3 Release Gate & Definition-of-Done Audit · CallbackDesk

**Stage:** Ship (**Read-only audit on repo docs & `internal-files/` — NEVER apply edits to `HANDOVER.md` or `internal-files/delivery.md`; propose diffs only!**)
**Mode:** Plan (Read-only audit writing `ai-prompts/_state/RELEASE-GATE-AUDIT.md` & `PROGRESS.md` only)  ·  **Fresh chat:** no
**Run after:** `72-handover-docs.md`
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/HANDOVER.md`, `docs/handover/AS_BUILT_HANDOVER.md`, `docs/operations/RUNBOOK_AS_BUILT.md`, `internal-files/delivery.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/SECURITY-REVIEW.md`, `ai-prompts/_state/INDEPENDENT-REVIEW.md`, `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S8`, `§S9`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Entire built repo & state ledgers
**Gate:** `CD-07` (named acceptance signatory), `CD-08` (commercial/IP close)
**Human inputs needed:** Named client signatory (`CD-07`) review & signature for M3 and SemVer `1.0.0` release tag
**Produces:** `ai-prompts/_state/RELEASE-GATE-AUDIT.md` (including proposed diff patches for `docs/handover/HANDOVER.md` & `internal-files/delivery.md`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff release auditor performing the final go/no-go check for CallbackDesk without modifying planning/commercial files or fabricating sign-off.

## Context
- `docs/product/SCOPE.md` & `internal-files/delivery.md` define M1 (scope feasibility), M2 (reviewable staging pilot), M3 (handover), and 4 Go/No-Go conditions:
  1. One slot cannot be booked twice; duplicate provider events cannot create duplicate leads/messages.
  2. No message marked sent without provider acceptance; operator approval required before every send.
  3. Provider-denied fallback requires a written decision; simulated success is never acceptance evidence.
  4. No diagnosis, emergency triage, or clinical-record claims.
- `docs/engineering/TESTING_STRATEGY.md` Release Gate: zero unresolved critical/high security, double-booking, or data-loss defects; owner approves F1–F5, provider mode, template, slot/cancellation rules, and exclusions.
- `02-STANDARDS.md §S9`: every DoD item verified with recorded evidence.

## Task
1. Audit every gate (`M1`, `M2`, `M3`), all 4 Go/No-Go rules, every `CD-F1`–`CD-F5` case, every `02-STANDARDS.md §S9` item, and all open `CD-01`–`CD-08` decisions against recorded evidence in `TEST_EVIDENCE.md`, `SECURITY-REVIEW.md`, `INDEPENDENT-REVIEW.md`, `SUPPLY-CHAIN-AUDIT.md`, `RUNBOOK_AS_BUILT.md`, and `AS_BUILT_HANDOVER.md`.
2. Mark each item strictly `PASS (with exact evidence citation)` or `FAIL / PENDING (exact missing proof or human sign-off)`. **Never mark a gate PASS without recorded evidence; never mark anything client-accepted or paid.**
3. Write `ai-prompts/_state/RELEASE-GATE-AUDIT.md` containing:
   - Full M1–M3, Go/No-Go, `CD-01`–`CD-08`, and `§S9` pass/fail ledger.
   - **Proposed (NOT applied)** factual update diffs/snippets for `docs/handover/HANDOVER.md` and `internal-files/delivery.md` that a human may apply only after reviewing evidence and recording signatory acceptance.
   - Exact post-acceptance human steps (tag `1.0.0`, final `CHANGELOG.md` release date, payment/seed handling outside code).

## Process
1. **Explore (read-only):** read `TEST_EVIDENCE.md`, `SECURITY-REVIEW.md`, `INDEPENDENT-REVIEW.md`, `SUPPLY-CHAIN-AUDIT.md`, `SPEC-LOCK.md`, `HANDOVER.md`, and `internal-files/delivery.md`.
2. **Verify live checks:** confirm `PROGRESS.md` status, `git status` cleanliness, and zero unaddressed `CRITICAL`/`HIGH` defects.
3. **Write `RELEASE-GATE-AUDIT.md`:** produce strictly factual pass/fail tables and proposed doc diffs without editing `HANDOVER.md` or `internal-files/delivery.md`.
4. **Update `PROGRESS.md`:** mark `73` complete.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S8/S9`.
- **NEVER edit `docs/handover/HANDOVER.md` or `internal-files/*` directly.**
- **NEVER claim payment received, client acceptance recorded, or legal compliance achieved.** `1.0.0` SemVer tag waits exclusively for named signatory (`CD-07`) M3 acceptance.

## Acceptance (done means)
- [ ] Every M1–M3 gate, Go/No-Go check, `CD-01`–`CD-08` item, and `§S9` item marked `PASS` or `FAIL/PENDING` backed by exact file/run evidence
- [ ] Zero gates marked passed without evidence; zero payment/acceptance claims invented
- [ ] Proposed update diffs for `HANDOVER.md` & `internal-files/delivery.md` written inside `RELEASE-GATE-AUDIT.md` only
- [ ] `docs/handover/HANDOVER.md` & `internal-files/delivery.md` remain untouched; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If required evidence files (`TEST_EVIDENCE.md`, review reports, restore drill) are missing or contain `FAIL`/`NOT RUN` blockers, immediately mark the dependent gate `FAIL / PENDING` and list the exact prior prompt to run.

## Output contract
Finish with a **verification report**: (1) audit file created (`RELEASE-GATE-AUDIT.md`), (2) gate summary (`M1`, `M2`, `M3`, `§S9`), (3) blocking gaps/open `CD-*` items, (4) new dependencies (`none`), (5) human sign-off checklist (`CD-07` signatory, `CD-08`, `1.0.0` tag, secret rotation check), (6) open questions, (7) **human review focus**: proposed `HANDOVER.md` / `delivery.md` diffs and truthful go/no-go status. Propose Conventional Commit (`docs(release): record M1-M3 release gate audit`) and PR summary.

## Stop and ask if
- Any `CRITICAL`/`HIGH` finding in `61`–`63` remains unresolved.
- Anyone asks to mark M3 accepted or paid without written signatory evidence (`CD-07`).
