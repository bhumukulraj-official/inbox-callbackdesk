# 52 — End-to-End Acceptance Journeys · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S7`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Playwright configuration from `12` & UI pages from `38`
**Gate:** `CD-07` (representative synthetic/clinic call & slot fixtures confirmed or approved assumption in `SPEC-LOCK.md`)
**Human inputs needed:** Representative call/slot fixture confirmation (`CD-07`)
**Produces:** Minimal critical-journey Playwright E2E suite (`tests/e2e/`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior QA/full-stack engineer automating only CallbackDesk's critical end-to-end acceptance journeys in a real browser.

## Context
- `02-STANDARDS.md §S7`: E2E tests cover **critical journeys only**; cases already proven cleanly by unit/integration tests (`50`/`51`) must not be duplicated slowly in Playwright.
- `docs/product/PILOT_SPEC.md §1` client-showable outcome & `docs/engineering/TESTING_STRATEGY.md`:
  1. **Journey 1 (`CD-F1-P`, `CD-F2-P`, `CD-F3-P`, `CD-F4-P`, `CD-F5-P`):** Missed-call webhook (or CSV import) creates lead → operator signs in, previews & approves WhatsApp send → boundary fake WhatsApp accepts & triggers `message_sent` → visitor opens signed booking link on mobile viewport, picks available future slot, confirms appointment & sees confirmation reference → operator sees booked appointment and exports CSV/ICS (`exported`).
  2. **Journey 2 (Critical UI recovery — `CD-F2-F`, `CD-F3-F`, `CD-F5-F`):** Provider failure renders `send_failed` retryable UI (never "sent"); expired token / zero-slots renders truthful empty/error UI; empty export range shows true empty export notice.

## Task
1. Build a lean, deterministic Playwright suite (`tests/e2e/callbackdesk-journeys.spec.ts`) running against the built Next.js server, real test PostgreSQL, worker pass, and local HTTP boundary provider fake.
2. Embed exact case IDs (`CD-F1-P`..`CD-F5-P`, key UI `CD-F*-F`) in test titles; use Playwright web-first assertions (`expect(locator).toBeVisible()`) with zero `waitForTimeout`/`sleep`.
3. Capture zero screenshots containing real PII (synthetic fixtures only).

## Process
1. **Explore (read-only):** inspect Playwright config (`12`), seed fixtures (`14`), UI pages (`38`), and `TESTING_STRATEGY.md`.
2. **Plan:** list the exact 2–3 E2E specs, test setup/teardown, and case IDs mapped in ≤ 6 bullets (confirming lower-level cases aren't needlessly duplicated).
3. **Write & run E2E tests:** execute against production-mode Next.js build (`npm run build` + `npm run start` against test DB & fake providers).
4. **Verify:** run E2E suite twice consecutively to confirm zero flakiness, plus format, lint, typecheck, and `npm audit`.
5. **Self-review:** confirm zero `sleep`, zero `skip`/`only`, and zero real phone numbers/tokens in fixtures.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S7` anti-cheating rules (no sleeps, no skipped tests, no weakened assertions).
- Never hit external live WhatsApp/telephony APIs in automated Playwright runs.
- Keep suite small and fast (critical journeys only).

## Acceptance (done means)
- [ ] Critical journeys prove `CD-F1-P` through `CD-F5-P` plus UI `send_failed` / expired-token / empty-export feedback in real browser
- [ ] Two consecutive E2E runs pass with zero `sleep` waits and zero flaky retries
- [ ] Lower-level edge cases remain in unit (`50`) & integration (`51`) tests without slow E2E bloat
- [ ] Format, lint, typecheck, E2E suite, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If Playwright startup, test-DB seeding, or browser hydration fails after 3 attempts, stop and report trace logs without adding arbitrary timeouts.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & outputs (both consecutive runs), (3) case IDs covered (`CD-F1-P`..`CD-F5-P`, UI `CD-F*-F`), (4) new dependencies (`none`), (5) assumptions (`CD-07` fixtures), (6) open questions, (7) **human review focus**: journey faithfulness to `PILOT_SPEC.md`, synthetic fixtures, absence of `sleep` hacks. Propose Conventional Commit (`test(e2e): add critical CallbackDesk acceptance journeys`) and PR summary.

## Stop and ask if
- `CD-07` representative fixtures diverge from synthetic test assumptions.
- Any critical journey uncovers an implementation bug requiring `90-bugfix.md`.
