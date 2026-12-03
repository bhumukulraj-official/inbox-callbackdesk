# Testing and acceptance — CallbackDesk

Status: **cases defined; execution not yet recorded**. Use approved synthetic callers/contacts and provider sandbox or explicitly approved test numbers. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| CD-F1-P / CD-F1-F | Create missed-call lead | **Pass:** a valid signed provider event or approved call-log row creates one lead with normalized contact, source event ID and booking token. | **Fail:** invalid signature, unknown clinic, malformed row or duplicate event is rejected/deduplicated with sanitized evidence; anonymous import is denied. |
| CD-F2-P / CD-F2-F | Approve/send WhatsApp | **Pass:** the operator approves the exact template/version and the provider accepts one message; provider ID/status is stored and visible. | **Fail:** worker self-approval, unapproved template, expired token, invalid recipient, denied scope, timeout or rate limit leaves `send_failed` and never shows sent. Retry does not duplicate the message. |
| CD-F3-P / CD-F3-F | Pick conflict-free slot | **Pass:** a valid token sees current slots and selects one; a concurrent request cannot take the same last capacity. | **Fail:** expired/cross-lead token, past slot, unknown clinic or stale capacity is denied and reloads truthful availability; no sequential-ID access to another lead. |
| CD-F4-P / CD-F4-F | Save appointment/confirmation | **Pass:** one transactional save creates one appointment and on-screen confirmation with clinic, time and reference. | **Fail:** retry/double-click or concurrent confirmation creates only one appointment; failed save leaves capacity consistent; visitor cannot alter another appointment; operator cancellation requires a reason. |
| CD-F5-P / CD-F5-F | Export appointments | **Pass:** the operator exports the approved date range as CSV/ICS with reference, time, approved resource and masked contact. | **Fail:** empty range is a true empty state; export failure is retryable without changing appointments; visitor/anonymous/cross-clinic export is denied. |

## State, provider and concurrency checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including `send_failed`, cancellation and failed-export branches.
- Replay each provider event twice and confirm one lead/message effect. Persist-before-acknowledge and raw-body signature handling are verified.
- Simulate provider timeout after acceptance, then retry with the same idempotency key; confirm no duplicate WhatsApp message.
- Run two concurrent requests for the last slot and confirm one booking only, with the loser receiving a clear availability refresh.
- Verify booking tokens expire, are scoped to one lead/clinic and cannot be swapped for another appointment.

## Security and operational checks

- Clinic operator cannot read another clinic's leads/appointments; visitor cannot list leads or configuration; worker cannot approve messages.
- Logs/exports exclude full message payloads, secrets and unapproved contact fields. Webhook signatures, stale events and replay are tested.
- Staging smoke, backup restore and one representative lead/message/appointment verification are recorded before M3. Provider sandbox versus live test evidence is labelled explicitly.

## Release gate / evidence register

No unresolved critical/high security, double-booking or data-loss defect is accepted. The business owner approves F1–F5, provider mode, template, slot/cancellation rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Provider evidence | Sanitized event ID, template/version, delivery status and retry/idempotency result |
| Booking evidence | Slot/capacity result, appointment reference and sanitized confirmation |
| Handover | Accepted limitations, provider owner, retention and client signatory |
