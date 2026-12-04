# 51 — Integration tests · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/adr/ADR-002-data.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S6, §S7`, `_state/PROGRESS.md`
**Anchor:** the F1 integration tests.
**Gate:** none
**Human inputs needed:** none
**Produces:** integration tests and fixtures only. Existing tests are add-only.

## Role
You are a test engineer proving that EventLoom's routes, services, worker and PostgreSQL work together, with only the payment provider faked.

## Context
- Real PostgreSQL in a disposable container or schema; real route handlers and services; the payment provider faked at its HTTP boundary with synthetic payloads modelled on the chosen provider's documented shapes; clock and ID source injected.
- Database invariants to prove with the application running: single event; capacity and price checks; unique provider event ID and reference; unique ticket number and `qrTokenHash`; **unique successful check-in per ticket**; one ticket per reservation; reservation `version` conflict returns 409 (`ADR-002`, `ARCHITECTURE.md`).
- Flows: publish event, start checkout, callback to ticket, scan, refund decision, export, expiry sweep.
- Cases at this level: EL-F1-P/F, EL-F2-P/F, EL-F3-P/F, EL-F4-P/F, EL-X2, EL-X3, EL-X4, EL-X5, EL-X6.
- Security checks that need a real database live in `53`; here write the functional and constraint-level checks.

## Task
1. Inventory which acceptance cases already have integration tests from `20`–`35`; list the gaps by case ID.
2. Add the missing integration tests, each named with its case ID, covering for each feature: success path, every documented error state, and the permission failure from `PILOT_SPEC.md §2`.
3. Add constraint-through-application tests: second event, second successful check-in via two parallel requests, duplicate provider event via two parallel callbacks, stale reservation version.
4. Add contract tests for the provider boundary using synthetic payloads: valid, tampered, replayed, mismatched amount/currency, unknown event type, provider timeout.
5. Build small fixture builders (event, reservation, ticket, operator) once; no giant shared seed.

## Process
1. **Explore (read-only):** read existing integration tests and fixtures; list the case-to-test map.
2. **Plan:** at most 6 bullets (gap list, fixtures, risks). Ask if a documented case is ambiguous.
3. **Tests first:** all work is tests. Prove at least one new test can fail by breaking the behaviour on a scratch branch, then discard the break; report that you did.
4. **Implement:** add tests and fixtures only. Production code changes are out of scope; defects found are reported.
5. **Verify:** format, lint, typecheck, full integration run twice (to catch order or flake), audit.
6. **Self-review the diff:** only tests and fixtures.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one behaviour per test, case ID in the name, small builders, no deep mocks.
- Standards for this stage: `§S7` (real database, fakes only at boundaries, determinism, contract tests), `§S6` (constraints exercised), `§S2` Test integrity.
- Anti-cheating: no expected values lifted from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or lowered assertion counts. Assert behaviour, not implementation details; readable failure messages.
- Do not build: new features, a custom test framework, a mocked database, a fake of our own services.
- No new dependencies unless named in `_state/PLAN.md`.
- Use synthetic buyers and fake emails only; no real provider payloads.
- Do not change protected files.
- Parallel tests must use real transactions and the injected clock, never `sleep`.

## Acceptance (done means)
- [ ] Every EL-F1…EL-F4 pass and fail case has at least one integration test named after it (or a recorded reason it is proved elsewhere)
- [ ] EL-X2, EL-X3, EL-X4 have concurrency or replay integration tests with real transactions
- [ ] Provider boundary contract tests cover valid, tampered, replayed, mismatched and timeout payloads
- [ ] Suite passes twice in a row; no order dependence
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 real DB and boundary-only fakes
- [ ] Diff contains only tests and fixtures
- [ ] `_state/PROGRESS.md` updated (case rows and prompt 51)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Never weaken a test.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) defects found with the failing test names, (7) human review focus: concurrency tests and fixture builders. Propose a Conventional Commit (for example `test: add integration coverage for checkout, callback and check-in`) and a PR description with the AI tool and model.

## Stop and ask if
A test shows the code violating a doc rule (report, do not patch); the disposable database cannot be created in the sandbox; a case needs a provider behaviour the docs do not define.
