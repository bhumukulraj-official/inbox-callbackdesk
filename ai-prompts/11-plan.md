# 11 — Architecture & Vertical Slice Plan · CallbackDesk

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `10-discovery-spec-lock.md` (`ai-prompts/_state/SPEC-LOCK.md` exists and owner reviewed Q1–Q7)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** `CD-01`, `CD-02`, `CD-03`, `CD-04`, `CD-06` (either closed or explicitly approved assumptions in `SPEC-LOCK.md`)
**Human inputs needed:** Approval of `SPEC-LOCK.md` assumptions and final approval of `ai-prompts/_state/PLAN.md` before `12-scaffold.md`
**Produces:** `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer breaking CallbackDesk's Next.js + PostgreSQL + worker architecture into small, independently shippable vertical slices.

## Context
- `docs/architecture/ADR.md` specifies one Next.js full-stack app, server-side domain modules, PostgreSQL, maintained operator auth, signed single-lead tokens, and a PostgreSQL-backed outbound job worker (`ADR-001`–`ADR-004`).
- `ai-prompts/00-PLAYBOOK.md` requires running `16-cross-cutting-foundations.md` before `20-feature-F1.md` (golden example) and subsequent feature/integration prompts.
- Every slice must stay thin (schema/domain → handler → UI/worker → tests) and strictly respect `docs/product/SCOPE.md` exclusions.

## Task
Produce `ai-prompts/_state/PLAN.md` detailing:
1. Confirmed tech choices from `SPEC-LOCK.md` (ORM e.g. Prisma per `DEPLOYMENT.md`, test tools, auth library, schema validation) and an explicit candidate dependency allow-list (to be version-verified on npm in `12-scaffold.md`).
2. Repository file layout (`src/domain/`, `src/server/`, `src/app/`, `src/worker/`, `prisma/`, `tests/`).
3. Ordered slice-by-slice build plan matching prompts `12`–`39`, naming exact files, boundaries, `CD-F*` case IDs, and done checks per slice.
4. Clear boundary interfaces for telephony intake (`30`), WhatsApp delivery (`31`), private file storage (`33`), and background worker (`35`) so `20`–`24` stay cleanly testable with boundary fakes.

## Process
1. **Explore (read-only):** review `SPEC-LOCK.md`, `ADR.md`, `ARCHITECTURE.md`, and `TESTING_STRATEGY.md`.
2. **Plan:** outline the module boundaries and slice order in ≤ 6 bullets; confirm all gated `CD-*` items are closed or approved as assumptions.
3. **Write `PLAN.md`:** specify slices, file maps, dependency allow-list, and done criteria without writing product code.
4. **Verify:** check every `F1`–`F5` rule, state transition, integration contract, and `CD-F1..F5` case ID appears in the plan; update `PROGRESS.md`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. No product code, migrations, or config files in this stage.
- Standards: `02-STANDARDS.md §S2` (dependency allow-list only), `§S6` (thin handlers + plain domain modules), `§S7` (lowest-level test assignment).
- Do not build / plan: voice agents, call recording, clinical records, multi-branch onboarding, payment checkout, or LLM features.
- Keep abstractions minimal: plain domain functions over class hierarchies (`01-AGENT-RULES.md`).

## Acceptance (done means)
- [ ] `ai-prompts/_state/PLAN.md` covers stages `12`–`39`, exact module tree, candidate dependency list, and slice done checks
- [ ] Every `CD-F1-P/F` through `CD-F5-P/F` case ID is mapped to concrete slices and tests
- [ ] `16` precedes `20+`; `20` (`F1`) establishes the golden example structure
- [ ] `ai-prompts/_state/PROGRESS.md` updated; zero product source files created

## Failure budget
If any `CD-01`–`CD-04` or `CD-06` gate lacks both closure and an approved assumption in `SPEC-LOCK.md`, stop and request human decision before finalizing the affected slice.

## Output contract
Finish with a **verification report**: (1) files changed, (2) plan coverage check, (3) case IDs mapped, (4) proposed npm packages (uninstalled; pending `12`), (5) assumptions carried from `SPEC-LOCK.md`, (6) open questions, (7) **human review focus**: module layout, ORM/auth choices, and slice approval before `12-scaffold.md`. Propose commit (`docs(state): define vertical slice plan`) and PR summary.

## Stop and ask if
- Any `CD-01`–`CD-04`/`CD-06` assumption is unapproved.
- The plan requires any library or service outside CallbackDesk's bounded pilot scope.
