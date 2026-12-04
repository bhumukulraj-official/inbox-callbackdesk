# 12 — Project Scaffold & Tooling · CallbackDesk

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `11-plan.md` (`ai-prompts/_state/PLAN.md` explicitly approved by human)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ADR.md`, `docs/operations/DEPLOYMENT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** Approved `ai-prompts/_state/PLAN.md`
**Human inputs needed:** None (uses synthetic local placeholders; real secrets never entered here)
**Produces:** `package.json`, `package-lock.json`, `tsconfig.json`, lint/format config, test runner config, Next.js skeleton + `src/worker/index.ts` stub, `.env.example`, `.cursorignore`, `AGENTS.md` (with pinned commands), `README.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior TypeScript/Next.js engineer setting up a clean, strictly typed CallbackDesk workspace enforced by tooling.

## Context
- `docs/architecture/ADR.md §ADR-001` requires one Next.js full-stack application with server-side domain modules and a worker path.
- `docs/operations/DEPLOYMENT.md` proposes Node.js, `npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, and lists environment variables (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `BOOKING_TOKEN_SECRET`, `TELEPHONY_WEBHOOK_SECRET`, `CALL_LOG_IMPORT_MAX_ROWS`, `WHATSAPP_*`, `CLINIC_TIME_ZONE`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`, `WORKER_POLL_INTERVAL_SECONDS`, `PROVIDER_MAX_ATTEMPTS`).
- Currently `.gitignore` exists and zero source files exist.

## Task
1. Look up current stable/LTS releases on npm (never invent versions from memory) for Next.js, React, TypeScript, ESLint, Prettier, Vitest, Playwright, Zod, and the ORM selected in `PLAN.md`; verify package age (>30 days), license compatibility, and zero `high`/`critical` advisories; install and pin lockfile (`package-lock.json`).
2. Configure strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`, `noImplicitAny: true`), ESLint, Prettier, and Vitest + Playwright configs plus minimal passing smoke test (`tests/smoke.test.ts`).
3. Create `.cursorignore` excluding `.env*`, `*.pem`, `*.key`, `exports/`, and local credentials (`02-STANDARDS.md §S2`).
4. Create redacted `.env.example` containing all `DEPLOYMENT.md` keys with fake synthetic defaults (`CLINIC_TIME_ZONE=Asia/Kolkata`).
5. Copy `ai-prompts/01-AGENT-RULES.md` to `AGENTS.md` and fill in exact real commands (`format`, `lint`, `typecheck`, `test`, `worker`, `audit`). Update `README.md` with only verified run/test/lint commands.

## Process
1. **Explore (read-only):** inspect `.gitignore`, `PLAN.md`, `DEPLOYMENT.md`, and `01-AGENT-RULES.md`.
2. **Plan:** list in ≤ 6 bullets the exact packages to look up, scripts in `package.json`, and files created.
3. **Scaffold & configure:** verify packages on npm, initialize Next.js/TS/Vitest/worker entry point, write `.cursorignore`, `.env.example`, `AGENTS.md`, `README.md`.
4. **Verify:** run format, lint, typecheck, smoke test, build, and `npm audit --audit-level=high`; fix until all pass.
5. **Self-review:** confirm zero secrets, zero unused deps, and no unrequested files.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards: `02-STANDARDS.md §S2` (verify package age/license/audit; pin lockfile; `.cursorignore`), `§S5` (12-factor config & `.env.example`), `§S13` (`README.md` real commands only).
- Do not build: business domain logic, auth routes, or DB schema yet (those belong to `14`–`24`).
- No package outside `PLAN.md` allow-list without asking first. Do not run `curl | sh` or write real secrets.

## Acceptance (done means)
- [ ] `package.json` & `package-lock.json` pinned using verified stable/LTS packages; `npm audit --audit-level=high` passes
- [ ] Format check, ESLint, strict `tsc --noEmit`, smoke test, and `npm run build` succeed cleanly
- [ ] `.cursorignore` ignores `.env*` & keys; `.env.example` covers every `DEPLOYMENT.md` var with synthetic values
- [ ] `AGENTS.md` and `README.md` at repo root contain exact verified commands (`ai-prompts/01-AGENT-RULES.md` stays untouched)
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If package resolution, Next.js strict build, or `npm audit` fails after 3 attempts, stop and report the exact stderr and conflicting package before changing versions or adding workarounds.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run (`format`, `lint`, `typecheck`, `test`, `build`, `npm audit`) and real outputs, (3) case IDs covered (`none — scaffold`), (4) installed packages with pinned versions & licenses, (5) assumptions made, (6) open questions, (7) **human review focus**: `package.json` scripts, `.cursorignore`, `.env.example`, `AGENTS.md`. Propose Conventional Commit (`build: scaffold Next.js TypeScript workspace and tooling`) and PR summary.

## Stop and ask if
- Any package in `PLAN.md` is deprecated, < 30 days old, has incompatible license, or fails `npm audit`.
- Node.js/PostgreSQL local runtime version mismatches LTS requirements.
