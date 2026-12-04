# 13 — CI Pipeline & Repo Guardrails · CallbackDesk

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md` (`package.json`, `package-lock.json`, `AGENTS.md`, working lint/typecheck/test scripts)
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S9`), `package.json`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `package.json`, `.github/` (none yet)
**Gate:** none
**Human inputs needed:** Git hosting repository admin access later to enable branch protection and required reviewers
**Produces:** `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/pull_request_template.md`, guardrail check script(s) (e.g., `scripts/check-guardrails.mjs`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer automating CallbackDesk's quality, security, and AI-safety checks in CI.

## Context
- `02-STANDARDS.md §S2` requires installing strictly from `package-lock.json` (`npm ci`), running `npm audit --audit-level=high`, SHA-pinning every third-party GitHub Action, setting minimal workflow `permissions`, scanning diffs for bidi/zero-width characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`, `U+200B`–`U+200D`, `U+FEFF`), flagging deleted tests or lowered assertion counts, and checking protected files.
- `02-STANDARDS.md §S8` requires Conventional Commits 1.0.0 and PR template fields for case IDs (`CD-F*`), security/privacy impact, AI tool/model record, and protected-file disclosure.

## Task
1. Create `.github/workflows/ci.yml` with `permissions: { contents: read }` (least privilege), caching via pinned actions (verify full 40-char commit SHAs for `actions/checkout`, `actions/setup-node`, etc. — never use mutable tags alone or invent SHAs).
2. Wire CI jobs for: `npm ci`, format check, ESLint, `tsc --noEmit`, unit/integration tests, Next.js build, `npm audit --audit-level=high`, secret pattern check (blocking `.env` values/private keys), invisible-character scan, test-deletion/skip check (`skip`/`only` or removed test files without approval label), protected-files diff warning/check, and PR title Conventional Commit validation.
3. Add `.github/CODEOWNERS` and `.github/pull_request_template.md` matching `02-STANDARDS.md §S8` (`CD-F*` case IDs, test plan, security/privacy impact, AI tool/model, protected files touched `yes/no`).
4. Add a local verification command (`npm run check:guardrails`) and document in output which controls require human repo-admin action (branch protection, force-push block, CODEOWNERS enforcement).

## Process
1. **Explore (read-only):** inspect `package.json`, `.gitignore`, and `02-STANDARDS.md §S2`, `§S8`.
2. **Plan:** state in ≤ 6 bullets the exact workflow jobs, pinned action SHAs (lookup/verify real SHAs), and local guardrail script.
3. **Tests first:** write unit tests for the guardrail script covering bidi characters, `it.skip`/`describe.only`, and test-file deletion detection. Run and verify fail first.
4. **Implement:** write `scripts/check-guardrails.mjs`, `.github/workflows/ci.yml`, `.github/CODEOWNERS`, and `.github/pull_request_template.md`.
5. **Verify:** run `npm run check:guardrails`, format, lint, typecheck, and guardrail tests; confirm workflow YAML syntax is valid.
6. **Self-review:** confirm zero remote script downloads (`curl | sh`) and zero unpinned action tags.

## Constraints
- Follow `AGENTS.md`.
- Standards: `02-STANDARDS.md §S2` (SHA-pinned actions, least-privilege permissions, bidi/test-integrity/protected-file checks), `§S8` (Conventional Commits & PR template).
- Protected files created/updated here: `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/pull_request_template.md`. Do not modify `AGENTS.md` or app code unless adding the `check:guardrails` script entry.
- Never hard-code fake commit SHAs for GitHub Actions; verify real SHAs or stop and ask if offline.

## Acceptance (done means)
- [ ] `.github/workflows/ci.yml` uses least-privilege `permissions` and 40-char SHA-pinned actions
- [ ] Guardrail script & tests catch bidi/zero-width chars, `.only`/`.skip`, removed test files, and protected-file edits
- [ ] `CODEOWNERS` and `pull_request_template.md` match `02-STANDARDS.md §S8`
- [ ] Local format, lint, typecheck, guardrail script, and tests pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If GitHub Action commit SHAs cannot be verified reliably from an authoritative source, stop after 1 check and ask the human for exact SHA pins instead of guessing.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs addressed (`none — CI guardrails`), (4) new dependencies (`none` preferred), (5) assumptions made, (6) human admin steps required (branch protection, required reviewers), (7) **human review focus**: CI permissions, SHA pins, protected-file paths, CODEOWNERS. Propose Conventional Commit (`ci: add quality, security and AI-safety CI guardrails`) and PR summary.

## Stop and ask if
- Offline environment prevents verifying real GitHub Action commit SHAs.
- A guardrail requires modifying `AGENTS.md` or loosening any rule in `02-STANDARDS.md §S2`.
