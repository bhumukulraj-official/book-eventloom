# 54 — Concurrency, idempotency and resilience tests · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35`, `51`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Capacity, payment and check-in checks), `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/adr/ADR-004-payment-qr.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (Idempotency, Failure, Retry), `01-AGENT-RULES.md`, `02-STANDARDS.md §S5, §S6, §S7`, `_state/PROGRESS.md`
**Anchor:** the `35` worker integration tests.
**Gate:** EL-02 (hold and expiry rules), EL-04 (duplicate-scan reply).
**Human inputs needed:** none
**Produces:** deterministic concurrency and replay tests and test helpers for parallel execution. Existing tests add-only.

## Role
You are a test engineer proving EventLoom never oversells, double-issues or double-checks-in under races, replays and provider trouble.

## Context
- The docs name these exact checks (`TESTING_STRATEGY.md`): concurrent checkout at the last capacity unit with no oversell; expired holds release under EL-02; replayed provider callbacks, ticket and export retries produce one payment, one ticket, one check-in and no duplicate export side effects; QR tampering, cross-event QR, copied QR, refund after issue, check-in after cancellation.
- Go/no-go: "Capacity allocation and webhook retries must not oversell or double-issue" (`SCOPE.md`).
- Provider outages leave visible unverified state and no ticket; bounded back-off; permanent failures go to review (`INTEGRATION_CONTRACT.md`).
- Reconnect: the entrance client must show "not confirmed" when the server did not answer; there is no offline queue (`ADR-004`).
- Time and IDs come from injected sources; no `sleep`.
- Cases: EL-X2, EL-X3, EL-X4, EL-F2-F, EL-F3-F, EL-F4-F.

## Task
Write deterministic tests, on real PostgreSQL with a fixed clock, for:
1. **Last seat:** N parallel checkout starts (use real separate connections and a barrier) on capacity 1 and on capacity N−1; assert exactly the capacity succeed, the rest get sold-out, and no negative availability.
2. **Hold release race:** expiry sweep runs while a verified callback arrives at the expiry boundary; assert exactly one outcome (paid and issued, or released with the payment in review) and never both.
3. **Replay:** the same signed callback delivered 1, 3 and 20 times, sequentially and in parallel, gives one `ProviderEvent`, one `paid`, one ticket.
4. **Duplicate scan race:** the same QR scanned by two operators at once gives one check-in, one accepted reply and one duplicate reply (per EL-04).
5. **Refund versus scan race:** a refund decision and a scan at once yield a consistent final state: either admitted then cancelled per EL-05, or rejected; never an admitted cancelled ticket without the documented outcome.
6. **Export retry:** the same export request three times gives one file and no extra audit side effect beyond the documented one.
7. **Provider timeout and recovery:** checkout creation timeout leaves a retryable reservation; the worker retries with capped back-off and issues no ticket until a verified callback; recovery after outage is idempotent.
8. **Stale version:** two writers on one reservation; the loser gets 409 and no partial write.
9. **Worker crash:** kill the worker mid-job; the job is retried after the visibility timeout and issues once.

## Process
1. **Explore (read-only):** read the worker, hold and check-in code paths and the existing barrier or parallel helpers.
2. **Plan:** at most 6 bullets (barrier design, determinism, risks). Ask if the docs leave a race outcome undefined.
3. **Tests first:** write tests; show each failing against a scratch break of the guard it protects (remove the unique index or the lock), then restore.
4. **Implement:** tests and a small parallel-execution helper only; report defects rather than fixing them.
5. **Verify:** run the suite 10 times in a row, plus format, lint, typecheck, audit.
6. **Self-review the diff:** only tests and the helper.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one race per test, case IDs in names, a barrier helper rather than timing.
- Standards for this stage: `§S7` (determinism, no `sleep`, real database), `§S6` (transactions, unique constraints, idempotency, versions), `§S5` (retries with jitter and cap, never false success).
- Anti-cheating: no `sleep`, no expected values from implementation output, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no retries that mask failures, no deleted tests.
- Do not build: new features, a chaos framework, load tests (`57`).
- No new dependencies. Never edit existing tests.
- Synthetic data only. Do not change protected files.
- Tests must restore a clean database state per test.

## Acceptance (done means)
- [ ] EL-X2: last-seat and boundary-expiry races pass with exactly the right outcome
- [ ] EL-X3: replays and parallel replays yield one payment, ticket, check-in and export
- [ ] EL-X4: copied-QR and refund-versus-scan races end consistent
- [ ] Each test shown to fail when its guard is removed (once, on a scratch change)
- [ ] 10 consecutive runs pass; no flake
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 determinism, S6 idempotency
- [ ] Diff contains only tests and the helper; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not add retries or delays to make it pass.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results (include the 10-run result), (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) defects found, (7) human review focus: barrier helper and refund-versus-scan outcome. Propose a Conventional Commit (for example `test: add concurrency and replay tests for capacity, callbacks and scans`) and a PR description with the AI tool and model.

## Stop and ask if
The docs leave a race outcome undefined (refund versus scan, payment at the expiry boundary); the test database cannot run parallel connections in this sandbox; a test exposes an oversell or double-issue (stop and report as critical).
