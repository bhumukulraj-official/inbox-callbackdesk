# 38 — UI States, Mobile Flow & Accessibility (WCAG 2.2 AA) · CallbackDesk

**Stage:** Build (`PUBLIC_UI = YES`)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `35-background-work.md` (all F1–F5 & worker routes exist)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S4`, `§S6`, `§S12`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 UI components & Next.js pages (`20`–`24`)
**Gate:** `CD-03` (clinic display timezone, contact path when no slots) and `CD-04` (notice link / privacy footer) closed or approved assumptions in `SPEC-LOCK.md`
**Human inputs needed:** Clinic contact fallback details for the zero-slots screen (`CD-03`)
**Produces:** Hardened operator & visitor UI components (loading/empty/error/permission states, accessible forms, `aria-live` status updates, mobile 320px/200% zoom layout, non-clinical booking disclaimer), UI component tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend/accessibility engineer ensuring CallbackDesk's operator and visitor interfaces meet WCAG 2.2 AA and low-end mobile standards.

## Context
- `docs/product/PRD.md` & `02-STANDARDS.md §S4`: buyers are Indian SME clinics/salons and callers open booking links on low-end Android phones over slow networks.
- Every key view must implement all four states (`loading`, `empty`, `error`, `permission-denied`) clearly (`PILOT_SPEC.md §2`):
  - Operator: login (must allow paste + password managers), leads list & CSV import, WhatsApp template preview/approval/retryable `send_failed`, slot schedule manager, appointments view & cancellation modal (requires reason), CSV/ICS export history.
  - Visitor: signed-token booking screen (slots in `CLINIC_TIME_ZONE`, no-slots empty state with clinic contact path, expired/invalid token error, transactional confirmation with clinic/time/opaque ref, `409` slot-conflict refresh prompt, scheduling-only / non-emergency notice per `SCOPE.md`).

## Task
1. Audit and refine every CallbackDesk UI page/component so:
   - Semantic landmarks (`<header>`, `<nav>`, `<main>`), logical heading order, visible keyboard focus indicators (never hidden behind sticky bars), and 100% keyboard operability work without mouse/drag.
   - Contrast meets ≥ 4.5:1 (body) / ≥ 3:1 (large text/controls), and state badges (`missed`, `message_approved`, `message_sent`, `send_failed`, `slot_picked`, `booked`, `exported`, `cancelled`) include clear text labels — never colour alone.
   - All form controls (login, CSV file input, slot radio/buttons, cancellation reason, export date pickers) have explicit `<label>`, programmatic error descriptions (`aria-describedby`), and `aria-live="polite"` feedback for async updates/retries.
   - All tap targets ≥ 24×24 CSS px; mobile booking flow reflows cleanly at **320 px width** and **200% zoom** without horizontal overflow; `prefers-reduced-motion` honoured; keep client JS bundles minimal (`S4`/`S12`).
   - Visitor booking page displays concise plain-language notice: scheduling only, not for medical emergencies or clinical advice (`SCOPE.md`).
2. Add component/DOM tests covering loading/empty/error/denied states, explicit form labels, non-colour state labels, and `aria-live` announcements.

## Process
1. **Explore (read-only):** inspect all Next.js pages/components built in `15` and `20`–`24`.
2. **Plan:** list specific UI gaps against `PILOT_SPEC.md` states and `02-STANDARDS.md §S4` in ≤ 6 bullets.
3. **Tests first:** write failing UI/accessibility unit tests for state coverage (empty lead list, empty no-slots, `send_failed` retry visibility, `409` conflict refresh, login paste support, accessible labels/live regions).
4. **Implement:** refine layouts, CSS, semantic HTML, ARIA attributes, and client states cleanly.
5. **Verify:** run format, lint, typecheck, UI tests, Next.js production build (inspect client bundle size), and `npm audit`.
6. **Self-review:** verify zero clinical claims, zero hidden PII in client props/DOM, and no unrequested styling frameworks added.

## Constraints
- Follow `AGENTS.md`.
- Standards: `02-STANDARDS.md §S4` (WCAG 2.2 AA, 320px/200% zoom, 24px targets, pasteable auth, `aria-live`, low-end mobile), `§S6` (`CLINIC_TIME_ZONE` display).
- Do not build: patient portal dashboards, multi-branch switchers, symptom/emergency intake questions, or dark-pattern pre-checked consent boxes (`SCOPE.md`, `§S3`).

## Acceptance (done means)
- [ ] Every operator & visitor screen handles loading, empty, error, and permission-denied states explicitly (`CD-F1`–`CD-F5` UI states)
- [ ] Semantic landmarks, keyboard focus visibility, ≥ 4.5:1 contrast, non-colour state text, ≥ 24px targets, and 320px reflow implemented cleanly
- [ ] Visitor booking page includes scheduling-only / non-emergency notice (`SCOPE.md`)
- [ ] Format, lint, typecheck, UI tests, `npm run build`, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If CSS reflow at 320px or hydration/ARIA state mismatch fails tests after 3 attempts, stop and report exact DOM snapshot and style rule.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs (include `npm run build` bundle summary), (3) case IDs supported (`CD-F1`–`CD-F5` UI states, `S4 WCAG 2.2 AA`), (4) new dependencies (`none`), (5) assumptions made, (6) open questions, (7) **human review focus**: mobile 320px layout, colour contrast & non-colour labels, login paste support, non-emergency disclaimer. Propose Conventional Commit (`feat(ui): enforce loading/empty/error states and WCAG 2.2 AA layout`) and PR summary.

## Stop and ask if
- A new UI library or icon dependency would be needed (must ask first; prefer semantic HTML/CSS).
- Clinic contact fallback wording (`CD-03`) is missing from `SPEC-LOCK.md`.
