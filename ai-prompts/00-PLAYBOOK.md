# CallbackDesk — AI Build Playbook

**Product:** CallbackDesk — bounded pilot MVP (₹35,000) for one clinic, salon, or dental practice. One approved missed-call source creates a deduplicated lead (`missed`); the clinic operator approves a WhatsApp booking-link message (`message_approved` → `message_sent` / `send_failed`); a visitor books a conflict-free future slot via a short-lived signed single-lead token (`slot_picked` → `booked`); and the front desk exports CSV/ICS appointments with masked contacts by default (`exported`).
**Stack:** One Next.js (TypeScript) full-stack application with server-side domain modules, PostgreSQL (Prisma proposed in `docs/operations/DEPLOYMENT.md`), and a bounded PostgreSQL-backed provider worker (`npm run worker`).
**Milestone gates:**
- **M1 (Scope feasibility):** Owner closes `CD-01`–`CD-04` and `CD-06`, supplies fixtures, and verifies F1 intake + WhatsApp sandbox acceptance.
- **M2 (Reviewable pilot):** F1–F5 plus duplicate event, `send_failed`, expired token, last-slot race, and failed export demonstrated on staging.
- **M3 (Handover):** Full acceptance suite (`docs/engineering/TEST_EVIDENCE.md`), source/lockfile transfer, backup/restore drill, rotated secrets, and named signatory (`CD-07`) acceptance.

---

## 1. Run Order & Checkpoints

Run prompts strictly in numeric order with **one mandatory exception: run `16-cross-cutting-foundations.md` BEFORE `20-feature-F1.md` or any `20+`/`30+` build prompt** so env validation, structured logging with redaction, request IDs, error envelopes, health endpoints, and idempotency/version guards exist before features.

