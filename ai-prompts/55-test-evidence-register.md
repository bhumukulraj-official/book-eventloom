# 55 — Test evidence register · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54`. Run it again after `56`, `57`, `70` and `71` to add their evidence; unrun items stay `NOT RUN`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S7, §S9`, `_state/PROGRESS.md`, `_state/SPEC-LOCK.md`
**Anchor:** none; the register format comes from `TESTING_STRATEGY.md`.
**Gate:** EL-07 (fixtures, acceptance signatory, provider test mode). Without EL-07, results are recorded for the synthetic fixture only and labelled so.
**Human inputs needed:** the reviewer name for each row (a human), provider test-mode confirmation, the approved fixture ID.
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file) and an update to `_state/PROGRESS.md`.

## Role
You are a QA lead recording what was actually run for EventLoom and nothing else.

## Context
- The register format required by the docs: test ID, fixture ID, environment, provider mode, result, timestamp, reviewer. Capacity/payment evidence adds capacity, hold, expiry, provider reference, verification and ticket ID. Check-in/export evidence adds QR validation, first and duplicate scan result, export fields and retry. Handover evidence adds accepted limitations, retention owner and client signatory (`TESTING_STRATEGY.md`).
- Every result is `NOT RUN` until a run is recorded. The release gate needs: no unresolved critical or high security, oversell, unpaid-ticket, duplicate-check-in or data-loss defect (`EL-X8`).
- Cases: EL-F1-P…EL-F4-F, EL-X1…EL-X8.
- Evidence must be sanitised: no real attendee data, secrets, QR payloads or raw provider payloads.

## Task
1. Run the full suites with the repo's real commands: unit, integration, e2e, security (`53`), concurrency (`54`), and coverage; capture counts and exit codes.
2. Create `docs/engineering/TEST_EVIDENCE.md` with one row per case ID and one row per supporting check, each with the seven required fields, a link to the CI run or local command output summary, and `NOT RUN` where nothing ran.
3. Add the capacity/payment, check-in/export and handover tables from the docs with the extra fields; fill only from real runs.
4. Mark `EL-X7` (staging smoke, restore, representative end-to-end) and `EL-X8` as `NOT RUN` until `70`, `71` and `73` supply evidence.
5. Update `_state/PROGRESS.md` case statuses to `PASS`, `FAIL` or `NOT RUN`, matching the register exactly.

## Process
1. **Explore (read-only):** read the docs' evidence format and existing test output; list which cases have tests.
2. **Plan:** at most 6 bullets (runs to execute, rows, risks). Ask for the reviewer names.
3. **Tests first:** not applicable; this stage records runs.
4. **Implement:** run commands; write the register from real output only.
5. **Verify:** each `PASS` row points to a recorded run and a test name; counts match the runner output.
6. **Self-review the diff:** only the evidence file and `PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no adjectives, exact commands and timestamps in UTC.
- Standards for this stage: `§S7` (naming and evidence), `§S9` (done means green run plus review), `§S1` Logging (sanitised evidence).
- Never claim a pass without a recorded run; never fill the reviewer field yourself; never edit a failing result to pass.
- Do not build: new tests, fixes, dashboards.
- No new dependencies. Never edit, skip, delete or loosen any existing test.
- Do not copy real data or secrets into evidence; use fixture IDs.
- Protected files: touch none. `docs/engineering/TEST_EVIDENCE.md` is a new file listed in *Produces*.
- Do not edit `docs/engineering/TESTING_STRATEGY.md`; propose any change in the report.

## Acceptance (done means)
- [ ] `TEST_EVIDENCE.md` has a row for each of the 16 case IDs with fixture, environment, provider mode, result, timestamp and reviewer fields
- [ ] Every `PASS` is backed by a recorded run; unrun rows say `NOT RUN`
- [ ] Reviewer fields are left blank for a human
- [ ] `_state/PROGRESS.md` case statuses match the register
- [ ] Full suites, format, lint, typecheck and audit were run and the outputs summarised
- [ ] Standards checks pass: S7 evidence, S1 sanitised
- [ ] Diff contains only the register and `PROGRESS.md`

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Record failures as `FAIL`.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs with status, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `PASS` row, reviewer fields to sign. Propose a Conventional Commit (for example `docs: record test evidence register`) and a PR description with the AI tool and model.

## Stop and ask if
A suite will not run; a result looks flaky; a row would need real data; EL-07 has not named the acceptance signatory.
