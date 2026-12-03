# Request — CallbackDesk

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `inbox-callbackdesk`
- Source pack: `nestlancer-documentation/projects/02-voicedesk`
- Request category: `webDevelopment`
- Intended buyer: Clinic, Salon, Dental Chain

## Title
CallbackDesk - Missed-Call Booking for Clinics

## What was asked
Clinics miss calls while the doctor is in a consult, and the caller never gets a booking link. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
one approved missed-call source creates a lead; the operator approves a real WhatsApp booking-link send; the visitor books a conflict-free slot and the clinic exports the appointment.

## Requirements
- **F1:** Create leads from one approved missed-call provider webhook or approved call-log import, with idempotent source event IDs.
- **F2:** Render and operator-approve the WhatsApp booking-link message; send through the approved provider sandbox/live path and record delivery/failure.
- **F3:** Let visitors pick a future, capacity-available slot using a signed single-lead token.
- **F4:** Save one appointment transactionally, show confirmation and support the approved cancellation rule.
- **F5:** Export appointments to CSV/ICS for the front desk with masked contact by default.

## Budget the request would carry
- Proposed: ₹35,000
- Same amount in paise for `POST /requests`: 3500000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