| Order | Prompt | Mode | Fresh Chat? | Attach (`@`) | Artifact / Produces | Human Checkpoint |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Plan | Yes | `README.md`, `docs/**/*`, `internal-files/*`, `01`, `02` | `ai-prompts/_state/SPEC-LOCK.md` | Answer Q1–Q7; approve assumptions; close `CD-01`–`CD-04`, `CD-06`–`CD-08` |
| 2 | `11-plan.md` | Plan | No | `SPEC-LOCK.md`, `docs/**/*`, `01`, `02` | `ai-prompts/_state/PLAN.md` | Approve vertical slices, file tree, ORM, and dependency list |
| 3 | `12-scaffold.md` | Agent | No | `SPEC-LOCK.md`, `PLAN.md`, `01`, `02` | Repo scaffold, `AGENTS.md`, `.env.example`, `.cursorignore`, `README.md` | Verify pinned stable/LTS deps & commands in `AGENTS.md` |
| 4 | `13-ci-guardrails.md` | Agent | No | `PLAN.md`, `01`, `02` | `.github/workflows/*`, CODEOWNERS, PR template | Enable branch protection & required reviewers on host |
| 5 | `14-data-model.md` | Agent | No | `SPEC-LOCK.md`, `PLAN.md`, `ARCHITECTURE.md`, `ADR.md`, `02` | DB schema, reversible migrations, synthetic seed | Verify `businessId`, unique constraints & capacity checks |
| 6 | `15-auth-permissions.md` | Agent | No | `SPEC-LOCK.md`, `PLAN.md`, `PILOT_SPEC.md`, `ADR.md`, `02` | Operator sessions, CSRF, rate limits, signed visitor token verifier | Verify 4-role matrix & denial-path tests |
| 7 | `16-cross-cutting-foundations.md` | Agent | No | `PLAN.md`, `DEPLOYMENT.md`, `01`, `02` | Env schema, redacted logger, error envelope, `/api/health*`, helpers | **Must finish before `20`**; verify no PII in logs |
| 8 | `20-feature-F1.md` | Agent | No | `SPEC-LOCK.md`, `PLAN.md`, `PILOT_SPEC.md`, `01`, `02` | **Golden example:** missed-call intake + CSV fallback + F1 tests | Review code style carefully — `21+` imitates this |
| 9 | `21-feature-F2.md` | Agent | No | F1 anchor, `PILOT_SPEC.md`, `INTEGRATION_CONTRACT_WHATSAPP.md` | `MessagePreview`, operator approval, queued `OutboundMessage` | Verify worker cannot self-approve |
| 10 | `22-feature-F3.md` | Agent | No | F1 anchor, `PILOT_SPEC.md`, `SPEC-LOCK.md` | Public slot picker via signed token & no-slots state | Verify expired/cross-lead token fails closed |
| 11 | `23-feature-F4.md` | Agent | No | F1 anchor, `PILOT_SPEC.md`, `SPEC-LOCK.md` | Transactional booking, confirmation, audited cancellation | Verify optimistic lock & single-capacity release |
| 12 | `24-feature-F5.md` | Agent | No | F1 anchor, `PILOT_SPEC.md`, `SPEC-LOCK.md` | CSV/ICS export, `ExportBatch` checksum, masked phone default | Verify spreadsheet formula neutralization & empty state |
| 13 | `30-integration-telephony.md` | Agent | No | `INTEGRATION_CONTRACT_TELEPHONY.md`, `ADR.md`, F1 anchor | Raw-body signature verifier, stale replay guard, boundary contracts | Confirm sandbox webhook payload shape matches `CD-01` |
| 14 | `31-integration-whatsapp.md` | Agent | No | `INTEGRATION_CONTRACT_WHATSAPP.md`, `ADR.md`, F1 anchor | WhatsApp HTTP client, delivery status webhook, boundary contracts | Confirm sandbox test recipient & template (`CD-02`) |
| 15 | `33-files-and-storage.md` | Agent | No | `PILOT_SPEC.md`, `DEPLOYMENT.md`, `02 §S1`, F1/F5 code | CSV upload validation, private `EXPORT_STORAGE_DIR` & download auth | Verify traversal & MIME/size limits enforced |
| 16 | `35-background-work.md` | Agent | No | `ADR-004`, `DEPLOYMENT.md`, F2/F5 code | `npm run worker`, backoff/jitter, graceful stop, retention cleanup | Confirm bounded retries & `send_failed` state |
| 17 | `38-ui-states-and-a11y.md` | Agent | No | `PILOT_SPEC.md`, `PRD.md`, `02 §S4`, UI components | Loading/empty/error/denied states, 320px/200% zoom, live regions | Check mobile booking flow manually |
| 18 | `39-privacy-consent-retention.md` | Agent | No | `PILOT_SPEC.md`, `02 §S3`, `SPEC-LOCK.md` | Standalone notice, `ConsentRecord`, opt-out, erasure, retention job | Flag notice wording & retention period for counsel (`CD-04`) |
| 19 | `50-unit-test-gap-pass.md` | Agent | No | `TESTING_STRATEGY.md`, `02 §S7`, domain modules | Missing unit/state-machine branch tests | Confirm zero skipped/weakened tests |
| 20 | `51-integration-tests.md` | Agent | No | `TESTING_STRATEGY.md`, integration contracts, `02 §S7` | Real-DB route/service tests + HTTP boundary provider fakes | Verify test DB isolation & contract payloads |
| 21 | `52-e2e-acceptance.md` | Agent | No | `TESTING_STRATEGY.md`, `PILOT_SPEC.md`, `02 §S7` | Critical journey E2E specs mapped to `CD-F1..F5` | Verify no redundant E2E tests or `sleep` waits |
| 22 | `53-negative-security-privacy-tests.md` | Agent | **YES** | `PILOT_SPEC.md`, `ARCHITECTURE.md`, `TESTING_STRATEGY.md`, `02 §S1/S3` | Role-denial, cross-clinic, webhook-forgery, log-redaction tests | Human reviews every security test before merge |
| 23 | `54-concurrency-idempotency-resilience.md` | Agent | No | `ADR-004`, `TESTING_STRATEGY.md`, `02 §S6/S7` | Double-click, replay, last-slot race, timeout-after-accept tests | Confirm deterministic clock/IDs & 1 winner only |
| 24 | `55-test-evidence-register.md` | Agent | No | `TESTING_STRATEGY.md`, `02 §S7`, test output | `docs/engineering/TEST_EVIDENCE.md` populated from real runs | Confirm `NOT RUN` for any unexecuted sandbox/live item |
| 25 | `56-accessibility-and-responsive-checks.md` | Agent | No | `02 §S4`, `TESTING_STRATEGY.md`, built pages | axe-core report, keyboard-only & 320px/200% zoom evidence | Complete manual keyboard sign-off |
| 26 | `57-performance-smoke.md` | Agent | No | `02 §S12`, `DEPLOYMENT.md`, schema & routes | `EXPLAIN` query check, single-clinic load smoke, mobile web vitals | Confirm indexes used & pilot p95 < 500ms |
| 27 | `60-self-review-and-human-pass.md` | Plan/Agent | No | `01`, `02 §S2/S9`, git diff | Cleanups of dead code, noise, over-engineering, bidi scan | Human inspects entire diff |
| 28 | `61-security-review.md` | Plan | No | `ARCHITECTURE.md`, `02 §S1/S2/S3`, codebase | File/line ASVS L1/L2 findings report | Triage & fix critical/high findings via `90-bugfix.md` |
| 29 | `62-independent-review.md` | Plan (RO) | **YES** | `docs/**/*`, `01`, `02`, codebase | Independent findings report (zero code edits) | Human triages findings |
| 30 | `63-supply-chain-and-license-audit.md` | Plan/Agent | No | `package.json`, lockfile, workflows, `02 §S2` | Dependency age/audit/license compatibility report | Confirm zero GPL/viral blockers for client IP transfer |
| 31 | `70-deployment-staging.md` | Agent | No | `DEPLOYMENT.md`, `02 §S5`, `TEST_EVIDENCE.md` | Staging deploy, migration, smoke & rollback check | Human supplies staging creds & tests sandbox providers |
| 32 | `71-backup-restore-runbook.md` | Agent | No | `DEPLOYMENT.md`, `02 §S3/S5` | Verified backup/restore drill + DPDP 72h breach runbook | Client owner signs backup ownership |
| 33 | `72-handover-docs.md` | Agent | No | `HANDOVER.md`, `02 §S13`, codebase, `TEST_EVIDENCE.md` | As-built handover docs, data inventory, `CHANGELOG.md` | Human rotates all temporary secrets & removes dev access |
| 34 | `73-release-gate-audit.md` | Plan (RO) | No | `TESTING_STRATEGY.md`, `HANDOVER.md`, `internal-files/delivery.md`, `02 §S9` | Pass/fail M1–M3 & release gate audit + proposed doc diffs | Named signatory records M3 acceptance (`1.0.0`) |

