# Architecture — CallbackDesk

Status: proposed minimal design for the ₹35,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a small provider worker.** Modules: operator identity/clinic configuration → verified missed-call intake/import → lead/booking token → message preview/approval → queued WhatsApp send/status → public slot selection → transactional appointment/confirmation → CSV/ICS export → audit/error handling. Server-side validation and clinic-scope authorization run before every write or provider call.

Data flow: verified event/import → deduplicated lead → operator-approved message → idempotent outbound job → provider status → signed visitor booking link → transactional slot/appointment → export. Provider work is queued with bounded retries; slot booking is synchronous and transactional. A provider failure leaves visible retryable state and never a false success.

## Conceptual data model and access

- `MissedCall(id,businessId,callerPhone,at,sourceEventId,status,bookingTokenHash)` — Operator read; worker/import create. Unique business + source event ID.
- `MessagePreview(id,callId,templateVersion,body,bookingPath,createdBy)` — Operator read/create; worker read. Contains no secret token in logs.
- `OutboundMessage(id,callId,previewId,idempotencyKey,providerId,status,attempts,nextAttemptAt,sanitizedError)` — Operator read/retry; worker create/update. Unique idempotency key.
- `Slot(id,businessId,startsAt,capacity,status)` — Operator read/write; visitor read published availability; worker read.
- `Appointment(id,slotId,callId,patientContact,status,version,confirmedAt)` — Operator read/cancel; visitor read/create only through valid token. Unique active appointment per lead unless approved otherwise.
- `ExportBatch(id,businessId,rangeStart,rangeEnd,format,status,rowCount,checksum,createdBy)` — Operator read/create; worker render/update.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact tokens and message payloads.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-clinic relationships. Store UTC timestamps plus clinic time zone, and mask contact in exports by default. Exact slot/capacity indexes and retention are implemented after CD-01 to CD-04 close.

## State flow and invariants

`missed → message_approved → message_sent → slot_picked → booked → exported`

- Verified call event/import creates `missed`; duplicate source IDs are ignored without a second lead.
- Operator approval: `missed → message_approved`; provider acceptance: `message_approved → message_sent`; provider failure: `message_approved → send_failed` with retry back to `message_approved`.
- Valid slot selection: `message_sent → slot_picked`; stale/conflicting selection returns to available slots.
- Transactional save: `slot_picked → booked`; cancellation follows the approved rule and releases capacity once.
- Successful export: `booked → exported`; failed export leaves `booked` and a retryable export.

Reject actions that do not apply to the current state and use a version/transaction guard on competing mutations. Replaying a provider event or message job must not duplicate an external effect. A failed provider action preserves retryable state and visible evidence.

## Security and privacy model

- Single-clinic scope. Every lead, message, slot, appointment and export query checks clinic ownership; public pages expose only the valid booking-token journey.
- Use maintained operator auth with secure sessions. Visitors receive short-lived signed single-lead tokens; sequential IDs are never authorization. Worker has least privilege and cannot approve messages.
- Verify webhook signatures over the required raw payload, reject stale/replayed events when supported, and persist before acknowledging. Rate-limit public booking and import endpoints.
- Store secrets server-side; encrypt long-lived provider tokens and rotate at handover. Validate phone/date/file inputs and sanitize rendered text. Logs/exports redact tokens and unapproved contact fields.
- Use synthetic callers until the client approves production data, consent, retention and backup. No call audio or clinical content is stored.

## Product-specific safety / design decisions

- One slot cannot be booked twice; the last-capacity check runs in the booking transaction.
- No message is marked sent without provider acceptance; worker cannot approve its own message.
- Provider-denied fallback requires a written decision; simulated success is not acceptance evidence.
- No diagnosis, emergency triage or clinical-record functionality.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
