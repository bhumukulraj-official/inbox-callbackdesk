# 61 — Security & Privacy Architecture Audit · CallbackDesk

**Stage:** Review (**Findings report only — do not edit product code here**)
**Mode:** Plan then Agent (writes `ai-prompts/_state/SECURITY-REVIEW.md` & updates `PROGRESS.md` only)  ·  **Fresh chat:** no
**Run after:** `60-self-review-and-human-pass.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/product/PILOT_SPEC.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S2`, `§S3`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Entire `src/`, `prisma/`, `next.config.*`, `.env.example`, `.cursorignore`
**Gate:** none
**Human inputs needed:** Human triage of findings (critical/high must be fixed via `90-bugfix.md` before `70`)
**Produces:** `ai-prompts/_state/SECURITY-REVIEW.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior application security reviewer auditing CallbackDesk against its security model and OWASP ASVS 5.0 (`02-STANDARDS.md §S1`).

## Context
- `02-STANDARDS.md §S1` requires ASVS L1 baseline across applicable chapters and **ASVS L2** on:
  - **V2 Validation and Business Logic**, **V4 API and Web Service**, **V5 File Handling**, **V6 Authentication**, **V7 Session Management**, **V8 Authorization**, **V13 Configuration**, **V14 Data Protection**, **V16 Security Logging and Error Handling** (plus V1, V3, V11, V12, V15 L1).
- `docs/architecture/ARCHITECTURE.md` ("Security and privacy model") requires: `businessId` enforcement on every query, maintained operator sessions, short-lived signed single-lead tokens (no sequential-ID access), least-privilege worker unable to approve sends, raw-body webhook signature verification + persist-before-ack, encrypted long-lived provider tokens, redacted logs/exports, and rate limiting.
- `02-STANDARDS.md §S3` requires DPDP Rule 3/6 technical safeguards (affirmative consent, immediate opt-out suppression, masked exports, zero clinical data).

## Task
1. Inspect all route handlers, domain guards, DB queries, auth/session/token helpers, webhook verifiers, CSV/export handlers, logger, env config, Next.js headers, and `tests/security/`.
2. Evaluate every rule in `ARCHITECTURE.md` and each applicable ASVS 5.0 chapter (by **chapter name only** — never invent requirement numbers!) and `02-STANDARDS.md §S3`:
   - Cite exact `file:line-range` evidence for both passing controls and gaps.
   - Rank every finding (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`) with concrete exploit/failure scenario and exact remediation recommendation.
3. Write `ai-prompts/_state/SECURITY-REVIEW.md` (zero edits to application source files).

## Process
1. **Explore (read-only):** trace every entry point (`src/app/api/**/*`, server actions, `src/worker/**/*`) from untrusted input to PostgreSQL / filesystem / outbound HTTP.
2. **Audit systematically:** check Access Control (V8/V4), Input/CSV/SQL (V1/V2/V5), Auth/Session/CSRF (V6/V7), Webhooks/Crypto (V11/V12), Config/Secrets (V13/V14), Logging/Errors (V16), and DPDP hooks (`§S3`).
3. **Write `SECURITY-REVIEW.md`:** list chapter-by-chapter status, exact `file:line` citations, and ranked findings.
4. **Update `PROGRESS.md`:** mark `61` complete and log any open blocker findings under Decisions/Deviations.

## Constraints
- Follow `AGENTS.md`. Do NOT modify source code, migrations, or tests in this prompt.
- Cite ASVS 5.0 by chapter name only (`02-STANDARDS.md §S1`); never fabricate clause numbers.
- Never claim CallbackDesk "is secure" or "is legally compliant" — report verified controls, unverified gaps, and items requiring human/counsel review.

## Acceptance (done means)
- [ ] Every API route, server action, worker path, and file handler audited with exact `file:line` citations
- [ ] All applicable ASVS 5.0 chapters (L2 chapters explicitly highlighted) & `§S3` hooks evaluated without invented IDs
- [ ] Findings ranked cleanly by severity in `ai-prompts/_state/SECURITY-REVIEW.md`
- [ ] Zero product code edited; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If source files or tests are unreadable or incomplete, stop and note exact missing scope without speculating on uninspected code.

## Output contract
Finish with a **verification report**: (1) review file created, (2) files/routes inspected, (3) findings count by severity (`C/H/M/L`), (4) new dependencies (`none`), (5) assumptions made, (6) findings blocking `70-deployment-staging.md`, (7) **human review focus**: any `CRITICAL`/`HIGH` findings to route into `90-bugfix.md`. Propose Conventional Commit (`docs(security): record ASVS and privacy review findings`) and PR summary.

## Stop and ask if
- A `CRITICAL` vulnerability (e.g., missing auth/clinic check, raw token leak, webhook signature bypass) is detected — immediately block staging deployment until fixed via `90-bugfix.md`.