**Utilities (run as needed):** `90-bugfix.md` · `91-change-request.md` · `92-resume-context.md` · `93-dependency-update.md`.

---

## 2. Acceptance Case Traceability

| Case / Check | Owning Feature / Build Prompt | Verification Prompt(s) | Lowest Proof Level |
|---|---|---|---|
| `CD-F1-P` (valid signed event / CSV creates normalized lead + token) | `20-feature-F1.md`, `30-integration-telephony.md`, `33-files-and-storage.md` | `50`, `51`, `52`, `55` | Unit + Integration + E2E |
| `CD-F1-F` (bad signature, unknown clinic, malformed CSV, duplicate, anon import denied) | `20-feature-F1.md`, `30-integration-telephony.md`, `33-files-and-storage.md` | `50`, `51`, `53`, `54`, `55` | Unit + Integration + Negative |
| `CD-F2-P` (operator approves exact template, provider accepts one send, ID/status stored) | `21-feature-F2.md`, `31-integration-whatsapp.md`, `35-background-work.md` | `50`, `51`, `52`, `55` | Unit + Integration + E2E |
| `CD-F2-F` (worker self-approve, bad template, expired token, timeout -> `send_failed`, safe retry) | `21-feature-F2.md`, `31-integration-whatsapp.md`, `35-background-work.md`, `39` | `50`, `51`, `53`, `54`, `55` | Unit + Integration + Negative + Concurrency |
| `CD-F3-P` (valid token views future slots & selects one; concurrent last slot blocked) | `22-feature-F3.md`, `38-ui-states-and-a11y.md` | `50`, `51`, `52`, `54`, `55` | Unit + Integration + E2E + Concurrency |
| `CD-F3-F` (expired/cross-lead token, past slot, unknown clinic, stale capacity, seq-ID denied) | `22-feature-F3.md`, `15-auth-permissions.md` | `50`, `51`, `53`, `55` | Unit + Integration + Negative |
| `CD-F4-P` (transactional save creates 1 appointment + confirmation with clinic/time/ref) | `23-feature-F4.md`, `38-ui-states-and-a11y.md` | `50`, `51`, `52`, `55` | Unit + Integration + E2E |
| `CD-F4-F` (double-click/race creates 1 booking, rollback safe, other-appt blocked, audited cancel) | `23-feature-F4.md` | `50`, `51`, `53`, `54`, `55` | Unit + Integration + Negative + Concurrency |
| `CD-F5-P` (CSV/ICS export in date range with ref, time, resource, masked contact) | `24-feature-F5.md`, `33-files-and-storage.md` | `50`, `51`, `52`, `55` | Unit + Integration + E2E |
| `CD-F5-F` (empty range true empty, retryable failure, visitor/anon/cross-clinic/full-phone denied) | `24-feature-F5.md`, `33-files-and-storage.md` | `50`, `51`, `53`, `55` | Unit + Integration + Negative |
| State transitions & branch checks (`TESTING_STRATEGY.md`) | `14`, `20`–`24`, `35` | `50`, `51`, `54`, `55` | Unit + Integration |
| Security, redaction & cross-clinic isolation (`TESTING_STRATEGY.md`) | `15`, `16`, `20`–`24`, `30`, `31`, `39` | `53`, `61`, `62`, `55` | Integration + Negative + Review |
| Staging smoke, backup restore & sandbox-vs-live evidence (`TESTING_STRATEGY.md`) | `70`, `71` | `55`, `57`, `70`, `71`, `73` | Staging / Ops |

