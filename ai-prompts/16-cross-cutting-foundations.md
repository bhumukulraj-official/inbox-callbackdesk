# 16 — Cross-Cutting Foundations · CallbackDesk

**Stage:** Start (**MANDATORY: run BEFORE `20-feature-F1.md` or any `20+`/`30+` prompt**)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `15-auth-permissions.md` (`12`–`15` green)
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S6`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/` modules from `12`–`15`
**Gate:** none
**Human inputs needed:** None
**Produces:** Startup env schema (`web` & `worker`), structured JSON logger with PII/secret redaction, `requestId` helper, uniform error envelope, `/api/health` & `/api/ready`, Next.js security headers config, E.164 phone normalizer/masker, `CLINIC_TIME_ZONE` formatter, idempotency & version-guard (`409`) helpers, unit tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior platform engineer building CallbackDesk's shared operational, security, and validation foundations so no feature reimplements them inconsistently.

## Context
- `docs/operations/DEPLOYMENT.md` defines required env keys (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `BOOKING_TOKEN_SECRET`, `TELEPHONY_WEBHOOK_SECRET`, `CALL_LOG_IMPORT_MAX_ROWS`, `WHATSAPP_*`, `CLINIC_TIME_ZONE`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`, `WORKER_POLL_INTERVAL_SECONDS`, `PROVIDER_MAX_ATTEMPTS`).
- `02-STANDARDS.md §S1/S5/S6` require: fail-fast startup env validation, structured stdout JSON logs with `requestId` and automatic redaction of phones/tokens/secrets/payloads, uniform `{ code, message, details? }` error envelope, liveness (`/api/health`) and PostgreSQL readiness (`/api/ready`), security headers (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'`), E.164 normalization/masking, UTC-to-`Asia/Kolkata` formatting, and optimistic `version` `409` conflict helpers.

## Task
1. Build Zod env validation (`validateWebEnv`, `validateWorkerEnv`) failing fast with clear missing-key errors (never logging values).
2. Build structured stdout logger attaching `requestId` and redacting sensitive keys (`phone`, `callerPhone`, `patientContact`, `token`, `bookingToken`, `secret`, `authorization`, `body`, `payload`) plus regex masking E.164 phone patterns if accidentally passed.
3. Build uniform API error classes & response mapper (`400`, `401`, `403`, `404`, `409`, `422`, `429`, `500` generic safe message) and `requestId` context middleware/helper.
4. Add `/api/health` (200 JSON liveness) and `/api/ready` (checks `SELECT 1` on PostgreSQL; returns `503` without leaking DB URL/error details on failure).
5. Configure Next.js security headers (`next.config.*`) and explicit CORS policy (`APP_ORIGIN`).
6. Add shared pure utilities: `normalizeE164Phone()`, `maskPhoneForDisplay()` (e.g. `+91******1234`), `formatInClinicTimezone()`, `assertVersionMatch()` (throws `409 ConflictError`), and `appendAuditEntry()` helper (redacting payloads).

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `DEPLOYMENT.md`, `14` schema, and `15` auth errors.
2. **Plan:** state module names and tests in ≤ 6 bullets.
3. **Tests first:** write unit tests for env failure/defaults, logger redaction (verifying raw phone/token never appears in stdout JSON), error envelope status codes, E.164 normalization/masking, timezone formatting, and `409` version mismatch; write integration test for `/api/health` & `/api/ready`.
4. **Implement:** create shared foundation modules cleanly with zero business logic coupling.
5. **Verify:** run format, lint, typecheck, unit & foundation integration tests.
6. **Self-review:** check `next.config.*` CSP/headers don't block legitimate Next.js script nonces/styles and contain zero wildcards.

## Constraints
- Follow `AGENTS.md`. Keep utilities small, plain functions — no DI framework or over-abstracted base classes.
- Standards: `02-STANDARDS.md §S1` (headers, zero PII/secrets in logs/errors), `§S5` (12-factor env, health/readiness), `§S6` (error envelope, E.164, UTC/`CLINIC_TIME_ZONE`, `409` version guard).
- Do not build: feature routes (`F1`–`F5`), provider clients (`30`/`31`), or worker loops (`35`) yet.

## Acceptance (done means)
- [ ] Invalid env fails startup synchronously without printing secret values
- [ ] Logger redacts tokens, secrets, payloads, and E.164 numbers verified by unit test
- [ ] `/api/health` returns `200`; `/api/ready` checks PostgreSQL and fails closed (`503`) with safe message
- [ ] Security headers & CORS set on responses; E.164, masking, timezone, error envelope, and `409` helper tests pass
- [ ] Format, lint, typecheck, tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If Next.js CSP headers or readiness route setup conflicts with framework build after 3 attempts, stop and report exact header/build output.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run & results, (3) case IDs supported (`Security logging/redaction`, `S5/S6 foundations`), (4) new dependencies (`none`), (5) assumptions made, (6) open questions, (7) **human review focus**: logger redaction regex/keys, CSP headers, `/api/ready` error safety. Propose Conventional Commit (`feat(core): add env validation, redacted logger, error envelope and health endpoints`) and PR summary.

## Stop and ask if
- Any env variable in `DEPLOYMENT.md` conflicts with `SPEC-LOCK.md` provider choices.
- CSP/header rules break Next.js hydration without an approved nonce strategy.
