# Handover — CallbackDesk

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹35,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for real intake, approved send, booking, confirmation and export |
| Live/staging application and worker | Not deployed | HTTPS URL, worker status, access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Telephony/WhatsApp providers | Not configured | Client-owned accounts, approved template/scopes, sandbox/live evidence and rotated secrets |
| Private export storage | Not configured | CSV/ICS samples, access policy and retention |
| Operational transfer | Not performed | Commands, queue/schedule, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named clinic signatory and approval date |

## Product-specific artifacts to verify

- Verified missed-call webhook or approved call-log import, including duplicate-event/lead evidence and sanitized rejection evidence.
- Rendered WhatsApp booking-link message with operator approval, provider message ID and delivery/failure status; retry evidence must show no duplicate send.
- Public signed booking-link behavior: no slots, invalid/expired token and unauthorized booking are denied; concurrent slot selection cannot double-book.
- Appointment confirmation and front-desk CSV/ICS export with approved fields, phone-number rule and export audit.
- Provider-denied fallback decision and, if used, the client-approved import fixture. No simulated send or simulated success is acceptable.

## Open integration/compliance gates

- CD-01: telephony provider/webhook signature or approved call-log import — Client owner + provider — **Open — blocker**.
- CD-02: WhatsApp provider, number, template/language and sandbox/live approval — Client owner + provider — **Open — blocker**.
- CD-03: clinic hours, slot duration/capacity, time zone and cancellation/reschedule rule — Client owner — **Open — blocker**.
- CD-04: consent wording, test contacts and export phone-number rule — Client owner — **Open — blocker**.
- CD-05: real intake, approved send and appointment export included — Studio lead + Client owner — **Resolved for this pilot**.
- CD-06: provider-denied fallback and any change to the send commitment — Studio lead + Client owner — **Open — blocker**.
- CD-07: named acceptance signatory and representative call/slot fixtures — Client owner — **Open — blocker**.
- CD-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, provider webhook configuration, synthetic fixtures, CSV/ICS samples and known limitations. Invite the client to its own hosting, telephony and WhatsApp accounts rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies intake, send/retry, booking and export. Confirm lead/call/consent export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, provider sandbox/live mode, event/message/appointment IDs, export checksum, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed CallbackDesk pilot for one clinic/salon/dental practice**. Do not call it built, provider-approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed caller/patient data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm providers/fallback, clinic slots, consent/export fields, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