---

## 3. Open-Decision Register (`docs/product/PILOT_SPEC.md §3`)

**Run `10-discovery-spec-lock.md` first.** No gated prompt may proceed until the owner closes the open decision or approves a labelled assumption in `ai-prompts/_state/SPEC-LOCK.md`.

| ID | Decision | Owner | Blocks Prompts |
|---|---|---|---|
| `CD-01` | Telephony provider, webhook signature format, or approved CSV call-log format | Client owner + provider | `10`, `11`, `20`, `30` (M1) |
| `CD-02` | WhatsApp provider, business number, template/language, sandbox/live mode | Client owner + provider | `10`, `11`, `21`, `31` (M1) |
| `CD-03` | Clinic hours, slot duration/capacity, time zone, cancellation/reschedule rule | Client owner | `10`, `11`, `14`, `22`, `23` (M1) |
| `CD-04` | Consent wording, test contacts, and whether full phone numbers appear in exports | Client owner | `10`, `11`, `21`, `24`, `39`, `53` (M1/M2) |
| `CD-05` | Real intake, approved send & export included at ₹35,000 | Studio lead + Client owner | **Resolved** (voice agent/recording excluded) |
| `CD-06` | Provider-denied fallback (CSV intake) and any change to WhatsApp send commitment | Studio lead + Client owner | `10`, `11`, `20`, `21`, `30`, `31` |
| `CD-07` | Named acceptance signatory and representative call/slot fixtures | Client owner | `10`, `52`, `55`, `70`, `73` (M2/M3) |
| `CD-08` | Tax treatment, revisions, warranty/support, cancellation and IP terms | Studio lead + Client owner | `10`, `72`, `73` (Contract/Quote) |

---

## 4. Human-Only Tasks

Agents cannot execute these; a human must own them:
- Supplying telephony & WhatsApp provider accounts, sandbox/live approvals, approved template text/language, and real test numbers (`CD-01`, `CD-02`, `CD-04`).
- Approving `ai-prompts/_state/SPEC-LOCK.md` and `ai-prompts/_state/PLAN.md`.
- Enabling GitHub/host branch protection, required checks, and CODEOWNERS enforcement (`13`).
- Creating hosting, PostgreSQL, and private storage accounts; entering production/staging secrets directly in the host vault; rotating all temporary credentials at handover (`70`, `72`).
- Reviewing every stage diff, recording AI tool/model in PR descriptions, and manually reviewing security tests written in `53` and reviews in `61`–`62`.
- Obtaining client counsel sign-off on DPDP notice/retention/breach terms, tax treatment, and IP transfer (`CD-04`, `CD-08`), and collecting M1/M2/M3 written sign-off (`CD-07`).

---

## 5. Safe Agent Operation & Working Rules

