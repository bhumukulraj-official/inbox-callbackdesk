# CallbackDesk — Build Progress Ledger

Update this file at the end of every stage prompt. Do not mark any prompt `DONE` or any case `PASS` without recorded verification output.

## Stage Prompts

| Prompt | Stage | Status | Notes / Commit |
|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | `NOT STARTED` | |
| `11-plan.md` | Start | `NOT STARTED` | |
| `12-scaffold.md` | Start | `NOT STARTED` | |
| `13-ci-guardrails.md` | Start | `NOT STARTED` | |
| `14-data-model.md` | Start | `NOT STARTED` | |
| `15-auth-permissions.md` | Start | `NOT STARTED` | |
| `16-cross-cutting-foundations.md` | Start | `NOT STARTED` | Run BEFORE `20+` |
| `20-feature-F1.md` | Build | `NOT STARTED` | Golden example |
| `21-feature-F2.md` | Build | `NOT STARTED` | |
| `22-feature-F3.md` | Build | `NOT STARTED` | |
| `23-feature-F4.md` | Build | `NOT STARTED` | |
| `24-feature-F5.md` | Build | `NOT STARTED` | |
| `30-integration-telephony.md` | Build | `NOT STARTED` | |
| `31-integration-whatsapp.md` | Build | `NOT STARTED` | |
| `33-files-and-storage.md` | Build | `NOT STARTED` | |
| `35-background-work.md` | Build | `NOT STARTED` | |
| `38-ui-states-and-a11y.md` | Build | `NOT STARTED` | |
| `39-privacy-consent-retention.md` | Build | `NOT STARTED` | |
| `50-unit-test-gap-pass.md` | Test | `NOT STARTED` | |
| `51-integration-tests.md` | Test | `NOT STARTED` | |
| `52-e2e-acceptance.md` | Test | `NOT STARTED` | |
| `53-negative-security-privacy-tests.md` | Test | `NOT STARTED` | Fresh chat |
| `54-concurrency-idempotency-resilience.md` | Test | `NOT STARTED` | |
| `55-test-evidence-register.md` | Test | `NOT STARTED` | |
| `56-accessibility-and-responsive-checks.md` | Test | `NOT STARTED` | |
| `57-performance-smoke.md` | Test | `NOT STARTED` | |
| `60-self-review-and-human-pass.md` | Review | `NOT STARTED` | |
| `61-security-review.md` | Review | `NOT STARTED` | |
| `62-independent-review.md` | Review | `NOT STARTED` | Fresh chat, read-only |
| `63-supply-chain-and-license-audit.md` | Review | `NOT STARTED` | |
| `70-deployment-staging.md` | Ship | `NOT STARTED` | |
| `71-backup-restore-runbook.md` | Ship | `NOT STARTED` | |
| `72-handover-docs.md` | Ship | `NOT STARTED` | |
| `73-release-gate-audit.md` | Ship | `NOT STARTED` | |

## Acceptance Cases & Strategy Checks (`docs/engineering/TESTING_STRATEGY.md`)

| Case / Check ID | Owning Prompt(s) | Proof Level | Status |
|---|---|---|---|
| `CD-F1-P` | `20`, `30`, `33` (`50`, `51`, `52`, `55`) | Unit + Integration + E2E | `NOT RUN` |
| `CD-F1-F` | `20`, `30`, `33` (`50`, `51`, `53`, `54`, `55`) | Unit + Integration + Negative | `NOT RUN` |
| `CD-F2-P` | `21`, `31`, `35` (`50`, `51`, `52`, `55`) | Unit + Integration + E2E | `NOT RUN` |
| `CD-F2-F` | `21`, `31`, `35`, `39` (`50`, `51`, `53`, `54`, `55`) | Unit + Integration + Negative + Concurrency | `NOT RUN` |
| `CD-F3-P` | `22`, `38` (`50`, `51`, `52`, `54`, `55`) | Unit + Integration + E2E + Concurrency | `NOT RUN` |
| `CD-F3-F` | `22`, `15` (`50`, `51`, `53`, `55`) | Unit + Integration + Negative | `NOT RUN` |
| `CD-F4-P` | `23`, `38` (`50`, `51`, `52`, `55`) | Unit + Integration + E2E | `NOT RUN` |
| `CD-F4-F` | `23` (`50`, `51`, `53`, `54`, `55`) | Unit + Integration + Negative + Concurrency | `NOT RUN` |
| `CD-F5-P` | `24`, `33` (`50`, `51`, `52`, `55`) | Unit + Integration + E2E | `NOT RUN` |
| `CD-F5-F` | `24`, `33` (`50`, `51`, `53`, `55`) | Unit + Integration + Negative | `NOT RUN` |
| State transitions & failure branches | `14`, `20`–`24`, `35` (`50`, `51`, `54`, `55`) | Unit + Integration | `NOT RUN` |
| Security, log redaction & cross-clinic isolation | `15`, `16`, `20`–`24`, `30`, `31`, `39` (`53`, `61`, `62`, `55`) | Integration + Negative + Review | `NOT RUN` |
| Accessibility & 320px/200% responsive pass | `38` (`56`, `55`) | Automated axe + Manual | `NOT RUN` |
| Staging smoke, backup restore & sandbox/live evidence | `70`, `71` (`55`, `57`, `73`) | Staging / Ops | `NOT RUN` |

## Decisions & Deviations

*(Empty — append approved assumptions, change requests, and ADR deviations here as stages run.)*
