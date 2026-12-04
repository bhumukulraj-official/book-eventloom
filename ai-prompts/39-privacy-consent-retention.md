# 39 — Privacy: consent, rights, retention, data inventory · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `23`, `33`, `35`. Buyer fields and consent capture exist from F2.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md (EL-06)`, `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (Backups, retention), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S3, §S1 (Logging)`, `_state/SPEC-LOCK.md`
**Anchor:** the F2 consent capture code and the F4 export module.
**Gate:** EL-06 (export fields, buyer consent, retention); `MINORS` confirmation in `SPEC-LOCK.md`; G-01 (which buyer fields exist).
**Human inputs needed:** owner-approved notice text, grievance contact, retention days (`EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`), and counsel's view on withdrawal after payment. These are not the agent's to write.
**Produces:** consent and notice versioning, withdrawal flow, access/correct/erase organizer actions, buyer contact retention job function, data inventory source file for the handover, privacy tests. No protected files.

## Role
You are a privacy-aware senior engineer implementing the technical hooks the DPDP guidance asks for in a ticketing app, without making legal claims.

## Context
- Personal data: buyer name, email, optional phone, ticket and check-in records, operator identity. Payment references are treated as sensitive-by-nature. No card data exists in the app.
- Docs: QR and export exclude unnecessary PII; consent and retention for the export are open (EL-06); retention and backup owner is the client; "attendee/ticket/payment retention and deletion require written agreement" (`DEPLOYMENT.md`).
- Standards (`02-STANDARDS.md §S3`): standalone itemised notice, specific purpose, no pre-ticked box, consent record (who, purpose, notice version, timestamp, channel), withdrawal as easy as consent, rights to access/correct/erase, retention schedule, breach-ready audit logs, children's data gate.
- Two conflicts reported to the owner: the docs mention consent only for export (baseline wins); erasure versus keeping payment and ticket records (counsel decides which fields may be erased or anonymised).
- Case: EL-X6 (retention verified, no unnecessary PII), supports EL-F4-P export content.

## Task
1. Notice versioning: the notice text is a versioned data file or table row, referenced by every consent record; changing the text creates a new version.
2. Consent record: confirm F2 stores buyer reference, purpose (reservation and ticket, entry check, organizer attendee list), notice version, timestamp, channel; add a test that checkout cannot proceed without the affirmative action.
3. Withdrawal and rights: organizer-run actions to record a withdrawal, correct a buyer field, and erase or anonymise a buyer's contact fields per the approved rule, each audited, each keeping only fields the approved retention rule keeps (for example ticket status for entry reconciliation).
4. Buyer-contact retention function (scheduled in `35`) that anonymises contact fields after the approved period, with a fixed-clock test.
5. A machine-readable data inventory (purpose, fields, storage, who sees it, retention, processor) kept as a source file for `72` to turn into the handover list.
6. If `MINORS` is `YES` or unresolved: stop; do not collect age or guardian data until the owner decides.

## Process
1. **Explore (read-only):** read the attached docs, F2 consent code and F4 export code; list every place personal data is read, written, logged or exported.
2. **Plan:** at most 6 bullets (notice versioning, erasure rule, retention function, risks). Ask for the owner's notice text, retention days and withdrawal rule if absent.
3. **Tests first:** failing tests: no consent action means no checkout; consent record stores notice version; withdrawal stops future exports of that buyer's contact fields; retention anonymises after the limit and not before (fixed clock); erase action is organizer-only and audited; logs and QR contain no buyer contact data (`EL-X6`). Show failures first.
4. **Implement:** minimal code passing the tests.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unused fields; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, small pure functions for retention decisions, comment the why with doc IDs.
- Standards for this stage: `§S3` (notice, consent, rights, retention, children's gate, breach-ready logs), `§S1` Logging and Data protection (no personal data in logs, minimal fields), `§S1` Access control (organizer-only rights actions).
- Do not build: marketing opt-ins, analytics or tracking, behavioural profiling, cookie banners beyond what the owner requires, an email unsubscribe flow, data export to the buyer by email, any claim in the UI or docs that EventLoom "is DPDP compliant".
- No new dependencies. Never edit, skip, delete or loosen an existing test.
- Notice, grievance contact and retention numbers are owner-supplied; mark placeholders clearly and fail tests if a placeholder reaches a production config.
- Do not change protected files.

## Acceptance (done means)
- [ ] Checkout is impossible without an affirmative, unticked-by-default consent action; consent record has all required fields
- [ ] Withdrawal, correction and erase/anonymise actions work, are organizer-only and are audited
- [ ] Retention function anonymises after the approved period only (fixed clock)
- [ ] No buyer contact data in QR payloads, logs or default exports (EL-X6)
- [ ] `MINORS` handled per the owner's answer; nothing collected silently
- [ ] Data inventory source file lists every field, purpose, storage, role access, retention and processor
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S3 consent, retention, rights
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not invent notice text or retention periods.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: consent record, erase/anonymise rule, retention function; list the items needing counsel review. Propose a Conventional Commit (for example `feat(privacy): consent versioning, rights actions and retention`) and a PR description with the AI tool and model.

## Stop and ask if
EL-06 has no retention or consent rule; `MINORS` is not answered; counsel has not said whether payment and ticket records must be kept; a request asks you to write legal text.