- Run agents in a sandbox or dev container; **never** auto-accept destructive commands (`rm -rf`, force-push, non-test DB drops, `curl | sh`).
- Keep `.env*`, keys, and provider tokens in `.cursorignore` (`12`). Use **synthetic data only** until production consent/retention is approved; never paste real patient numbers or live provider secrets into an agent chat.
- Read every changed file in the diff before committing. Record AI tool and model in every PR description (`02-STANDARDS.md §S2`, `§S8`).
- Use **Plan mode** before executing for `10`, `11`, `61`, `62`, `73`, `91`. Use a **fresh chat** for `53` and `62`.
- Commit after each green stage using Conventional Commits. If an agent drifts, revert the uncommitted slice and tighten the prompt instead of stacking patchwork follow-ups.

---

## 6. Skipped Prompts

| Prompt | Status | Reason |
|---|---|---|
| `32-payments.md` | Skipped | `PAYMENTS = NO`. CallbackDesk collects no patient/clinic payments (`SCOPE.md`, `PILOT_SPEC.md`); client pays providers directly. |
| `34-llm-features.md` | Skipped | `LLM = NO`. Uses static approved WhatsApp template (`INTEGRATION_CONTRACT_WHATSAPP.md`); voice agent/AI triage excluded (`SCOPE.md`). |
| `36-realtime-or-live-updates.md` | Skipped | `REALTIME = NO`. Slot confirmation is synchronous/transactional and outbound status updates via webhook + bounded worker (`ADR-004`). |

---

## 7. Known Doc Gaps & Standards Conflicts

1. **ORM & tooling open in ADR:** `ADR.md` commits to Next.js + PostgreSQL while `DEPLOYMENT.md` only *proposes* Prisma (`npx prisma migrate deploy`), `npm test`, and `npm run worker`. Resolved in `10`–`12`.
2. **Single-clinic vs cross-clinic isolation:** `SCOPE.md` restricts pilot to one clinic and excludes multi-tenancy, yet `PILOT_SPEC.md`, `ARCHITECTURE.md`, and `TESTING_STRATEGY.md` require `businessId` scoping and cross-clinic denial tests. Prompts enforce `businessId` scoping in schema/auth/tests while blocking multi-branch/SaaS signup UI.
3. **Cancel vs reschedule & post-export cancel (`CD-03`):** `CD-03` mentions "cancellation/reschedule rule", while state rules define `booked → exported` and releasing capacity once without clarifying visitor reschedule or post-export cancellation. Gated in `10`, `22`, `23`.
4. **Operator auth mechanism unspecified:** `ADR-003` specifies "maintained operator authentication with secure sessions" without naming method/provisioning. Defaulted conservatively to S1 session/Argon2id baseline in `10`/`15`.
5. **DPDP technical hooks vs docs (`02-STANDARDS.md §S3` wins):** `PILOT_SPEC.md`/`INTEGRATION_CONTRACT_WHATSAPP.md` require consent and opt-out; `§S3` is stricter, adding standalone notice versioning, erasure/withdrawal endpoint, retention enforcement, and 72-hour Data Protection Board breach-intimation runbook (`39`, `71`).
6. **Evidence file path:** `HANDOVER.md` points to `TESTING_STRATEGY.md` for retained evidence, while `55` creates `docs/engineering/TEST_EVIDENCE.md` so planning docs stay clean until `73` proposes handover updates.

---

## 8. Legal & Compliance Review Items (Client Counsel)

- **DPDP Act 2023 / Rules 2025 applicability & notice (`CD-04`, `§S3`):** Verify notice language, consent capture/withdrawal flow, retention schedule for call logs/leads/consents/security logs (Rule 6), and whether pediatric patients/minors could occur (Rule 10 verifiable parental consent).
- **Telephony & WhatsApp compliance:** TRAI/DND/WhatsApp Business template approval and provider DPAs (`CD-01`, `CD-02`).
- **Medical/clinical disclaimer:** Confirm public booking page wording makes clear CallbackDesk provides scheduling only — no emergency triage, diagnosis, or clinical records (`SCOPE.md`).
- **Commercial contract (`CD-08`):** GST/tax inclusive vs exclusive on ₹35,000, revision cap, warranty/support boundary, and IP ownership terms.
