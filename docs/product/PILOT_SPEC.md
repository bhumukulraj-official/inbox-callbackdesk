# Pilot specification — CallbackDesk

Status: **Proposed for client confirmation**. Price: **₹35,000**. Buyer: Clinic, Salon, Dental Chain. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Clinics miss calls while staff are with patients, and the caller rarely receives a booking path. The buyer is the owner/manager of one clinic, salon or dental practice. The buyer pays the studio **₹35,000**; tax treatment is unconfirmed. The client pays telephony, WhatsApp, hosting and message fees directly.

### Current workflow and cost baseline

Today the front desk notices missed calls later, calls numbers back manually and records appointments in a diary, spreadsheet or practice system. Cost sits in staff call-back time, missed bookings and telephony without a traceable conversion path. Before M1, confirm missed-call volume, staff minutes per call-back, current booking/no-show baseline and provider fees; no revenue or no-show improvement is claimed.

### Jobs to be done

1. Create a lead from one approved missed-call source (provider webhook or, if access is denied, a client-approved call-log import).
2. Render the approved WhatsApp booking-link message and require operator approval before sending.
3. Send through the approved WhatsApp sandbox/live path and show delivery/failure state.
4. Let the visitor choose a conflict-free slot and save the appointment.
5. Export appointments for the front desk.

### Client-showable outcome

For one clinic, the client can trace a missed call to a lead, an operator-approved WhatsApp message with provider status, a visitor-selected appointment and a front-desk export. Duplicate call events do not create duplicate leads, one slot cannot be booked twice, and a failed send remains visible for retry.

### Constraints and assumptions

- One clinic, one approved number/source, one booking page, one WhatsApp template and one production environment. No voice agent, call recording, diagnosis, emergency triage, clinical records or multi-branch rollout.
- If provider access is denied, the pilot may use a documented call-log import for intake, but the WhatsApp send must use an approved sandbox/live path or be separately re-scoped/re-priced. Simulated success is not acceptance evidence.
- The client supplies clinic hours, slot rules, provider accounts/approvals, message template, consent wording, test contacts and the acceptance signatory.
- Success means F1–F5 pass, duplicate call/send events are idempotent, double booking is prevented, failed provider calls are visible, and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Clinic operator:** configures clinic/hours/slots, reviews leads, approves/retries messages, views appointments and exports the schedule.
- **Visitor:** uses only the public booking link for a valid lead/token; may view available slots and create/cancel only their own appointment within the approved rule.
- **Worker/service:** verifies provider events, creates leads, sends approved messages and records status. It cannot approve its own message or alter clinic configuration.
- **Anonymous/public:** may see only the booking page for a valid signed token; cannot list leads, other appointments or clinic configuration.

### F1 — Create a lead from an approved missed-call source

- **Actor:** provider webhook or operator-approved call-log import; worker creates the lead.
- **Input:** caller number, call timestamp, source/event ID, clinic/number mapping; for import, an approved CSV with the same fields.
- **Output:** `MissedCall` lead in `missed` state and a booking token/link.
- **Validation:** E.164-style phone normalization, required timestamp/source, clinic mapping and unique provider event ID. Imported files have type/size/row limits.
- **Empty state:** no calls shows an empty lead list and the approved connection/import instructions.
- **Error state:** invalid signature, malformed row, unknown clinic or duplicate event is rejected/deduplicated with sanitized evidence; a provider outage does not create fake leads.
- **Permission failure:** unsigned webhooks and cross-clinic event IDs are denied; only the operator can import.

### F2 — Approve and send the WhatsApp booking-link message

- **Actor:** clinic operator approves; worker sends.
- **Input:** lead, approved template/version, booking link, language and test/live mode.
- **Output:** `MessagePreview` followed by `OutboundMessage` with provider ID, status, attempts and sanitized error.
- **Validation:** only an approved template and a lead with valid consent/contact can be sent; the booking token must be unexpired and scoped to the lead.
- **Empty state:** no eligible lead shows no send action; the operator can still review the approved template.
- **Error state:** denied template, expired token, provider timeout/rate limit or invalid recipient leaves `send_failed`, preserves retry state and never shows “sent”.
- **Permission failure:** worker cannot approve; visitor cannot trigger a staff send; anonymous access to previews is denied.

