# 53 — Negative, security and privacy tests · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory.** Do not read the implementation until step 3 of the Process.
**Run after:** `51` (and `23`, `33`, `39`). Test harness, fixtures and fake provider exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 (Roles and permissions, Permission failure lines)`, `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S2, §S3`, `_state/PROGRESS.md`
**Anchor:** the F1 permission denial tests.
**Gate:** none
**Human inputs needed:** a human must review every test in this prompt's diff.
**Produces:** negative and security tests only, under the integration test folder. Existing tests add-only. Output is flagged for human review.

## Role
You are an adversarial test engineer who writes tests from the documentation, not from the code, so they can catch what the implementation forgot.

## Context
- Written from the docs first. Roles: Organizer, Buyer, Entrance operator, Worker, Anonymous (`PILOT_SPEC.md §2`). The worker cannot approve refunds; entrance cannot export unless granted; anonymous sees only published event fields; buyer sees only their own ticket.
- Security model (`ARCHITECTURE.md`): single-event scope; every reservation, ticket, check-in and export query checks event and role ownership; verified callback signatures; QR signatures validated; parameterised queries; QR and logs hold no unnecessary PII.
- `EXTERNAL_FETCH` is `NO` (no SSRF test needed). `INBOUND_WEBHOOK` is `YES`.
- Cases: EL-X5, EL-X6, EL-X4, EL-F1-F, EL-F2-F, EL-F3-F, EL-F4-F (security aspects).

## Task
Write a role-by-action matrix and the tests it implies. Rows are roles; columns are actions; every cell is `allow` or `deny` from the docs, and every `deny` gets a test expecting 401, 403 or 404, no state change and an audit entry for the attempt.

| Action | Organizer | Buyer | Entrance | Worker | Anonymous |
|---|---|---|---|---|---|
| create/edit/publish event | allow | deny | deny | deny | deny |
| read published event fields | allow | allow | allow | allow | allow |
| read draft or organizer fields | allow | deny | deny | deny | deny |
| start checkout | n/a | allow | deny | deny | allow (approved fields only) |
| set amount or confirm payment | deny | deny | deny | deny (only via verified callback) | deny |
| issue ticket | deny | deny | deny | allow (verified payment) | deny |
| read own ticket | allow | own only | deny | deny | deny |
| read another buyer's ticket or cross-event | deny | deny | deny | deny | deny |
| scan and check in | deny | deny | assigned event | deny | deny |
| record refund or cancellation | allow | deny | deny | deny | deny |
| list attendees / export | allow | deny | only if granted | deny | deny |
| manage operators | allow | deny | deny | deny | deny |

Also write:
1. Cross-event and cross-business access using a second synthetic event or business inserted directly into the test database.
2. Hidden-field absence: public and buyer responses contain none of organizer-only, other-buyer, provider, QR-secret or internal fields (assert on the exact allowed key set).
3. Log redaction: run a full checkout, callback, scan and export, then assert captured logs contain no buyer name, email, phone, QR payload, signature, cookie or secret value.
4. Malformed input: oversize bodies, wrong types, negative or float amounts, quantity above one, invalid time zone, SQL metacharacters, script tags in text fields (must render escaped), huge pagination.
5. Webhook forgery: bad signature, missing signature, signature over a modified body, parsed-then-reserialised body, stale and replayed events, unknown type, mismatched amount.
6. QR abuse (EL-X4): tampered signature, cross-event payload, truncated payload, payload for a refunded ticket, copied payload used twice, manual-reference brute force hits the rate limit.
7. Session and CSRF: logout invalidates server-side, disabled operator rejected, mutation without CSRF token rejected, login rate limit, session rotation at login.
8. Export: formula-escaped cells, fields limited to the approved list, download link single-use and expired link rejected.

## Process
1. **Explore (read-only):** read only the docs and the test harness helpers (not the implementation).
2. **Plan:** at most 6 bullets (matrix, fixture needs, risks).
3. **Tests first:** write all tests from the docs; run them. Failures are findings, not things to patch.
4. **Compare:** only now read the implementation to classify each failure as defect, doc ambiguity or test mistake.
5. **Verify:** format, lint, typecheck, run; report results unchanged by any weakening.
6. **Self-review the diff:** tests only; no production edits.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour with the case ID, matrix-driven tests are table-based and readable.
- Standards for this stage: `§S1` Access control, Input, Inbound webhook, Logging, Abuse limits, Cryptography; `§S2` Test integrity (security tests independent of implementation, human-reviewed); `§S3` (no personal data in logs).
- Anti-cheating: no expected values from implementation output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or lower assertion counts.
- Do not build: fixes, new features, scanners or fuzzers requiring new dependencies, SSRF tests (no external fetch exists).
- No new dependencies. Never edit existing tests.
- Do not change protected files; production code stays untouched.
- Synthetic data only; never real provider secrets.

## Acceptance (done means)
- [ ] Every `deny` cell in the matrix has a passing test or a reported failing test with a finding
- [ ] EL-X5 and EL-X6 are covered; EL-X4 abuse cases covered
- [ ] Hidden-field and log-redaction tests assert exact allowed sets, not just "no obvious secret"
- [ ] Format, lint, typecheck, tests and audit pass (failing security tests are listed as defects, not hidden)
- [ ] Standards checks pass: S1 access, webhook and logging tests
- [ ] Diff contains only tests; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. A failing security test stays failing and is reported.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) **findings** table: test name, severity, expected per doc, actual, (7) human review focus: every test in this diff. Propose a Conventional Commit (for example `test(security): add role matrix, webhook forgery and redaction tests`) and a PR description with the AI tool and model.

## Stop and ask if
The docs do not say whether a role may do an action; two docs disagree; a test would need real secrets; a defect looks critical (stop and tell the human immediately).
