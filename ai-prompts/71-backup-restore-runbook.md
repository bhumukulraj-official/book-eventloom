# 71 — Backup, restore drill and incident runbook · EventLoom

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70`.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership; Minimal incident runbook), `docs/handover/HANDOVER.md`, `docs/product/SCOPE.md` (M3 restore evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md §S3, §S5`, `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** EL-06 (retention), EL-07 (acceptance), the owner's named backup owner.
**Human inputs needed:** the client technical contact who owns backups; the host's backup feature access; counsel's wording for any notification duty; the support contact (not yet supplied in the docs).
**Produces:** `docs/operations/RUNBOOK.md` (new file), backup and restore scripts under `scripts/ops/`, a recorded restore drill in `docs/operations/RESTORE_DRILL.md` (new file).

## Role
You are an operations engineer who proves EventLoom's data can be restored and gives the client a runbook they can follow at the door at 6 pm on event night.

## Context
- The client organizer or technical contact owns database and export backups, payment account recovery and attendee retention (`DEPLOYMENT.md`).
- Proposed baseline until EL-06/EL-07 close: daily encrypted PostgreSQL and export backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. No recovery SLA is sold.
- M3 needs restore evidence (`SCOPE.md`).
- Incident types from the docs: payment outage or expired credential; oversell or check-in incident; attendee or data exposure; bad deploy or migration. Responses are in `DEPLOYMENT.md`; this prompt turns them into executable steps with owners.
- Breach readiness (`02-STANDARDS.md §S3`): the client must be able to inform each affected person and the Data Protection Board without delay, with a detailed report within 72 hours; the audit trail must answer what, when, how many and which data. Whether and how it applies is for the client's counsel.
- Security logs: one-year retention where applicable; no personal data in them.
- Case: EL-X7.

## Task
1. Backup script and documented schedule: database dump, private export directory copy, encryption, retention of seven daily copies (or EL-06 value), off-host storage, backup age alert.
2. Restore script and **drill** on an isolated database: restore the latest backup, run integrity queries (event count, reservations, tickets, check-ins, unique constraints, migration version), start the app against it, verify one ticket QR validates and one check-in lookup works. Record duration and result.
3. `RUNBOOK.md` with: start/stop web and worker, health checks, deploy and rollback, rotate payment/QR/session secrets (including that retries signed with an old webhook secret need the old secret), pause and resume checkout, handle payment outage, oversell or check-in incident, data exposure (revoke sessions/exports/QR secret, stop sharing, preserve sanitised evidence, notify the client owner), bad migration; for each: trigger, owner, steps, how to verify, who to tell.
4. A breach-response section with a time-ordered checklist: contain, assess (using audit entries), notify per counsel, 72-hour detailed report preparation; template fields to collect; marked "for counsel review".
5. An "event-night" one-page card: what to do if scans fail, if payment is down, if a ticket is disputed.

## Process
1. **Explore (read-only):** read the docs and the deploy log; list data stores and secrets.
2. **Plan:** at most 6 bullets (backup method, drill design, runbook sections). Ask who owns backups.
3. **Tests first:** write the drill checklist with pass/fail fields before running it; a script test restores a synthetic dump into a throwaway database.
4. **Implement:** scripts and runbook; run the drill on a synthetic dataset.
5. **Verify:** drill passes; RTO observed and recorded as an observation, not a promise; format, lint, typecheck, tests, audit.
6. **Self-review the diff:** no real data, no secrets.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts small, idempotent, with dry-run flags where destructive.
- Standards for this stage: `§S5` (backups drilled and recorded, rollback, admin tasks as scripts), `§S3` (breach readiness, retention, backup retention documented), `§S1` Logging (evidence sanitised).
- Do not build: a backup service, monitoring vendors, an SLA, a hidden admin endpoint.
- No new dependencies unless named in `_state/PLAN.md`. Never edit, skip, delete or loosen a test.
- Never run drills against production; never drop any database other than a disposable one.
- Do not claim legal compliance; mark notification steps "for counsel review".
- Protected files: none changed; scripts are new files.

## Acceptance (done means)
- [ ] Backup and restore scripts exist, tested on synthetic data
- [ ] Restore drill executed and recorded: date, environment, backup age, steps, duration, checks, result (EL-X7 part)
- [ ] `RUNBOOK.md` covers each section in Task item 3 and the breach checklist and event-night card
- [ ] Owners and contacts are placeholders to fill, clearly marked
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S5 drilled restore, S3 breach readiness
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not skip the drill.

## Output contract
Verification report: (1) files changed, (2) exact commands and results with drill duration, (3) case IDs covered (EL-X7 part), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: drill record, secret rotation steps, breach checklist for counsel. Propose a Conventional Commit (for example `docs: add backup, restore drill and incident runbook`) and a PR description with the AI tool and model.

## Stop and ask if
Backups would contain real attendee data in a non-private location; the host offers no restorable backup; the client has not named a backup owner; a step would touch production.
