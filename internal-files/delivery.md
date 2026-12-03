# Delivery — CallbackDesk

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed CallbackDesk pilot for Clinic, Salon, Dental Chain

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- The preview simulates a missed call. It does not place calls, record audio, or send WhatsApp.
- No diagnosis or emergency triage.
- One slot cannot be booked twice.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/inbox-callbackdesk-req.json` — create, attach the brief, submit
- `quotes/inbox-callbackdesk-quote.json` — create and send the quote from the line items above
- `projects/inbox-callbackdesk-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
