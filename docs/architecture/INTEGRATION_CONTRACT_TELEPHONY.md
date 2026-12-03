# Integration contract — Missed-call intake (CallbackDesk)

Status: **proposed; telephony provider or approved call-log import not yet confirmed**. Owner: Client owner + Studio lead. Close CD-01/CD-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved telephony/missed-call provider webhook inbound to CallbackDesk; if access is denied, the only fallback is an operator-uploaded client-approved call-log CSV with the same fields. |
| Sandbox vs live | Provider test account/number and synthetic calls first; live only after client approval. Imported fixtures are labelled client-approved, not live calls. |
| Credentials / scopes | Server-side webhook secret/token reference with minimum missed-call read scope; rotate at handover. No call recording access. |
| Webhook/callback | Verify provider signature over the required raw payload, validate account/number mapping and event type, reject stale/replayed events and persist before acknowledging. |
| Idempotency | Unique provider + event ID; fallback uses clinic + source call ID + timestamp hash. Replay/import returns the existing lead and cannot duplicate it. |
| Failure / timeout | Invalid signature, malformed payload/row, unknown clinic, timeout or provider outage is rejected/retried with sanitized evidence and no fabricated lead. |
| Retry | Bounded backoff for transient provider/API failures; permanent failures stop for operator review. Re-import uses the same source keys. |
| Data limits | Store caller number, call timestamp, source/event ID and clinic mapping only; no recording or clinical data. Retention follows CD-04/CD-05. |
| Fallback boundary | Call-log import is a documented intake fallback only; it does not simulate a WhatsApp send or provider success. |
