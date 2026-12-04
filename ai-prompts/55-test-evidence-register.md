# 55 — Test Execution & Evidence Register · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `54-concurrency-idempotency-resilience.md` (all `50`–`54` tests green)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S7`, `§S9`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Test suites (`tests/**/*`)
**Gate:** `CD-07` (named reviewer/signatory recorded if available; sandbox vs fake mode labelled truthfully)
**Human inputs needed:** Reviewer name/initials and optional sandbox provider execution confirmation (`CD-01`/`CD-02`)
**Produces:** `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a QA lead executing CallbackDesk's full test suite and recording truthful, sanitized acceptance evidence.

## Context
- `docs/engineering/TESTING_STRATEGY.md` ("Release gate / evidence register"):
  - Every executed case must record: **Test ID**, **Fixture ID**, **Environment**, **Provider mode** (`fake` / `sandbox` / `live` — never blur fake with live!), **Result** (`PASS` / `FAIL` / `NOT RUN`), **Timestamp (UTC + IST)**, and **Reviewer**.
  - Also retain sanitized evidence blocks for: **Provider evidence** (sanitized event ID, template/version, delivery status, retry/idempotency result), **Booking evidence** (slot/capacity result, opaque appointment reference, sanitized confirmation), and **Handover summary** (accepted limitations, provider owner, retention, client signatory status).
  - **Strict truth rule:** Anything not actually executed in this run (e.g., live WhatsApp sandbox if credentials weren't supplied yet) MUST be recorded as `NOT RUN`. Never claim a pass without real command output.

## Task
1. Execute the complete automated test suites (`unit`, `integration`, `security`, `resilience`, `e2e`) plus `format`, `lint`, `typecheck`, `check:guardrails`, and `npm audit --audit-level=high`.
2. Create `docs/engineering/TEST_EVIDENCE.md` matching `TESTING_STRATEGY.md` tables cleanly:
   - Feature cases `CD-F1-P`, `CD-F1-F`, `CD-F2-P`, `CD-F2-F`, `CD-F3-P`, `CD-F3-F`, `CD-F4-P`, `CD-F4-F`, `CD-F5-P`, `CD-F5-F`.
   - State, provider, concurrency, security, operational, accessibility (`56` pending -> `NOT RUN`), and performance (`57` pending -> `NOT RUN`) rows.
   - Sanitized Provider, Booking, and Export sample evidence (synthetic IDs only — zero real phone numbers, secrets, or tokens).
3. Update `ai-prompts/_state/PROGRESS.md` with exact recorded statuses (`PASS` where verified in fake/test DB, `NOT RUN` for unexecuted sandbox/staging items).

## Process
1. **Explore (read-only):** read `TESTING_STRATEGY.md` required evidence columns and `HANDOVER.md`.
2. **Plan:** confirm exact commands to execute and structure of `docs/engineering/TEST_EVIDENCE.md` in ≤ 6 bullets.
3. **Run full suite:** run every check sequentially/cleanly and capture exact counts, timestamps, and pass/fail outputs.
4. **Record evidence:** write `docs/engineering/TEST_EVIDENCE.md` with 100% factual outputs, provider modes, and sanitized synthetic IDs; leave `56`, `57`, staging, and live sandbox checks honestly marked `NOT RUN` until run.
5. **Verify:** re-read `docs/engineering/TEST_EVIDENCE.md` to confirm zero secrets/PII, zero fabricated passes, and exact alignment with `TESTING_STRATEGY.md`.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S7`.
- Never edit `docs/engineering/TESTING_STRATEGY.md` or `docs/handover/HANDOVER.md` (create `docs/engineering/TEST_EVIDENCE.md` only).
- Never mark any sandbox/live provider test `PASS` if it only ran against a boundary fake; label provider mode explicitly (`boundary-fake` vs `provider-sandbox` vs `live`).

## Acceptance (done means)
- [ ] All automated test suites (`50`–`54`), lint, typecheck, guardrails, and `npm audit` executed with captured outputs
- [ ] `docs/engineering/TEST_EVIDENCE.md` contains all required columns (`Test ID`, `Fixture ID`, `Environment`, `Provider mode`, `Result`, `Timestamp`, `Reviewer`) + Provider/Booking/Handover sections
- [ ] Unrun checks (sandbox live calls, `56`, `57`, staging restore) explicitly marked `NOT RUN`
- [ ] Zero raw phones, secrets, or tokens inside `TEST_EVIDENCE.md`; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If any suite fails during evidence run, stop and log `FAIL` truthfully in `TEST_EVIDENCE.md` and hand off to `90-bugfix.md` — never alter tests or falsify evidence.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands & summary counts, (3) case IDs passed vs `NOT RUN`, (4) new dependencies (`none`), (5) assumptions made, (6) open sandbox/signatory gaps, (7) **human review focus**: `TEST_EVIDENCE.md` truthfulness (`boundary-fake` vs `sandbox`), sanitization check. Propose Conventional Commit (`docs(testing): record CallbackDesk test evidence register`) and PR summary.

## Stop and ask if
- Any automated test fails during the evidence run.
- You are asked to mark an unexecuted sandbox/live case as `PASS`.
