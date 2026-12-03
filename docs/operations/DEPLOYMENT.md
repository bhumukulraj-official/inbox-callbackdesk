# Deployment, integrations and operations — CallbackDesk

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, telephony/WhatsApp account, database or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, a bounded provider worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private export storage.
- One approved missed-call source: telephony provider webhook or, if access is denied, the client-approved call-log CSV format (CD-01/CD-06). One approved WhatsApp business number/provider, template/language and sandbox or live access (CD-02).
- Client owner supplies clinic hours/slot duration/capacity/time zone/cancellation rule (CD-03), consent wording/test contacts/export phone-number rule (CD-04), representative call/slot fixtures and acceptance signatory.
- The client pays telephony, WhatsApp, hosting and message fees directly. No voice agent, call recording or clinical system account is required.

## Provider-specific readiness

Close CD-01 to CD-04 and CD-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT_TELEPHONY.md` and `../architecture/INTEGRATION_CONTRACT_WHATSAPP.md` in sandbox/test mode: signed webhook or approved import, duplicate event handling, template approval, delivery callback and failure retry. Simulated provider success is not acceptance evidence. If WhatsApp access is denied, stop for a written re-scope/re-quote rather than substituting a fake send.

## Environment separation

Use separate synthetic development, staging and production databases, telephony numbers/webhooks and WhatsApp recipients. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `BOOKING_TOKEN_SECRET` — application origin, PostgreSQL, operator session and signed visitor booking links.
- `TELEPHONY_WEBHOOK_SECRET`, `CALL_LOG_IMPORT_MAX_ROWS` — verified missed-call intake or bounded fallback import.
- `WHATSAPP_PROVIDER`, `WHATSAPP_API_BASE_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID` — approved send path.
- `WHATSAPP_TEMPLATE_NAME`, `WHATSAPP_TEMPLATE_LANGUAGE`, `WHATSAPP_WEBHOOK_SECRET` — approved template and status callback verification.
- `CLINIC_TIME_ZONE`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS` — slot calculations and private CSV/ICS output.
- `WORKER_POLL_INTERVAL_SECONDS`, `PROVIDER_MAX_ATTEMPTS` — bounded provider queue and retry policy.

Never commit real caller numbers, patient data, provider tokens or webhook secrets. Use synthetic contacts until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed worker with `npm run worker`. Configure the telephony and WhatsApp sandbox webhooks with raw-body signature verification. Run F1–F5 smoke and failure cases: duplicate calls, no slots, denied provider, failed send and unauthorized booking.
4. Verify one real sandbox path end to end: missed-call event/import → deduplicated lead → operator-approved WhatsApp → provider status → visitor slot → transactional appointment → CSV/ICS export. Confirm a failed send remains retryable and a retry does not duplicate the message.
5. Configure bounded retries, queue monitoring, export retention and client-approved message/hosting spend. Deploy production only after approval. Record version, migration and smoke result; keep the previous release for rollback.

## Backups, retention and recovery ownership

The client owner/technical contact owns database and export backups, provider account recovery and retention. Proposed baseline until CD-04/CD-07 close: daily encrypted PostgreSQL and export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Lead/call/consent retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe webhook authentication failures, old queued jobs, WhatsApp send/delivery failures, booking conflicts, export failures, database health and backup age. Alert through one client-approved channel without caller/patient payloads or secrets. Track telephony/WhatsApp usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Telephony/WhatsApp outage or expired token:** pause external sends, preserve queued work, rotate/re-authorize and replay idempotently after recovery; verify no duplicate leads/messages.
- **Incorrect slot/booking behavior:** pause public booking, preserve appointment/audit evidence, correct the slot rule and reconcile affected bookings with the clinic.
- **Caller/patient data exposure:** revoke affected access/keys, stop public links, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop jobs and writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
