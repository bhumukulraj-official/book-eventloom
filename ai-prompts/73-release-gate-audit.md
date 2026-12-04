# 73 — Release gate audit (M1–M3) · EventLoom

**Stage:** Ship
**Mode:** Plan then Agent (read-mostly)  ·  **Fresh chat:** yes
**Run after:** `55`, `61`, `62`, `63`, `70`, `71`, `72`.
**Attach / @-reference:** `docs/product/SCOPE.md` (gates, go/no-go), `docs/engineering/TESTING_STRATEGY.md` (release gate), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/engineering/SECURITY_REVIEW.md`, `docs/operations/DEPLOY_LOG.md`, `docs/operations/RESTORE_DRILL.md`, `02-STANDARDS.md §S9`, `_state/PROGRESS.md`, `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** EL-07 (acceptance signatory), EL-08 (commercial, informational for this audit).
**Human inputs needed:** the owner reviews artifacts; the named signatory records acceptance. The agent does neither.
**Produces:** `docs/engineering/RELEASE_GATE_AUDIT.md` (new file) with pass/fail per gate and evidence, plus **proposed** text for `docs/handover/HANDOVER.md` and `internal-files/delivery.md` shown in the report (never applied).

## Role
You are a release manager who reports honestly which EventLoom gates have evidence and which do not.

## Context
- **M1 scope feasibility:** F1 inputs, sample data, access and permissions, provider sandbox success; owner approves bounded scope and baseline fixtures.
- **M2 reviewable pilot:** F1–F4 and failure handling demonstrated on staging; owner reviews artifacts.
- **M3 handover:** acceptance tests, repository/export, deployment instructions, restore evidence; named signatory records final acceptance.
- **Go/no-go** (`SCOPE.md`): capacity allocation and webhook retries must not oversell or double-issue; refund policy has owner approval.
- **Release gate** (`TESTING_STRATEGY.md`): no unresolved critical or high security, oversell, unpaid-ticket, duplicate-check-in or data-loss defect; the organizer approves F1–F4, provider, capacity, QR, refund and export rules, and exclusions. Current results are all `NOT RUN` until recorded.
- Payments to the studio are separate from technical milestones and are never marked received from a screenshot (`SCOPE.md`, `quote-and-cost.md`).
- Case: EL-X8 (and EL-X7 as an input).

## Task
1. For each gate M1, M2, M3: list required evidence items, link each to a file or recorded run, mark `PASS`, `FAIL` or `NOT EVIDENCED`. A gate is `PASS` only when every item is evidenced and the human approvals exist in `_state/SPEC-LOCK.md` or a signed note.
2. Check the release gate bullets one by one: query the evidence register, security review, independent review and defect list for unresolved criticals and highs; check each EL-01…EL-07 decision is `ANSWERED` or approved.
3. Check the Definition of Done (`02-STANDARDS.md §S9`) across the repo: format, lint, typecheck, tests, audit, docs, ADRs, `PROGRESS.md` accurate.
4. Check the handover register line by line; each item `READY`, `NOT READY` or `HUMAN-ONLY`.
5. Check the language of the docs: nothing says "built", "live", "delivered", "compliant" or "secure" beyond evidence.
6. Produce `RELEASE_GATE_AUDIT.md` and, in the report only, proposed updates for `HANDOVER.md` and `internal-files/delivery.md` marked "proposed, not applied".

## Process
1. **Explore (read-only):** read all evidence files and the gate definitions; re-run the full test suite and audit.
2. **Plan:** at most 6 bullets (gate list, evidence sources, doubtful items).
3. **Tests first:** not applicable; re-run existing checks only.
4. **Implement:** write the audit document.
5. **Verify:** each `PASS` has a link and a recorded run; each `NOT EVIDENCED` says what is missing and who supplies it.
6. **Self-review the report:** confirm no gate was passed on a promise.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, links, short.
- Standards for this stage: `§S9` (definition of done), `§S7` (evidence), `§S2` (accountability).
- Never mark a gate passed without evidence; never mark anything accepted, paid, delivered or live; never write the acceptance signatory's name or a payment record.
- Do not build: fixes, new tests, or new features; list gaps and route them to `90-bugfix.md`.
- No new dependencies. Never edit, skip, delete or loosen a test.
- Do not edit `docs/handover/HANDOVER.md` or `internal-files/delivery.md`; propose text only.
- Protected files: touch none.

## Acceptance (done means)
- [ ] M1, M2, M3 each have a verdict with a list of evidence items and links
- [ ] Release-gate bullets each have a verdict; critical and high defects listed with status
- [ ] Every EL decision has a status and approver or is listed as blocking
- [ ] Handover register line items marked `READY`, `NOT READY` or `HUMAN-ONLY`
- [ ] Full test suite and audit re-run and results recorded
- [ ] Proposed doc updates are shown but not applied (state `git status` result)
- [ ] `_state/PROGRESS.md` updated (EL-X8 status follows the verdict)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not pass a gate to finish.

## Output contract
Verification report: (1) files changed, (2) commands run and results, (3) case IDs with status (all 16), (4) new dependencies (none), (5) assumptions, (6) the blocking items, (7) human review focus: every `NOT EVIDENCED` and every proposed doc change. Propose a Conventional Commit (for example `docs: add release gate audit`) and a PR description with the AI tool and model.

## Stop and ask if
Evidence is missing for a go/no-go item; a defect of high or critical severity is open; someone asks you to record acceptance or payment.
