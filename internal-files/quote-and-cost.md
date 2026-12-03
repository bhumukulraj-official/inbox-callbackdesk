# Cost — CallbackDesk

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹35,000
- Total in paise for payment APIs: 3500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹7,000 | 700000 |
| Implement the approved pilot workflow | ₹19,250 | 1925000 |
| Acceptance tests and defect corrections | ₹5,250 | 525000 |
| Deployment instructions and handover | ₹3,500 | 350000 |
| **Total** | **₹35,000** | **3500000** |

## Payment schedule
- Advance, on accepted quote: ₹17,500 (1750000 paise)
- Final, on the agreed review gate: ₹17,500 (1750000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Voice agent, call recording, live call answering, emergency handling, diagnosis/triage, clinical records and multiple branches. WhatsApp sending is included only through the approved provider path. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| CD-01 telephony provider/webhook or approved call-log import | Client owner + provider | Open — blocker | M1; blocks real intake |
| CD-02 WhatsApp provider, number, template and sandbox/live approval | Client owner + provider | Open — blocker | M1; blocks approved send |
| CD-03 clinic hours, slot duration/capacity, time zone and cancellation rule | Client owner | Open — blocker | M1; blocks booking |
| CD-04 consent wording, test contacts and export phone-number rule | Client owner | Open — blocker | M1/M2; blocks send/export privacy acceptance |
| CD-06 provider-denied fallback and any send re-scope | Studio lead + Client owner | Open — blocker | Before build; no simulated acceptance |
| CD-07 named acceptance signatory and representative call/slot fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| CD-05 real intake, approved send and appointment export included at ₹35,000 | Studio lead + Client owner | Resolved for this pilot | Added to PRD/SCOPE; voice agent/recording remain excluded |
| CD-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
