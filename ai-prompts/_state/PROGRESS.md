# PROGRESS — EventLoom

Build agents update this file at the end of every stage. Status values: prompts `NOT STARTED | IN PROGRESS | DONE | BLOCKED`; cases `NOT RUN | PASS | FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | runs before any 20+ |
| 20-feature-F1 | Build | NOT STARTED | | golden example |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-payment-provider | Build | NOT STARTED | | needs EL-01 |
| 32-payments | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | needs EL-06 |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | needs EL-06 |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | fresh chat, read-only |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |
| 90-bugfix | Utility | NOT STARTED | | as needed |
| 91-change-request | Utility | NOT STARTED | | as needed |
| 92-resume-context | Utility | NOT STARTED | | as needed |
| 93-dependency-update | Utility | NOT STARTED | | as needed |

Skipped: 34-llm-features (no LLM), 36-realtime-or-live-updates (no realtime).

## Acceptance cases

| Case | Meaning | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| EL-F1-P | valid event published with capacity, price, sales window, public fields | 20 | unit, integration, e2e (52 J1) | NOT RUN |
| EL-F1-F | invalid capacity/price/date stays unpublished; buyer/entrance/anonymous cannot edit; cross-organizer denied | 20 (+15, 53) | unit, integration | NOT RUN |
| EL-F2-P | checkout gives timed reservation, correct amount/currency, capacity hold | 21 (+30, 32) | unit, integration, e2e (52 J1) | NOT RUN |
| EL-F2-F | sold-out/closed/outage/race: no valid ticket, retry/sold-out state; buyer cannot set amount | 21 (+32, 54) | integration, e2e (52 J2) | NOT RUN |
| EL-F3-P | valid sandbox callback issues one unique signed QR ticket, minimal PII | 22 (+30) | unit, integration, e2e (52 J1) | NOT RUN |
| EL-F3-F | bad signature, mismatch, duplicate reference, expired reservation: no ticket, no false paid; buyer/entrance cannot mark paid | 22 (+30, 53, 54) | unit, integration, e2e (52 J2) | NOT RUN |
| EL-F4-P | first valid scan records one check-in with operator/time; organizer exports approved fields | 23 (+33) | integration, e2e (52 J1) | NOT RUN |
| EL-F4-F | duplicate/invalid/refunded/cancelled rejected, first check-in unchanged; disconnected not confirmed; entrance cannot export unless granted; anonymous/cross-event denied | 23 (+53) | integration, e2e (52 J3) | NOT RUN |
| EL-X1 | every legal and illegal state transition incl. expiry, release, refund/cancel, duplicate scan | 20–23, 50 | unit (+property) | NOT RUN |
| EL-X2 | concurrent last-seat checkout: no oversell; expired holds release | 21, 35, 54 | integration | NOT RUN |
| EL-X3 | replayed callbacks, ticket and export retries: one payment, one ticket, one check-in, no duplicate export side effect | 22, 23, 54 | integration | NOT RUN |
| EL-X4 | QR tamper, cross-event QR, copied QR, refund after issue, check-in after cancel | 22, 23, 53 | unit, integration | NOT RUN |
| EL-X5 | buyer sees own ticket only; entrance check-in only; public published fields only; worker cannot approve refunds | 15, 53 | integration | NOT RUN |
| EL-X6 | no unnecessary PII/provider secrets in QR, logs, exports; formula escaping; retention verified | 16, 23, 33, 39, 53 | unit, integration | NOT RUN |
| EL-X7 | staging smoke, backup restore, representative event/checkout/payment/ticket/check-in/export recorded before M3 | 70, 71, 55 | manual, recorded | NOT RUN |
| EL-X8 | release gate: no unresolved critical/high security, oversell, unpaid-ticket, duplicate-check-in or data-loss defect; organizer approves rules | 73 (+55, 61, 62) | review | NOT RUN |

## Gates

| Gate | Evidence needed | Status |
|---|---|---|
| M1 | F1 inputs, sample data, access/permissions, provider sandbox success | PENDING |
| M2 | F1–F4 and failure handling demonstrated on staging | PENDING |
| M3 | acceptance tests, repo/export, deployment instructions, restore evidence, named signatory | PENDING |

## Decisions and deviations

(empty — list each approved decision or ADR here with date, ID and owner)
