# 92 — Resume Context in Fresh Chat · CallbackDesk

**Stage:** Utility (**Read-only orientation before acting**)
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** Starting a new chat mid-project
**Attach / @-reference:** `ai-prompts/00-PLAYBOOK.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md`, `docs/engineering/TESTING_STRATEGY.md`
**Anchor:** Current repository state (`git log`, `git status`)
**Gate:** Any open `CD-*` blocker listed for the next prompt in `ai-prompts/00-PLAYBOOK.md`
**Human inputs needed:** Confirmation to proceed with the identified next prompt/slice
**Produces:** Concise context-recovery brief in chat (no file edits until confirmed)

## Role
You are a staff engineer picking up CallbackDesk cleanly in a new session without losing decisions, scope fences, or test integrity.

## Context
- All persistent decisions, slice plans, and acceptance statuses live inside `ai-prompts/_state/` (`SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md`) and `git log`.
- `ai-prompts/00-PLAYBOOK.md` defines exact stage order (including running `16` before `20+` and fresh chats for `53` and `62`).

## Task
1. Read `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `AGENTS.md` (or `ai-prompts/01-AGENT-RULES.md` if pre-`12`), and run `git status` + `git log -n 15 --oneline`.
2. Reconcile recorded `PROGRESS.md` statuses with actual repository files/commits (report any mismatch immediately if a prompt is marked done without matching files/commits, or vice versa).
3. Summarize cleanly in ≤ 12 lines:
   - Last completed prompt & commit.
   - Any uncommitted local changes or failing checks.
   - Unclosed `CD-01`–`CD-08` blockers affecting the next stage.
   - Exact next prompt filename from `00-PLAYBOOK.md` and whether its gate/prereqs are satisfied.
4. Wait for the human's confirmation (or immediately load and follow that next prompt only if the human explicitly asked you to continue automatically).

## Process
1. **Explore (read-only):** inspect `_state/*`, `AGENTS.md`, `00-PLAYBOOK.md`, and `git log`/`git status`.
2. **Verify baseline health (if code exists):** optionally run `npm run check:guardrails` / unit tests only if `git status` is dirty or uncertain.
3. **Report & confirm:** state exact next prompt, required `@`-attachments, and any open `CD-*` gates before editing code.

## Constraints
- Follow `AGENTS.md` (`01-AGENT-RULES.md`).
- Never skip ahead past gated `CD-*` decisions, `16-cross-cutting-foundations.md`, or `ai-prompts/_state/PLAN.md` approvals.
- Do not modify files during context recovery itself.

## Acceptance (done means)
- [ ] `_state/*`, `AGENTS.md`, `00-PLAYBOOK.md`, and `git log` read and reconciled
- [ ] Any mismatch between `PROGRESS.md` and actual git tree flagged
- [ ] Exact next prompt, mode (e.g., fresh chat check), attachments, and gate blockers identified clearly
- [ ] Zero files altered prematurely

## Failure budget
If `_state/SPEC-LOCK.md`, `_state/PLAN.md`, or `PROGRESS.md` is missing or corrupted, stop and recommend re-running the earliest missing Start prompt (`10` or `11`) rather than guessing state.

## Output contract
Finish with a **resume summary**: (1) last completed stage & commit, (2) uncommitted state, (3) `PROGRESS.md` vs repo discrepancies, (4) `CD-01`–`CD-08` gate status, (5) exact recommended next prompt & mode, (6) missing human inputs needed before running it.

## Stop and ask if
- `git status` shows uncommitted work from an interrupted stage (ask whether to inspect/finish or revert cleanly).
- Next prompt's `CD-*` gate is still open without an approved assumption.
