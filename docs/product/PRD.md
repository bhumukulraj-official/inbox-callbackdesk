# Product requirements — CallbackDesk

Status: proposed for client confirmation. Budget envelope: ₹35,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Clinics miss calls while the doctor is in a consult, and the caller never gets a booking link. The pilot must create a traceable path from a missed call to an approved WhatsApp message, a conflict-free appointment and a front-desk export.

## Users and intended result

- **Clinic owner/operator:** Clinic, Salon, Dental Chain; configures clinic/hours/slots, approves messages, reviews leads and exports appointments.
- **Visitor:** uses a signed booking link to pick a slot and confirm their own appointment.
- **Worker/service:** verifies events and sends operator-approved messages; cannot approve its own sends.
- **Public/anonymous:** no access to leads, configuration or other appointments. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Create a lead from one approved missed-call provider webhook or, if access is denied, an approved call-log import; deduplicate by source event ID.
2. **F2:** Render the approved WhatsApp booking-link message, require operator approval and send through the approved provider sandbox/live path with visible delivery/failure state.
3. **F3:** Let the visitor pick a current, future, capacity-available slot using a signed single-lead token.
4. **F4:** Save one appointment transactionally, show on-screen confirmation and support the approved operator cancellation rule.
5. **F5:** Export appointments for the front desk as CSV/ICS with masked contact by default.

## Main user journey

The operator configures clinic hours and slot rules, then a missed-call event/import creates a lead. The operator reviews the exact WhatsApp message and approves it; the worker sends it and shows provider status. The visitor opens the signed link, chooses an available slot and confirms the appointment. The operator sees the appointment and exports the day's schedule. Duplicate call events do not create duplicate leads, one slot cannot be booked twice, and a failed send remains visible for retry. The pilot does not place calls, record audio, diagnose or triage emergencies.

Domain lifecycle proposal: `missed → message_approved → message_sent → slot_picked → booked → exported`.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized provider and appointment evidence in the handover checklist.
- Prove duplicate provider events, provider failure/timeout, expired token, concurrent last-slot requests, failed export and permission failures before go-live.
- Prove one clinic's operator cannot access another clinic's records and a visitor cannot access another lead or appointment.
- No unsupported claims of reduced no-shows, clinical outcomes, call answering or WhatsApp delivery guarantees. Agree numeric targets using real approved clinic fixtures before acceptance.

## Dependencies and launch constraints

- The client supplies provider access/approvals, template/language, clinic hours/slots, time zone, consent wording, test contacts and acceptance owner (`PILOT_SPEC.md` §3).
- If provider access is denied, the approved fallback may use call-log import for intake. Any change to the WhatsApp send commitment requires written re-scope; simulated success is not acceptance evidence.
- No voice agent, call recording, diagnosis, emergency triage, clinical records or multi-branch rollout.

## Non-functional baseline

Use HTTPS, server-side secrets, secure operator sessions, signed visitor tokens, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable booking screens. Baseline workload is one clinic, one number/source and one booking page, not a multi-branch SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. CD-01 through CD-04, CD-06 and CD-07 are unresolved build/acceptance blockers; CD-08 is a commercial gate. CD-05 records the resolved decision to include real intake, approved send and appointment export at ₹35,000.
