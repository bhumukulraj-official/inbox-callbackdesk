# 56 — Accessibility & Responsive Verification · CallbackDesk

**Stage:** Test (`PUBLIC_UI = YES`)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `55-test-evidence-register.md`
**Attach / @-reference:** `docs/product/PRD.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Playwright E2E setup (`52`) & UI pages (`38`)
**Gate:** none
**Human inputs needed:** Human manual keyboard/screen-reader visual confirmation alongside automated `axe-core` output
**Produces:** Automated `axe-core` + 320px/200%-zoom Playwright checks (`tests/a11y/`), updated `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend accessibility engineer verifying CallbackDesk against WCAG 2.2 AA (`02-STANDARDS.md §S4`).

## Context
- `02-STANDARDS.md §S4` & `docs/product/PRD.md`:
  - Automated `axe-core` scan must pass with zero critical/serious WCAG 2.2 AA violations on every key screen: operator login, operator leads/CSV import, WhatsApp preview/approval (`send_failed` retry), slot setup, appointments/export, visitor booking slot picker (normal & empty no-slots), visitor confirmation, expired-token error, and `/privacy`.
  - Reflow at **320 px viewport width** and **200% browser zoom** with zero horizontal overflow (`scrollWidth <= clientWidth`).
  - Full keyboard-only navigation (Tab order, visible focus not obscured by sticky UI, Escape/Enter controls, `aria-live` updates, ≥ 24×24 CSS px tap targets, login paste support).

## Task
1. Verify `@axe-core/playwright` (check package age/license/audit and ask human before adding if not yet in `PLAN.md` devDependencies; otherwise use installed package).
2. Write automated Playwright accessibility & responsive suite (`tests/a11y/wcag.spec.ts`):
   - Run `axe-core` (`wcag2a`, `wcag2aa`, `wcag22aa`) across all operator, visitor, and `/privacy` screens including empty/error states.
   - Verify keyboard-only traversal through login → lead approval → booking slot pick → confirmation without mouse clicks.
   - Assert zero horizontal overflow at `320×568` mobile width and at 200% zoom, and verify interactive target bounding boxes ≥ 24×24 CSS px.
3. Fix only accessibility/responsive issues exposed (or route non-trivial logic changes to `90-bugfix.md`), re-run until green, and append exact commands, axe counts, and manual keyboard checklist items to `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `38` UI pages, `52` Playwright helpers, and `02-STANDARDS.md §S4`.
2. **Plan:** list every route/state scanned, viewport/zoom assertions, and dependency check (if `@axe-core/playwright` isn't installed) in ≤ 6 bullets.
3. **Write & run checks:** execute `axe-core`, keyboard walk, and 320px/200% reflow assertions.
4. **Verify:** run full check suite (`format`, `lint`, `typecheck`, `a11y`, `npm audit`) and record numeric output in `docs/engineering/TEST_EVIDENCE.md`.
5. **Self-review:** confirm zero rules disabled inside `axe-core` config to hide failures.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2/S4`.
- Never suppress `axe-core` rules (`disableRules`) to force a pass.
- Ask human approval before installing `@axe-core/playwright` if it is not already in `package.json`.

## Acceptance (done means)
- [ ] Zero critical/serious `axe-core` WCAG 2.2 AA violations across all operator, visitor, error, empty, and `/privacy` views
- [ ] 320 px width and 200% zoom pass with zero horizontal scrolling; interactive targets ≥ 24×24 CSS px
- [ ] Keyboard-only journey passes end-to-end; login accepts paste
- [ ] `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md` updated with commands and numbers; `format`, `lint`, `typecheck`, `npm audit` pass

## Failure budget
If `axe-core` reports structural contrast/landmark failures across >5 components after 3 fixes, stop and summarize violations cleanly for prioritized UI remediation.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & `axe` violation counts per screen, (3) case IDs/standards covered (`§S4 WCAG 2.2 AA`, UI states `CD-F1`–`CD-F5`), (4) dev dependencies added (if approved), (5) manual keyboard items requiring human visual confirmation, (6) open questions, (7) **human review focus**: contrast, focus visibility behind sticky elements, mobile 320px UX. Propose Conventional Commit (`test(a11y): verify WCAG 2.2 AA and 320px responsive checks`) and PR summary.

## Stop and ask if
- Adding `@axe-core/playwright` is required and not yet approved in `PLAN.md`.
- Any screen fails WCAG 2.2 AA due to an unresolved product requirement.
