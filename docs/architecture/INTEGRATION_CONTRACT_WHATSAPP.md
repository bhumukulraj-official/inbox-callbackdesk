# Integration contract — WhatsApp booking-link send (CallbackDesk)

Status: **proposed; provider, business number, template and sandbox/live approval not yet confirmed**. Owner: Client owner + Studio lead. Close CD-02/CD-04/CD-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp provider; outbound operator-approved booking-link template and inbound delivery/failure status. No inbound bot or bulk campaign. |
| Sandbox vs live | Provider sandbox/test recipient first; live only after business number, template and client approval. Simulated success is not acceptance evidence. |
| Credentials / scopes | Server-side token/secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique lead + template version + booking-link key; retry/callback cannot send a duplicate message. |
| Failure / timeout | Denied template, expired token, invalid recipient, timeout or rate limit leaves `send_failed` with sanitized retry state and never shows “sent”. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key and requires the approved template. |
| Consent | Send only to the approved test/consented recipient with the approved template/language; opt-out suppresses future sends. |
| Data limits | Message contains only approved clinic/booking-link fields; logs and exports exclude full phone numbers unless explicitly approved. |
