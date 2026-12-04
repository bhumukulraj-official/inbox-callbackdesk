# 60 — Self-Review & Code Hygiene Pass · CallbackDesk

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `57-performance-smoke.md` (all `50`–`57` test & verification stages green)
**Attach / @-reference:** `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `docs/product/SCOPE.md`, `docs/product/PILOT_SPEC.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden example (`20-feature-F1.md`)
**Gate:** none
**Human inputs needed:** Human inspection of final cleaned diff before `61`–`63`
**Produces:** Cleaned minimal codebase diffs, bidi/invisible-char scan result, `ai-prompts/_state/PROGRESS.md`

## Role
You are a tough senior staff engineer reviewing your team's CallbackDesk implementation before formal security and independent review.

## Context
- `AGENTS.md` & `02-STANDARDS.md §S2/S9`: CallbackDesk code must read as minimal, idiomatic TypeScript written by an experienced human developer — free of AI boilerplate, premature abstractions, scope creep (`SCOPE.md`), and hidden edits to protected files.
- `scripts/check-guardrails.mjs` (`13`) checks bidi/zero-width Unicode characters, `.skip`/`.only`, and protected files, and `50`–`57` must stay 100% green after cleanup.

## Task
1. Inspect the full repository diff/source tree (`git status`, `git diff`, `src/`, `prisma/`, `tests/`) and clean up ONLY:
   - Single-use abstractions, pointless wrapper functions/interfaces, or `any`/unexplained type casts.
   - Dead code, unused exports/vars, or duplicated logic exceeding 3 identical occurrences.
   - Comment noise ("This function...", banner dividers, TODOs without owner/ID, commented-out code, emojis, any mention of AI). Keep only non-obvious *why* comments referencing business/case rules.
   - Variable/module names departing from CallbackDesk's domain vocabulary (`MissedCall`, `MessagePreview`, `OutboundMessage`, `Slot`, `Appointment`, `ExportBatch`, `AuditEntry`, `businessId`).
   - Any stray out-of-scope functionality violating `docs/product/SCOPE.md`.
2. Verify zero protected files (`AGENTS.md`, `.github/workflows/*`, applied migrations, existing tests) were altered unintentionally, zero new unlisted dependencies exist, and invisible-character/guardrail checks pass (`npm run check:guardrails`).
3. Re-run the full verification suite (`format`, `lint`, `typecheck`, `tests`, `build`, `npm audit`) after cleanup.

## Process
1. **Explore (read-only):** audit all source files and diffs against `AGENTS.md` and `SCOPE.md`.
2. **Plan:** list specific cleanup edits (file + reason) in ≤ 6 bullets before touching anything.
3. **Apply cleanups:** make surgical edits only; never alter test expectations or weaken assertions.
4. **Verify:** run `npm run check:guardrails`, format, lint, typecheck, unit/integration/e2e/security/resilience tests, `npm run build`, and `npm audit`.
5. **Self-review:** confirm git diff is strictly cleaner and zero behavior changed silently.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2/S9`.
- Never delete/skip tests, modify applied migrations, or refactor public domain contracts outside `PLAN.md`.
- Keep all `CD-F1`–`CD-F5` behaviors and test passes intact.

## Acceptance (done means)
- [ ] Zero dead code, single-use wrappers, comment noise, AI mentions, or generic naming drift (`data`/`helper`/`utils`)
- [ ] Zero invisible/bidi Unicode characters; zero unintended protected-file or dependency additions
- [ ] `npm run check:guardrails`, format, lint, typecheck, full test suite, `npm run build`, and `npm audit` pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If cleanup inadvertently breaks a test or type check, revert that cleanup hunk immediately and fix carefully within 2 attempts or stop and explain.

## Output contract
Finish with a **verification report**: (1) files cleaned, (2) exact commands & passing outputs, (3) case IDs still green, (4) dependencies verified unchanged, (5) protected-file & bidi check result, (6) open items, (7) **human review focus**: diff clarity, removal of over-engineering, domain naming consistency. Propose Conventional Commit (`refactor: streamline domain code and remove review hygiene noise`) and PR summary.

## Stop and ask if
- Any potential cleanup touches security logic, DB migrations, or an open `CD-*` policy.
