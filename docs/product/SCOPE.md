# Scope and commercial plan — CallbackDesk

**Proposed bounded pilot, pending client acceptance.** Price: **₹35,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Create leads from one approved missed-call provider webhook or approved call-log import, with idempotent source event IDs.
2. **F2:** Render and operator-approve the WhatsApp booking-link message; send through the approved provider sandbox/live path and record delivery/failure.
3. **F3:** Let visitors pick a future, capacity-available slot using a signed single-lead token.
4. **F4:** Save one appointment transactionally, show confirmation and support the approved cancellation rule.
5. **F5:** Export appointments to CSV/ICS for the front desk with masked contact by default.

One clinic, one operator, one missed-call number/source, one booking page, one WhatsApp template/language and one production environment. The client preview may use seeded provider fixtures, but acceptance requires a real approved provider path or the written fallback.

## Explicitly excluded / later phase

Voice agent, call recording, live call answering, emergency handling, diagnosis/triage, clinical records and multiple branches. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹7,000 |
| Implement the approved pilot workflow | ₹19,250 |
| Acceptance tests and defect corrections | ₹5,250 |
| Deployment instructions and handover | ₹3,500 |
| **Total** | **₹35,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Provider/webhook or import format, WhatsApp template/mode, clinic hours/slots, consent and test contacts confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with duplicate event, send failure, expired token, last-slot race and failed export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized provider/appointment records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹17,500 on accepted quote/agreement; 50% ₹17,500 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms provider access and samples. Estimate duration after M1. Voice/call recording, extra branches/templates, larger volumes, marketing campaigns or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- One slot cannot be booked twice; duplicate provider events cannot create duplicate leads/messages.
- A WhatsApp message is not shown as sent without provider acceptance evidence. Operator approval is required before every send.
- If provider access is denied, stop and obtain approval for the documented call-log import fallback and a written decision on the send path, or re-quote. Do not substitute simulated success.
- No diagnosis, emergency triage or clinical-record claims.
