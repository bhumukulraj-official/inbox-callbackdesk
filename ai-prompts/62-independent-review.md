# 62 — Independent Read-Only Review · CallbackDesk

**Stage:** Review (**RUN IN A FRESH CHAT · STRICTLY READ-ONLY ON PRODUCT CODE**)
**Mode:** Read-only review (writes `ai-prompts/_state/INDEPENDENT-REVIEW.md` & updates `PROGRESS.md` only)  ·  **Fresh chat:** **YES**
**Run after:** `61-security-review.md` (after any critical/high fixes via `90-bugfix.md` if applicable)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Entire repository (`src/`, `prisma/`, `tests/`, `.github/`)
**Gate:** none
**Human inputs needed:** Human triage of findings into `90-bugfix.md` or accepted known limitations
**Produces:** `ai-prompts/_state/INDEPENDENT-REVIEW.md`, `ai-prompts/_state/PROGRESS.md` (status update only)

## Role
You are an independent principal engineer who did not write CallbackDesk, performing a cold, sceptical code and spec-conformance review.

## Context
- Fresh context: treat every claim in `TEST_EVIDENCE.md` and `SPEC-LOCK.md` sceptically until verified directly in source code and test assertions.
- Scope & invariants to challenge (`PILOT_SPEC.md`, `SCOPE.md`, `ADR.md`):
  - Does every `F1`–`F5` invariant hold server-side (`businessId` isolation, no worker self-approval, no simulated send success, single active appointment, transactional slot capacity lock, single-release cancellation, masked export phone default)?
  - Are there subtle race conditions, silent catch blocks, over-engineered abstractions, hidden scope creep, or tests mocking what they claim to verify?

## Task
1. Read `docs/**/*`, `AGENTS.md`, `02-STANDARDS.md`, and `SPEC-LOCK.md`, then inspect all product code, migrations, tests, and CI workflows.
2. Produce `ai-prompts/_state/INDEPENDENT-REVIEW.md` containing **findings only** ranked `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, each with:
   - Exact `file:line` citation and violated doc/standard reference.
   - Concrete failure mode or spec mismatch.
   - Minimal recommended fix (do NOT implement code edits here!).
3. Explicitly list any `SCOPE.md` violations, test integrity issues (`S2`/`S7`), or unclosed `CD-*` gates.

## Process
1. **Explore (read-only):** inspect docs first, then code, then tests and CI files.
2. **Cross-check:** verify state machine, role guards, transaction boundaries, error handling, PII redaction, and tests independently.
3. **Write `INDEPENDENT-REVIEW.md`:** rank findings clearly; state "Zero Critical/High findings observed" only if genuinely verified across all inspected files.
4. **Update `PROGRESS.md`:** mark `62` done without modifying any code/tests.

## Constraints
- Follow `AGENTS.md`. **DO NOT edit any source file, test file, migration, config, or `docs/` file.**
- Do not repeat generic checklist boilerplate — every finding or verified check must cite concrete `file:line` paths.

## Acceptance (done means)
- [ ] Fresh-chat read-only review covers `src/`, `prisma/`, `tests/`, `.github/`, and `docs/engineering/TEST_EVIDENCE.md`
- [ ] Findings ranked cleanly (`CRITICAL`–`LOW`) with `file:line` citations and doc references in `ai-prompts/_state/INDEPENDENT-REVIEW.md`
- [ ] Zero code or test modifications performed
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If source files are missing or inconsistent with `PLAN.md`, document the discrepancy as a finding instead of modifying files.

## Output contract
Finish with a **verification report**: (1) review file written (`INDEPENDENT-REVIEW.md`), (2) files/modules audited, (3) findings count by severity, (4) test-integrity assessment, (5) scope/ADR conformance notes, (6) open blockers before Ship, (7) **human review focus**: triage list for `90-bugfix.md`. Propose Conventional Commit (`docs(review): add independent cold code review findings`) and PR summary.

## Stop and ask if
- You are tempted to fix a bug directly — stop and hand off to `90-bugfix.md` so edits remain reviewed and scoped.
