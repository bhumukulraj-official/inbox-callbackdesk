# Architecture Decision Records — CallbackDesk

These records cover the ₹35,000 bounded pilot for one clinic, one missed-call source and one approved WhatsApp template.

## ADR-001 — Next.js full-stack application with a small provider worker

- **Status:** Accepted
- **Context:** The pilot needs an operator lead/appointment view and a public booking page, plus reliable provider webhook/send handling. It does not need a voice agent or multiple deployables.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a small worker path for provider events/outbound messages. Keep clinic configuration, lead, message approval, slot booking and export in one codebase. Use server-side validation and authorization for every mutation.
- **Consequences:** One deployment keeps the pilot bounded. The client must approve hosting that supports webhook raw bodies and the worker duration. A voice agent, call recording or multi-branch platform requires a new ADR and scope/price review.

## ADR-002 — PostgreSQL for leads, slots, messages and appointments

- **Status:** Accepted
- **Context:** Missed calls, message attempts, slot capacity and appointments need transactional integrity. Duplicate provider events and concurrent slot selection are the main data risks.
- **Decision:** Use PostgreSQL for `MissedCall`, `MessagePreview`, `OutboundMessage`, `Slot`, `Appointment`, `ExportBatch` and `AuditEntry`. Enforce unique provider event IDs, unique message idempotency keys and transactional slot-capacity checks. Store contact data only as approved, with masked export by default. Use UTC timestamps plus the clinic time zone for display.
- **Consequences:** Double booking and duplicate leads can be prevented with database constraints/transactions. The client must approve retention, backup and contact-data handling. Exact slot/capacity indexes and retention are implemented after CD-01 to CD-04 close.

## ADR-003 — Operator, visitor-token and worker authorization

- **Status:** Accepted
- **Context:** Clinic staff and visitors have different permissions, while provider callbacks need a separate machine identity. Sequential appointment IDs must not expose patient/customer data.
- **Decision:** Use maintained operator authentication with secure sessions and clinic-scoped authorization. Give visitors short-lived signed, single-lead booking tokens with no list permission. Verify provider webhook signatures over the required raw payload and use a least-privileged worker identity. Require operator approval before any outbound message; worker cannot approve its own send.
- **Consequences:** No public staff signup or patient account is required. Token expiry/rotation, staff offboarding and provider secrets become handover items. Any future patient portal or multi-branch role model needs a new ADR.

## ADR-004 — Verified webhooks and queued, idempotent WhatsApp sends

- **Status:** Accepted
- **Context:** Provider callbacks can repeat and outbound sends can time out after acceptance. The pilot must not create duplicate leads/appointments or claim a message was sent without provider evidence.
- **Decision:** Persist verified provider events before acknowledging them, deduplicate by provider event ID, and use a small PostgreSQL-backed outbound job table for approved WhatsApp sends. Use bounded exponential backoff and an idempotency key per lead + template + booking token. Keep slot selection/confirmation synchronous and transactional. Generate CSV/ICS exports synchronously for one clinic/date range.
- **Consequences:** A provider outage leaves visible queued/failed work rather than false success. The operator must review permanently failed sends. A high-volume multi-clinic rollout, voice provider or marketing-message campaign requires new scope, queue capacity review and provider approval.
