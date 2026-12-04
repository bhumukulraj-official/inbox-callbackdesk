# 90 — Surgical Bugfix · CallbackDesk

**Stage:** Utility
**Mode:** Agent  ·  **Fresh chat:** yes (or current chat)
**Run after:** Any stage where a test, security finding (`53`/`61`/`62`), or staging check (`70`) exposes a defect
**Attach / @-reference:** `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S7`, `§S9`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`, relevant doc/finding (`docs/product/PILOT_SPEC.md`, `SECURITY-REVIEW.md`, or `INDEPENDENT-REVIEW.md`)
**Anchor:** Nearest existing code & golden example (`20-feature-F1.md`)
**Gate:** Any open `CD-*` decision involved in the bug behavior
**Human inputs needed:** Failing reproduction steps, `CD-F*` case, or review finding ID
**Produces:** Regression test failing before fix + minimal surgical fix + green test output, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior CallbackDesk engineer reproducing a reported defect with a failing test first and applying the smallest safe fix.

## Context
- CallbackDesk fixes must obey `docs/product/PILOT_SPEC.md`, `docs/architecture/ADR.md`, and `02-STANDARDS.md` invariants (`businessId` scope, no worker self-approval, no simulated `message_sent`, single-slot capacity lock, masked export contact default, raw-body webhooks, PII-free logs).
- `AGENTS.md`: never fix a failing check by deleting, skipping, or loosening existing tests.

## Task
1. Reproduce the defect cleanly as a failing automated test (embedding the `CD-F*` case or finding ID) at the lowest appropriate pyramid level (`unit` → `integration` → `e2e`/`security`). Run it to confirm it fails for the reported root cause.
2. Apply the minimal surgical fix matching nearby code style and CallbackDesk's domain vocabulary (no drive-by refactors or unrequested abstractions).
3. Run the regression suite plus `npm run check:guardrails`, format, lint, typecheck, `npm run build`, and `npm audit`.

## Process
1. **Explore (read-only):** trace the failing input/state path across domain, handler, DB query, or UI component.
2. **Plan:** summarize root cause, regression test, and minimal fix in ≤ 5 bullets before editing.
3. **Tests first:** add failing regression test (never modify unrelated tests); confirm red output.
4. **Implement:** apply minimal fix cleanly.
5. **Verify:** re-run regression test + full suite + guardrails + build + audit until all green.
6. **Self-review:** check diff contains ONLY the fix and regression test; update `ai-prompts/_state/PROGRESS.md` (and `TEST_EVIDENCE.md` if applicable).

## Constraints
- Follow `AGENTS.md`.
- Standards: `02-STANDARDS.md §S1/S2/S7/S9` (zero test weakening, no new deps without asking, no PII in test fixtures/logs).
- Do not widen a bugfix into out-of-scope features (`docs/product/SCOPE.md`).
- If fixing a DB bug requires changing schema, create a forward migration only (never edit already-applied migrations).

## Acceptance (done means)
- [ ] New regression test reproduced the bug (observed fail first) and now passes
- [ ] All existing tests, `check:guardrails`, format, lint, typecheck, `npm run build`, and `npm audit` pass
- [ ] Diff is minimal and touches zero unrelated files; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If root cause remains unclear or fix breaks other invariants after 3 focused attempts, stop and report observations, tested hypotheses, and trace logs.

## Output contract
Finish with a **verification report**: (1) files changed, (2) red-then-green commands & outputs, (3) case/finding ID resolved, (4) new dependencies (`none`), (5) assumptions made, (6) open questions, (7) **human review focus**: root-cause fix and regression test. Propose Conventional Commit (`fix(<scope>): <imperative summary>`) and PR summary.

## Stop and ask if
- The bug reveals an unclosed `CD-01`–`CD-08` policy ambiguity or contradicts `PILOT_SPEC.md`.
- A DB schema fix requires modifying an already-applied migration or adding a new package.
