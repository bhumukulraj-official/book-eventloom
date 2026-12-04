# 35 — Background worker: expiry, issuing, retention · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22`; `23` and `33` for the retention function. The schema has reservation expiry and release fields.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Deployment shape), `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (Retry), `docs/operations/DEPLOYMENT.md` (Monitoring), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S5, §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F3 payment processor and its tests.
**Gate:** EL-02 (expiry and release behaviour), EL-05 (late payment path), EL-06 (retention schedule). Queue technology comes from `PLAN.md` (default: DB-backed polling, no broker).
**Human inputs needed:** none.
**Produces:** worker entry (`npm run worker`), job claiming, expiry sweeper, payment-event processor loop, retry/back-off, review-state handoff, retention runner, worker heartbeat for health, graceful shutdown, tests. No protected files besides the `worker` script in `package.json` if not already present.

## Role
You are a senior backend engineer building a small, crash-safe worker that releases seats and issues tickets without ever doing either twice.

## Context
- One bounded worker for reservation expiry, verified ticket issuance and provider events (`ADR-001`). Reservation expiry and provider processing are queued and retryable; event setup and check-in are synchronous (`ARCHITECTURE.md`).
- Expiry: `reserved` or `payment_pending` reservations past `expiresAt` release their hold explicitly (`ADR-002`), under EL-02. A verified payment arriving before expiry wins; after expiry it goes to review (see `32`).
- Provider processing: claims unprocessed `ProviderEvent` rows; idempotent; transient failures retry with exponential back-off, jitter and a cap; permanent failures stop for organizer review (`INTEGRATION_CONTRACT.md` Retry).
- Worker is a service principal: it verifies, issues and expires; it cannot approve refunds or override capacity (`PILOT_SPEC.md §2`).
- Monitoring: expired holds, callback failures, worker backlog age, export failures. Alerts carry no payloads (`DEPLOYMENT.md`).
- Cases: EL-X2 (expired holds release), EL-X3 (replay), EL-X1 (expiry and release transitions), EL-X6 (retention deletion).

## Task
1. Job claiming that is safe with two worker processes (row lock with skip-locked or equivalent), with visibility timeout so a crashed worker's job is retried.
2. Expiry sweeper using the injected clock: releases holds, writes audit entries, never touches a reservation already `paid` or `issued`.
3. Provider-event processor loop calling the F3 processor; retry state, attempt count, next-attempt time, terminal review state.
4. Retention runner calling the export purge from `33` and the buyer-contact retention function from `39` when it exists; reads schedule from config.
5. Heartbeat and backlog age exposed for `/health/ready`; graceful shutdown completes or releases the claimed job.

## Process
1. **Explore (read-only):** read the attached docs and the F3 code; find the clock, transaction helper and health endpoint.
2. **Plan:** at most 6 bullets (claiming approach, retry policy, expiry races, risks). Ask if EL-02 lacks the expiry rule.
3. **Tests first:** failing integration tests on real PostgreSQL with a fixed clock: `EL-X2 expired hold releases capacity and a new checkout can take the seat`, `an issued ticket's reservation is never released by the sweeper`, `EL-X3 two workers processing the same provider event issue one ticket`, crash mid-job is retried after the visibility timeout, back-off grows and caps, a permanent failure lands in review, shutdown releases the claim. Show failures first.
4. **Implement:** minimal code passing the tests.
5. **Verify:** format, lint, typecheck, tests, audit; run the worker locally against the test database.
6. **Self-review the diff:** remove unneeded config; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions per job type, domain names (`expireHolds`, `processProviderEvent`), no job framework unless the plan names one.
- Standards for this stage: `§S5` (stateless process, graceful shutdown, timeouts, back-off with jitter and cap, never false success, alerts without payloads), `§S6` (transactions, unique constraints, idempotency), `§S1` Logging and Access control (service principal, no payloads), `§S3` Retention.
- Do not build: a message broker, Redis, cron daemons inside the web app, scheduled emails, per-job dashboards, multi-queue priority.
- No new dependencies unless `_state/PLAN.md` names one.
- Never edit, skip, delete or loosen an existing test.
- Tests must not use `sleep`; drive time through the injected clock.
- Protected file: `package.json` scripts only if `worker` is missing; say so in the report.

## Acceptance (done means)
- [ ] EL-X2: expired holds release; a new buyer can then reserve the seat
- [ ] EL-X3: two workers and repeated events yield one ticket
- [ ] EL-X1: expiry and release transitions covered, `paid` and `issued` never released
- [ ] Crash recovery, back-off cap and terminal review state proven
- [ ] Heartbeat and backlog age appear in the readiness output
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S5 graceful shutdown and retries, S6 idempotency
- [ ] Diff contains only this stage's work; no payloads in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or add `sleep` to pass.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none unless planned), (5) assumptions, (6) open questions, (7) human review focus: claiming SQL, sweeper conditions, retry settings. Propose a Conventional Commit (for example `feat(worker): expire holds and process provider events safely`) and a PR description with the AI tool and model.

## Stop and ask if
EL-02 lacks an expiry rule; the host cannot run a second long-lived process (the docs require one worker); a requirement would add a broker or external scheduler.
