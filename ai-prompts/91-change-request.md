# 91 — Scope & Change Request Gate · CallbackDesk

**Stage:** Utility (**Read-only gate first — stops with a change-control note if out of scope**)
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** Any stage when a new requirement or feature change is proposed
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PILOT_SPEC.md`, `internal-files/quote-and-cost.md`, `docs/architecture/ADR.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S8`, `§S9`), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `docs/product/SCOPE.md`
**Gate:** `SCOPE.md` commercial boundary (`₹35,000` fixed bounded pilot)
**Human inputs needed:** Written description of the requested change; studio lead + client owner written sign-off if out of scope
**Produces:** Either (a) Change-Control Note in `ai-prompts/_state/CHANGE-REQUESTS.md` with **zero code written** (if out of scope), OR (b) approved in-scope plan / ADR update + implementation if strictly within `SCOPE.md`

## Role
You are a staff engineer and technical delivery lead guarding CallbackDesk's ₹35,000 pilot scope fence.

## Context
- `docs/product/SCOPE.md` & `internal-files/quote-and-cost.md`:
  - **Included pilot (₹35,000):** F1–F5 for **one clinic, one operator, one missed-call number/source, one booking page, one WhatsApp template/language, one production environment**.
  - **Explicitly excluded / requires written change request with revised price/date:** voice agent, call recording, live call answering, emergency handling, diagnosis/triage, clinical records, multiple branches, native mobile apps, enterprise multi-tenancy, data migration, extra templates/campaigns, simulated provider acceptance, 24/7 support, penetration-test certification, legal/tax compliance certification.
  - *"Scope changes need a written change request... Voice/call recording, extra branches/templates, larger volumes, marketing campaigns or previously excluded promises require a written change request with revised price/date."*

## Task
1. Quote the relevant lines from `docs/product/SCOPE.md` & `docs/product/PILOT_SPEC.md` that govern the requested change.
2. Classify the request strictly as:
   - **OUT OF SCOPE:** touches any excluded item, adds branches/templates/bots/clinical data/payment/SLA, or alters ₹35,000 scope.
   - **IN SCOPE:** clarifies or refines an already-included `F1`–`F5` rule within single-clinic pilot boundaries without altering fixed scope.
3. **If OUT OF SCOPE:** STOP immediately after appending a concise Change-Control Note (`ai-prompts/_state/CHANGE-REQUESTS.md`) listing impacted docs (`SCOPE.md`, `ADR.md`, `quote-and-cost.md`), effort/risk impact, and why a revised quote/date is required. Write **zero product code**.
4. **If IN SCOPE:** record the clarification in `ai-prompts/_state/SPEC-LOCK.md` & `PROGRESS.md`, draft a vertical slice plan (`≤ 6` bullets) for human approval, and implement only after explicit approval (preserving `AGENTS.md` & TDD).

## Process
1. **Explore (read-only):** compare the request against `SCOPE.md`, `PILOT_SPEC.md`, `ADR.md`, and `quote-and-cost.md`.
2. **Classify & quote:** present exact `SCOPE.md` quotes and classification clearly.
3. **Gate:** if out of scope, write `ai-prompts/_state/CHANGE-REQUESTS.md` only and stop. If in scope, obtain human approval of the plan before any code edit.
4. **Verify (only if approved in-scope):** run tests, `check:guardrails`, format, lint, typecheck, and update `PROGRESS.md`.

## Constraints
- Follow `AGENTS.md`. Never silently absorb extra branches, templates, AI features, or clinical workflows into the ₹35,000 pilot.
- Never edit `docs/product/SCOPE.md` or `internal-files/quote-and-cost.md` directly — flag updates for studio lead + client owner.

## Acceptance (done means)
- [ ] Exact `SCOPE.md` clauses quoted and request truthfully classified (`IN SCOPE` vs `OUT OF SCOPE`)
- [ ] Out-of-scope requests produce a Change-Control Note in `ai-prompts/_state/CHANGE-REQUESTS.md` with zero code edits
- [ ] In-scope requests receive explicit plan approval + TDD tests + green verification before completion
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If scope classification is borderline after checking `SCOPE.md` and `PILOT_SPEC.md`, default to `OUT OF SCOPE — needs studio lead confirmation` and stop.

## Output contract
Finish with a **verification report**: (1) classification & quoted `SCOPE.md` lines, (2) files changed (`CHANGE-REQUESTS.md` only if out of scope), (3) commands run (if implemented), (4) impact on `CD-01`–`CD-08` or `ADR.md`, (5) new dependencies (`none`), (6) commercial/sign-off action needed, (7) **human review focus**: scope fence protection. Propose commit only if files changed.

## Stop and ask if
- Any request touches excluded capabilities or shifts delivery timeline/cost (`SCOPE.md`).
