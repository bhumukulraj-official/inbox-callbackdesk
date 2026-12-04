# 63 — Supply Chain, Dependency & License Audit · CallbackDesk

**Stage:** Review
**Mode:** Plan then Agent (writes `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md` & updates `PROGRESS.md` only)  ·  **Fresh chat:** no
**Run after:** `62-independent-review.md`
**Attach / @-reference:** `package.json`, `package-lock.json`, `.github/workflows/*`, `docs/handover/HANDOVER.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S2`, `§S8`, `§S13`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** `package.json` & `.github/workflows/ci.yml`
**Gate:** none
**Human inputs needed:** Client/studio IP counsel decision if any transitive copyleft/restrictive license exists
**Produces:** `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer auditing CallbackDesk's third-party dependencies, lockfile integrity, CI pinning, and client-handover license compatibility.

## Context
- `docs/handover/HANDOVER.md` requires transferring real source, lockfile, and dependency notices to the clinic buyer (`CD-08`).
- `02-STANDARDS.md §S2`:
  - Every dependency in `package.json`/`package-lock.json` must be verified against npm (exists, package age ≥ 30 days, reputable maintainer, zero `high`/`critical` vulnerabilities in `npm audit`).
  - Every direct & transitive license must permit commercial handover/IP transfer to the client (flag GPL, AGPL, SSPL, Commons Clause, or unknown/missing licenses as findings!).
  - Lockfile must install deterministically (`npm ci`), and every third-party GitHub Action in `.github/workflows/` must be pinned by full 40-char commit SHA with minimal `permissions`.

## Task
1. Inspect `package.json`, `package-lock.json`, and run dependency/license verification commands (`npm audit --json`, license inspection across `node_modules` or lockfile metadata, `npm ci --dry-run` / `npm ls`).
2. Audit every direct dependency for npm existence, age (flag < 30 days), maintainer history, and lifecycle scripts (`postinstall`, `preinstall` — inspect any native binaries like Argon2/Prisma).
3. Classify every direct & transitive license; flag any copyleft (`GPL-*`, `AGPL-*`, `LGPL-*` static link risk), source-available (`SSPL`, `BSL`), or `UNLICENSED`/`UNKNOWN` dependency as a formal finding.
4. Audit `.github/workflows/*.yml` confirming zero unpinned tag references (`@v4`, `@main`), zero remote `curl | sh` scripts, and least-privilege `permissions`.
5. Write `ai-prompts/_state/SUPPLY-CHAIN-AUDIT.md` (inputs for `72` handover dependency notices). Do NOT upgrade packages here — route required upgrades to `93-dependency-update.md`.

## Process
1. **Explore (read-only):** read `package.json`, `package-lock.json`, and `.github/workflows/*`.
2. **Audit commands:** run `npm audit`, lockfile verification, license check, and lifecycle script check.
3. **Write `SUPPLY-CHAIN-AUDIT.md`:** include full direct dependency table (name, version, license, age/status, audit status) + flagged transitive licenses/CVEs + CI action SHA audit.
4. **Update `PROGRESS.md`:** record pass or blocker findings.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S2`.
- Do not install unapproved packages just to audit licenses (use `node` script reading `package-lock.json` / `node_modules/*/package.json` or built-in `npm` queries).
- Do not modify `package.json` or `package-lock.json` here; route updates to `93-dependency-update.md`.

## Acceptance (done means)
- [ ] Every direct & transitive dependency license classified; zero unflagged GPL/AGPL/unknown handover blockers
- [ ] `npm audit --audit-level=high` output and lifecycle-script check recorded in `SUPPLY-CHAIN-AUDIT.md`
- [ ] Every GitHub Action verified pinned by 40-char commit SHA with least-privilege permissions
- [ ] Zero code/dependency files edited; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If `package-lock.json` is out of sync with `package.json` or an online npm metadata lookup is unreachable, stop and report exact sync/network errors honestly.

## Output contract
Finish with a **verification report**: (1) audit file written, (2) exact commands & outputs (`npm audit`, `npm ls`, license check), (3) direct dependency & license summary, (4) new dependencies (`none`), (5) CVE/license/pinning findings, (6) items requiring `93-dependency-update.md` or legal review, (7) **human review focus**: any copyleft/unknown licenses or native install scripts. Propose Conventional Commit (`docs(audit): record supply-chain and license audit`) and PR summary.

## Stop and ask if
- Any dependency has a critical/high CVE, restrictive handover license, or suspicious `postinstall` script.
- `package-lock.json` fails `npm ci` determinism.
