# Agent Rules — CallbackDesk

Save this file into the built repository as `AGENTS.md` during `12-scaffold.md`.

## Product & Stack
- **Product:** CallbackDesk — bounded pilot for one clinic/salon/dental practice: missed-call lead intake → operator-approved WhatsApp booking link → visitor slot booking via signed single-lead token → CSV/ICS appointment export.
- **Stack:** One Next.js (TypeScript) full-stack app + server-side domain modules + PostgreSQL (ORM pinned in `ai-prompts/_state/PLAN.md`) + bounded worker (`npm run worker`).

## Doc Map
- Business & feature specs, roles, states, open decisions (`CD-01`–`CD-08`): `docs/product/PILOT_SPEC.md`
- Scope fence & excluded work: `docs/product/SCOPE.md`
- Architecture, conceptual entities, security model & ADRs: `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`
- Provider boundaries: `docs/architecture/INTEGRATION_CONTRACT_TELEPHONY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`
- Acceptance cases & release gate: `docs/engineering/TESTING_STRATEGY.md`
- Ops, env vars & runbook: `docs/operations/DEPLOYMENT.md`
- Standards checklist & state ledger: `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/*`

## Commands (Pinned in `12-scaffold.md`)
- Install (CI): `npm ci`
- Format check: `[FILL AFTER 12-scaffold]`
- Lint: `[FILL AFTER 12-scaffold]`
- Typecheck: `[FILL AFTER 12-scaffold]`
- Unit / Integration / E2E tests: `[FILL AFTER 12-scaffold]`
- Dependency audit: `npm audit --audit-level=high`
- Build & Worker: `npm run build`, `npm run start`, `npm run worker`

## Do-Not-Build Fence (`docs/product/SCOPE.md`)
Never build: voice agents, call recording, live call answering, emergency triage, medical diagnosis, clinical records, multi-branch/enterprise multi-tenant signup UI, inbound WhatsApp bots, bulk marketing campaigns, native mobile apps, payment checkout, or simulated provider acceptance.

## Privacy & Security Non-Negotiables
- Enforce `businessId` clinic ownership and role checks server-side on every query and mutation (`02-STANDARDS.md §S1`).
- Worker **cannot** approve WhatsApp sends (`missed → message_approved` requires human operator); never show `message_sent` without provider acceptance.
- Verify telephony & WhatsApp webhooks over the **raw unparsed body** with constant-time comparison and atomic event deduplication (`ADR-004`).
- Booking tokens are short-lived, cryptographically signed, single-lead, clinic-scoped, and stored hashed (`bookingTokenHash`). Sequential IDs never grant access.
- Exports mask caller/patient phone numbers by default (`CD-04`). Never log raw tokens, secrets, phone numbers, or full WhatsApp payloads. Use synthetic fixtures only.

## Style, Comments & Change Discipline
- Mirror the nearest existing module first, then `20-feature-F1.md` (golden example).
- Use domain names (`MissedCall`, `MessagePreview`, `OutboundMessage`, `Slot`, `Appointment`, `ExportBatch`, `AuditEntry`, `businessId`), never `data`, `item`, `manager`, `helper`, `utils`.
- Small plain functions and plain types; no single-use abstractions, factories, `any`, unannotated casts, or non-null assertions.
- Comment only the non-obvious *why* (e.g., `// CD-F4: lock slot row inside booking tx`). Never narrate obvious code, add docstrings everywhere, banners, TODOs without owner/ID, emojis, commented-out code, or AI mentions.
- Small focused diffs; no drive-by refactors. Never add dependencies outside `ai-prompts/_state/PLAN.md` without asking (name, registry link, age, license, reason). Never read or print `.env*` or secrets.
- Protected files (change only when the prompt's *Produces* lists them): `AGENTS.md`, `.cursor/rules/*`, `.github/workflows/*`, `Dockerfile*`, `package.json` lifecycle scripts, lockfile, lint/TS config, `.env*`, applied migrations, existing tests (add only).

## Tests & Verification
- Test names embed case IDs and behaviour (e.g., `CD-F3-F: rejects expired booking token without exposing slots`).
- Real PostgreSQL for integration tests; fake only provider HTTP/clock/randomness boundaries. Never skip (`skip`/`only`), weaken, or delete tests.
- Done = `02-STANDARDS.md §S9`: green format, lint, typecheck, tests, audit, clean diff review, and `ai-prompts/_state/PROGRESS.md` updated.
- Escalate immediately (do not guess) on open `CD-*` gates, doc conflicts, missing sandbox credentials, scope creep, or real personal data.