### F3 — Visitor picks a conflict-free slot

- **Actor:** visitor with a valid booking token.
- **Input:** token and selected slot ID.
- **Output:** held/confirmed slot selection and the current appointment summary.
- **Validation:** slot belongs to the clinic, is in the future, has capacity and matches the token's lead; the slot is re-checked in a transaction at confirmation.
- **Empty state:** no open slots shows a truthful no-availability state and a clinic-approved contact path.
- **Error state:** expired token, stale slot or concurrent booking reloads availability and asks the visitor to choose again; no double booking.
- **Permission failure:** a token cannot access another lead, clinic or appointment; sequential IDs are not sufficient authorization.

### F4 — Save appointment and confirmation

- **Actor:** visitor confirms; worker saves and renders confirmation; operator can view/cancel under the approved rule.
- **Input:** selected slot, visitor contact already on the lead and confirmation action.
- **Output:** `Appointment` in `booked` state and on-screen confirmation text with clinic, time and reference.
- **Validation:** one active appointment per lead unless the clinic approves otherwise; slot capacity and token are revalidated transactionally.
- **Empty state:** no confirmed appointment shows no confirmation and no calendar/export row.
- **Error state:** save failure leaves the slot state consistent and shows a retryable message; a retry does not create two appointments.
- **Permission failure:** visitor cannot alter another appointment; operator cancellation requires a reason and is audited.

### F5 — Export appointments

- **Actor:** clinic operator.
- **Input:** date range and CSV/ICS export action.
- **Output:** appointment export with reference, date/time, clinician/resource if approved, masked contact and status.
- **Validation:** date range and export fields are checked; only the operator's clinic is included.
- **Empty state:** no appointments in range produces a true empty export state, not a fabricated row.
- **Error state:** export failure is visible and retryable and does not alter appointments.
- **Permission failure:** anonymous, visitor and cross-clinic export are denied; exports exclude full phone numbers unless explicitly approved.

### State and action rules

`missed → message_approved → message_sent → slot_picked → booked → exported`

- Verified call event/import creates `missed`; duplicate source event IDs do not create another lead.
- Operator approves the rendered template: `missed → message_approved`; provider acceptance moves to `message_sent`; provider failure moves to `send_failed` with retry to `message_approved`.
- Valid visitor slot selection: `message_sent → slot_picked`; a slot conflict returns the visitor to available-slot selection.
- Transactional appointment save: `slot_picked → booked`; cancellation follows the approved rule and releases capacity once.
- Successful export: `booked → exported`; failed export leaves the appointment `booked` and the export retryable.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| CD-01 | Telephony/missed-call provider, webhook/signature or approved call-log import format | Client owner + provider | **Open — blocker** | Blocks F1 and M1 |
| CD-02 | WhatsApp provider, business number, template/language, sandbox/live mode and approval | Client owner + provider | **Open — blocker** | Blocks F2 and M1 |
| CD-03 | Clinic hours, slot duration/capacity, time zone, cancellation/reschedule rule | Client owner | **Open — blocker** | Blocks F3/F4 |
| CD-04 | Consent wording, test contacts and whether full phone numbers may appear in exports | Client owner | **Open — blocker** | Blocks F2/F5 privacy acceptance |
| CD-05 | Real intake, approved send and appointment export are included at ₹35,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; voice agent/recording remain excluded |
| CD-06 | Provider-denied fallback: call-log import for intake and any change to the send commitment | Studio lead + Client owner | **Open — blocker** | Must be resolved before build; no simulated acceptance |
| CD-07 | Named acceptance signatory and representative call/slot fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| CD-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved provider, template, slot, consent and acceptance-owner items must be closed before a development prompt is treated as build-ready.
