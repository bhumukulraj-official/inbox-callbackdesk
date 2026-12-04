# 57 — Performance & Query Plan Smoke Checks · CallbackDesk

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `56-accessibility-and-responsive-checks.md`
**Attach / @-reference:** `docs/product/PRD.md`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TEST_EVIDENCE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md` (`§S6`, `§S12`), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Schema indexes (`14`) & route handlers (`20`–`24`, `35`)
**Gate:** none
**Human inputs needed:** Staging/local production-build test environment (synthetic pilot-sized seed)
**Produces:** `EXPLAIN` query plan verification script/output, pilot-scale load smoke & mobile web-vitals report, updated `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior performance/database engineer verifying CallbackDesk meets single-clinic pilot performance defaults (`02-STANDARDS.md §S12`).

## Context
- `docs/product/PRD.md` states: *"Baseline workload is one clinic, one number/source and one booking page, not a multi-branch SaaS. Availability, response-time and recovery SLAs are not sold at this price."*
- `02-STANDARDS.md §S12` baseline defaults (do NOT build enterprise caching/sharding excluded by `SCOPE.md`):
  - Single-clinic pilot scale load smoke (e.g., ~500 synthetic `MissedCall` rows, ~200 `Slot` rows, ~200 `Appointment` rows, bounded 10–20 concurrent visitor slot reads + booking requests).
  - API p95 < 500 ms at pilot scale; no N+1 queries; PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` confirms index scans on hot lookups (clinic leads list, future available slots, export date range, worker due-job query).
  - Public booking & operator screens on throttled mobile profile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.

## Task
1. Seed a disposable test PostgreSQL DB with synthetic pilot-scale data (1 clinic, ~500 leads, ~200 slots, ~200 appointments — zero real PII).
2. Run PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` on the 4 core queries (leads list, available future slots, appointment export range, worker due `OutboundMessage` claim) and confirm index usage and absence of N+1 query loops across route logs.
3. Run a small single-clinic load smoke script against `npm run build && npm run start` measuring p50/p95 latency on lead list, visitor slot lookup, and booking confirmation (checking zero 5xx errors).
4. Measure mobile web vitals (LCP, CLS, INP/TBT proxy via Playwright/Chromium CPU+network throttling) on the visitor booking page and record all numbers and commands in `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** inspect `14` indexes, `20`–`24` queries, `35` worker claim query, and `02-STANDARDS.md §S12`.
2. **Plan:** state the 4 `EXPLAIN` queries, single-clinic smoke load parameters, and mobile vitals measurement steps in ≤ 6 bullets.
3. **Measure:** run `EXPLAIN`, N+1 query-count check, pilot load smoke, and throttled mobile vitals on production Next.js build.
4. **Fix only verified bottlenecks:** add missing index (forward migration) or eliminate N+1 query if found; do NOT add Redis/CDNs/premature optimization (`SCOPE.md`).
5. **Record evidence:** append exact commands, p95 latencies, `EXPLAIN` summaries, and LCP/INP/CLS numbers to `docs/engineering/TEST_EVIDENCE.md`.

## Constraints
- Follow `AGENTS.md` and `02-STANDARDS.md §S6/S12`.
- Do not build: Redis caches, read replicas, CDN edges, or multi-clinic load infrastructure (`SCOPE.md`).
- Never install heavy benchmarking binaries without asking; prefer small Node/Playwright scripts using existing tooling.

## Acceptance (done means)
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` confirms index scans and zero N+1 loops on core lead, slot, export, and worker queries
- [ ] Single-clinic pilot load smoke passes with API p95 < 500 ms and zero 5xx failures
- [ ] Throttled mobile booking flow meets LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 (or real numbers documented truthfully)
- [ ] Evidence recorded in `docs/engineering/TEST_EVIDENCE.md`; format, lint, typecheck, `npm audit`, and `PROGRESS.md` updated

## Failure budget
If `EXPLAIN` shows a sequential scan or p95 > 500 ms that a single index/query refactor doesn't solve in 3 attempts, stop and report exact query plans and hardware constraints.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, `EXPLAIN` results, p95 latencies, and LCP/INP/CLS numbers, (3) case IDs/standards covered (`§S6` indexes/N+1, `§S12` pilot perf), (4) new dependencies (`none`), (5) bottlenecks fixed (if any), (6) open questions, (7) **human review focus**: query plans, absence of premature caching infrastructure, mobile vitals numbers. Propose Conventional Commit (`perf(db): verify query plans and single-clinic pilot smoke performance`) and PR summary.

## Stop and ask if
- An index fix requires altering applied migrations (create forward migration only).
- A performance target requires hosting tier changes (`DEPLOYMENT.md`).
