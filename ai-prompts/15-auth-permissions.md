# 15 — Authentication, Sessions & Role Guards · CallbackDesk

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `14-data-model.md` (schema, `Operator`, `Clinic`, `MissedCall` models exist)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 Roles and permissions`), `docs/architecture/ADR.md` (`§ADR-003`), `docs/architecture/ARCHITECTURE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/` database & config modules from `12`/`14`
**Gate:** Operator auth method assumption approved in `ai-prompts/_state/SPEC-LOCK.md`
**Human inputs needed:** None (uses `SESSION_SECRET` / `BOOKING_TOKEN_SECRET` test placeholders)
**Produces:** Operator auth & session service/routes, CSRF & rate-limit middleware/helpers, `requireOperator(businessId)` guard, `verifyWorkerBoundary()` guard, HMAC-signed single-lead booking token signer/verifier (`bookingTokenHash`), auth & role-denial tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior security/backend engineer implementing CallbackDesk's 4-role authorization boundary (`operator`, `visitor`, `worker`, `anonymous`).

## Context
- `docs/product/PILOT_SPEC.md §2` & `docs/architecture/ADR.md §ADR-003` define exact roles:
  - **Clinic operator:** secure session, strictly scoped to their `businessId`; cannot read another clinic's data (`TESTING_STRATEGY.md`). No public staff signup.
  - **Visitor:** no login account; accesses ONLY their single lead/appointment using a short-lived HMAC-signed booking token whose SHA-256 hash matches `MissedCall.bookingTokenHash`. Sequential IDs never authorize access (`CD-F3-F`).
  - **Worker/service:** least-privilege internal boundary; cannot approve WhatsApp sends or change clinic config (`CD-F2-F`).
  - **Anonymous/public:** denied on leads, previews, imports, exports, and clinic config (`CD-F1-F`, `CD-F5-F`).
- `02-STANDARDS.md §S1` (ASVS V6/V7/V8 L2): Argon2id password hashing, `HttpOnly`/`Secure`/`SameSite=Lax` cookies, session rotation on login, server-side invalidation on logout, CSRF protection on cookie-authenticated mutations, rate limiting on login/token endpoints.

## Task
1. Implement operator session management: login/logout API routes, Argon2id verification, server-backed or signed revocable session store rotated on login, CSRF verification on state-changing operator routes, and IP/account rate limiting.
2. Implement `requireOperator()` returning `{ operatorId, businessId }` (401 if unauthenticated, 403 if wrong clinic/role) and explicit clinic-scope filter helpers so no route queries without `businessId`.
3. Implement visitor booking token service: generate opaque CSPRNG token + HMAC signature + expiry (`bookingTokenHash` stored on `MissedCall`), constant-time verification (`crypto.timingSafeEqual`), rejecting expired, tampered, wrong-lead, or wrong-clinic tokens (`401`/`403`).
4. Implement explicit worker permission marker so worker functions take a `WorkerPrincipal` that lacks operator-approval capability (`assertNotWorkerSelfApproval`).
5. Write tests covering login/logout/session rotation, CSRF failure, rate limiting, cross-clinic denial, and `CD-F3-F` token expiry/tamper/swap denial.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `PLAN.md`, `14` schema, and `PILOT_SPEC.md §2`.
2. **Plan:** outline session format, CSRF mechanism, booking token payload/hash design, and rate-limiter strategy in ≤ 6 bullets.
3. **Tests first:** write failing unit & integration tests for all 4 roles, CSRF rejection, session rotation/logout, cross-clinic denial, and `CD-F3-F` expired/tampered/wrong-lead tokens.
4. **Implement:** build auth, token, CSRF, rate limit, and guard modules cleanly.
5. **Verify:** run format, lint, typecheck, and all auth/permission tests against real test DB.
6. **Self-review:** check zero tokens/passwords logged, constant-time signature checks, and no public signup endpoint.

## Constraints
- Follow `AGENTS.md`.
- Standards: `02-STANDARDS.md §S1` (ASVS V6/V7/V8 L2, CSPRNG, `timingSafeEqual`, rate limits, fail closed), `§S4` (login UI must allow paste and password managers later).
- Do not build: public operator registration/signup, patient accounts/portals, OAuth social login, or multi-branch role hierarchies (`ADR-003`, `SCOPE.md`).
- Never embed raw `callerPhone` inside signed visitor token payloads (include opaque `callId`, `businessId`, `jti`, `exp` only).

## Acceptance (done means)
- [ ] Operator login/logout rotates session, invalidates server-side, enforces CSRF & login rate limits
- [ ] Every clinic guard enforces `businessId` ownership; second synthetic clinic operator gets `403`/`404`
- [ ] Visitor token verification (`timingSafeEqual`) rejects expired, forged, or swapped-lead tokens (`CD-F3-F`)
- [ ] Worker principal structurally cannot invoke operator-approval path (`CD-F2-F`)
- [ ] Format, lint, typecheck, auth tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If session cookie flags, CSRF validation, or Argon2 native bindings fail on the platform after 3 attempts, stop and report exact platform/build logs.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run & real test output, (3) case IDs covered (`CD-F3-F` token/role rules, `CD-F2-F` worker role boundary, `Security isolation`), (4) new dependencies (only if approved in `PLAN.md`), (5) assumptions made, (6) open questions, (7) **human review focus**: session cookie config, CSRF check, booking token crypto & TTL. Propose Conventional Commit (`feat(auth): add operator sessions, CSRF and signed booking tokens`) and PR summary.

## Stop and ask if
- A native dependency (e.g., Argon2) lacks prebuilt binaries or requires altering `PLAN.md`.
- `SPEC-LOCK.md` specifies non-password operator auth not yet confirmed by the owner.
