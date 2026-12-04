# 70 — Staging Deployment & Provider Sandbox Verification · CallbackDesk

**Stage:** Ship
**Mode:** Agent (prep/scripts/verification) + Human (hosting creds, DNS, provider accounts)  ·  **Fresh chat:** no
**Run after:** `63-supply-chain-and-license-audit.md` (zero unresolved critical/high defects from `61`–`63`)
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1`, `§S5`, `§S9`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Deployment config, `.env.example`, `package.json`
**Gate:** `CD-01`, `CD-02`, `CD-03`, `CD-04`, `CD-06`, `CD-07` (must be confirmed for staging sandbox verification)
**Human inputs needed:** Staging host access, staging PostgreSQL URL, private export path, telephony & WhatsApp **sandbox** secrets/test number entered directly into staging secret vault (NEVER pasted into agent chat!)
**Produces:** Verified staging readiness/deployment checklist, staging smoke & provider sandbox test records in `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a release/SRE engineer executing CallbackDesk's staging rollout and verifying real sandbox integration without touching production data.

## Context
- `docs/operations/DEPLOYMENT.md` sequence:
  1. Pin Node.js & install with `npm ci`, run checks, `npm run build`.
  2. Provision separate **staging** PostgreSQL & private `EXPORT_STORAGE_DIR` (never share DBs/buckets with dev or prod). Back up before migration, then apply controlled migration (`npx prisma migrate deploy` or pinned command).
  3. Deploy staging web (`npm run start`) behind HTTPS with raw-body webhook support and start worker (`npm run worker`). Verify `/api/health` and `/api/ready`.
  4. Configure telephony & WhatsApp **sandbox** webhooks/credentials (entered directly by human in host secret store).
  5. Execute M2 staging smoke end-to-end (`TESTING_STRATEGY.md`): real sandbox missed call/approved CSV → deduplicated lead → operator-approved WhatsApp → provider delivery status → visitor slot pick → transactional booking → CSV/ICS export, PLUS failure checks (duplicate call, zero slots, denied/failed send retryable, unauthorized token/cross-clinic blocked) and rollback test.

## Task
1. Verify pre-deploy build & migration dry-run locally (`npm ci`, `npm run build`, migration status check, `validateWebEnv`/`validateWorkerEnv` fail-fast check with synthetic staging-shaped env).
2. Walk the human through staging secret provisioning & webhook URL configuration (`HTTPS` + raw body verification) without ever asking the human to paste real tokens into chat.
3. Run/verify staging smoke checks (via safe synthetic/sandbox test contact `CD-04`), verify worker retry visibility (`send_failed` -> retry), verify rollback procedure (`DEPLOYMENT.md`), and record exact staging URL/commit SHA/sandbox evidence IDs into `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `.env.example`, `package.json` build/start/worker/migrate scripts, and `TEST_EVIDENCE.md`.
2. **Plan:** list staging deploy steps, human-only secret entry points, smoke checks, and rollback check in ≤ 6 bullets.
3. **Pre-deploy verify:** verify build, migration compatibility (expand/contract check), and health endpoints.
4. **Stage & smoke (with human-supplied staging host/sandbox):** run migration step, verify `/api/health` & `/api/ready`, run M2 staging smoke + failure checks, and verify previous release rollback readiness.
5. **Record evidence:** update `docs/engineering/TEST_EVIDENCE.md` with staging `provider mode = sandbox`, sanitized IDs, timestamps, and reviewer; update `PROGRESS.md`.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S1/S5`.
- **NEVER ask for or ingest real production credentials, real patient phone numbers, or live provider keys into the agent chat or repo.**
- Simulated provider success is NEVER acceptable as staging sandbox evidence (`SCOPE.md`, `CD-06`).
- Production deployment remains strictly a human-gated post-M3 action (`DEPLOYMENT.md`).

## Acceptance (done means)
- [ ] Staging build, migration step, `/api/health`, `/api/ready`, HTTPS raw-body webhooks, and `npm run worker` verified green
- [ ] M2 staging smoke proves F1–F5 + duplicate event, zero slots, `send_failed` retry, expired token, and cross-clinic/role denials using synthetic/approved test contact (`CD-04`)
- [ ] Written release version, migration ID, and rollback verification recorded
- [ ] `docs/engineering/TEST_EVIDENCE.md` & `ai-prompts/_state/PROGRESS.md` updated truthfully (`sandbox` mode explicitly labelled)

## Failure budget
If staging migration, raw-body webhook validation behind proxy, or worker connection fails after 3 attempts, stop, pause external sends (`DEPLOYMENT.md`), and diagnose from sanitized server logs before redeploying.

## Output contract
Finish with a **verification report**: (1) files changed, (2) staging commands & smoke outputs, (3) case IDs proven on staging (`M2` evidence), (4) new dependencies (`none`), (5) human-only steps completed vs remaining (production creds, DNS, KYC), (6) open blockers, (7) **human review focus**: staging migration order, rollback plan, webhook raw-body preservation behind HTTPS proxy. Propose Conventional Commit (`docs(ops): record staging deployment and M2 smoke evidence`) and PR summary.

## Stop and ask if
- Staging secrets/sandbox accounts (`CD-01`, `CD-02`, `CD-04`) are not yet provisioned by the client owner.
- A staging proxy strips/re-serializes webhook raw bodies breaking HMAC verification.
- Any step risks touching production database or real patient contacts.
