# 33 — Files & Private Export Storage · CallbackDesk

**Stage:** Build (`FILE_UPLOAD = YES`: F1 call-log CSV import + F5 private CSV/ICS exports)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `31-integration-whatsapp.md` (and `20-feature-F1.md`, `24-feature-F5.md`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md` (`§2 F1`, `§2 F5`), `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S1` File handling, `§S3`, `§S6`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 CSV import & F5 export modules (`20`, `24`)
**Gate:** Private export storage location confirmed in `SPEC-LOCK.md` (`EXPORT_STORAGE_DIR`)
**Human inputs needed:** Staging filesystem/object-storage path confirmation (`DEPLOYMENT.md`)
**Produces:** Hardened CSV upload validator, private export file store (`EXPORT_STORAGE_DIR`) with path-traversal guard, checksum verification on download, authenticated download headers, file-security tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior security/backend engineer hardening CallbackDesk's CSV import intake and private CSV/ICS export storage per ASVS V5.

## Context
- `docs/product/PILOT_SPEC.md §2 F1` & `DEPLOYMENT.md`: operator call-log CSV import must enforce file type, byte size, and `CALL_LOG_IMPORT_MAX_ROWS`, and reject non-UTF-8/binary/malformed uploads (`CD-F1-F`).
- `docs/product/PILOT_SPEC.md §2 F5` & `02-STANDARDS.md §S1` (ASVS V5 File Handling): F5 CSV/ICS exports contain clinic scheduling data and must be stored in private `EXPORT_STORAGE_DIR` (never `public/`), using CSPRNG storage keys, strict `path.resolve` containment preventing `../` traversal, checksum validation on read, `X-Content-Type-Options: nosniff`, and `Content-Disposition: attachment` scoped strictly to authenticated clinic operators (`CD-F5-F`).

## Task
1. Harden F1 CSV upload boundary (`src/server/files/csv-upload.ts`):
   - Inspect raw bytes for valid UTF-8 and absence of NUL bytes/executable signatures (never trust filename extension or client `Content-Type` header alone).
   - Enforce max byte limit, `CALL_LOG_IMPORT_MAX_ROWS`, header allow-list, and bounded cell length; return structured line-level errors without storing failed temp files.
2. Harden F5 private export storage (`src/server/files/export-storage.ts`):
   - Write files into `EXPORT_STORAGE_DIR/<businessId>/<uuid>.<csv|ics>` using safe `path.resolve` containment checks throwing on any traversal attempt.
   - Verify SHA-256 `ExportBatch.checksum` on read; stream response with `Content-Type: text/csv; charset=utf-8` or `text/calendar; charset=utf-8`, `Content-Disposition: attachment; filename="callbackdesk-<batchId>.<ext>"`, `Cache-Control: private, no-store`, and `X-Content-Type-Options: nosniff`.
   - Enforce `requireOperator` + `businessId` check on every download (`403`/`404` for visitor, anonymous, or other clinic).
3. Write unit & integration tests proving traversal block, binary/PNG-renamed-to-CSV rejection, oversized row rejection, checksum mismatch detection, and private-download authorization (`CD-F1-F`, `CD-F5-P`, `CD-F5-F`).

## Process
1. **Explore (read-only):** inspect F1 CSV handler (`20`), F5 export service (`24`), and `02-STANDARDS.md §S1` File handling.
2. **Plan:** list byte/MIME validation rules, storage path normalization, and ASVS V5 tests in ≤ 6 bullets.
3. **Tests first:** write failing tests for binary masquerade upload (e.g. PNG/ELF bytes named `.csv`), >`CALL_LOG_IMPORT_MAX_ROWS` rejection, `../` storage key traversal rejection, tampered export file checksum mismatch, and cross-clinic/visitor download block.
4. **Implement:** wire hardened upload validator and private storage adapter cleanly into F1 and F5.
5. **Verify:** run format, lint, typecheck, F1/F5/file-security tests, and `npm audit`.
6. **Self-review:** confirm zero export files exist inside Next.js `public/` or build directories and `.gitignore`/`.cursorignore` exclude `exports/`.

## Constraints
- Follow `AGENTS.md` and F1 style.
- Standards: `02-STANDARDS.md §S1` (ASVS V5 File Handling: content inspection, rename on store, private storage, path traversal guard, zero execution), `§S3` (no lingering temp PII files).
- Do not build: patient document uploads, prescription/image uploads, or public unauthenticated download URLs (`SCOPE.md`).

## Acceptance (done means)
- [ ] Spoofed/binary `.csv`, oversized uploads, and >`CALL_LOG_IMPORT_MAX_ROWS` fail safely (`400`/`422`) with zero persisted leads (`CD-F1-F`)
- [ ] Export files written only inside private `EXPORT_STORAGE_DIR` with CSPRNG names; traversal attempts throw
- [ ] Export download verifies `businessId`, operator session, and SHA-256 checksum, and sets `nosniff` + `private, no-store` (`CD-F5-P`, `CD-F5-F`)
- [ ] Format, lint, typecheck, file-handling tests, and `npm audit` pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If Next.js file-stream download headers or multipart parsing limits fail after 3 attempts, stop and report exact request/response headers and runtime error.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands & outputs, (3) case IDs covered (`CD-F1-F`, `CD-F5-P`, `CD-F5-F`), (4) new dependencies (`none`), (5) assumptions made, (6) open questions, (7) **human review focus**: UTF-8/binary upload validation, `path.resolve` containment check, download auth & headers. Propose Conventional Commit (`feat(files): harden CSV upload validation and private export storage`) and PR summary.

## Stop and ask if
- Staging host uses read-only local disk requiring an S3-compatible object store change to `PLAN.md`.
- Any upload requirement expands beyond missed-call CSV imports (`SCOPE.md`).
