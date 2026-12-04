# 33 — Attendee export files and private storage · EventLoom

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23` — export logic and CSV escaping exist; `15` export permission exists.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 F4`, `docs/operations/DEPLOYMENT.md` (Client-owned prerequisites, Environment separation, Backups), `docs/engineering/TESTING_STRATEGY.md` (security checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 (File handling), §S3, §S6`, `_state/SPEC-LOCK.md`
**Anchor:** the F4 export module and tests.
**Gate:** EL-06 (export fields, buyer consent, retention); G-02 (host and storage choice).
**Human inputs needed:** the client's approved retention days and the storage location the host provides (a private directory or private bucket).
**Produces:** private export storage function, delivery route, retention deletion for exports, tests. Protected files touched: none (env names already exist: `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`).

## Role
You are a senior engineer making sure the attendee CSV, the most sensitive file EventLoom produces, is generated safely, stored privately and deleted on schedule.

## Context
- Scope of this prompt: there are **no uploads** (`FILE_UPLOAD` is `NO`) and no PDF or DOCX (`PDF_OR_DOCX_EXPORT` is `NO`). Only the generated attendee CSV applies.
- Private attendee-export storage is a client prerequisite (`DEPLOYMENT.md`). Env names: `ATTENDEE_EXPORT_FIELDS`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`.
- Export rules (`PILOT_SPEC.md §F4`): export scope and fields are enforced, formula escaping is enforced, entrance cannot export unless granted, export failure is retryable, retries cause no duplicate side effects (`TESTING_STRATEGY.md`).
- Buyer contact data in an export is personal data: minimal fields, organizer-only by default, audited, deleted per retention (`02-STANDARDS.md §S3`).
- Cases: EL-F4-P, EL-X3 (export retry), EL-X6 (no unnecessary PII, formula escaping, retention verified).
- If `SPEC-LOCK.md` decides exports are streamed and never stored, this prompt reduces to retention proof and a documented decision; say so and stop.

## Task
1. A storage function that writes the CSV outside any publicly served path, with a random non-guessable file name, restrictive file permissions, a size cap, and a path-traversal-safe join.
2. A delivery route for authorised roles: authenticated organizer (or entrance with grant), a short-lived single-use download link or authenticated stream, `Content-Disposition: attachment`, `no-store`, `X-Content-Type-Options`, audit of every download.
3. Export idempotency: same filter and same request key returns the existing file record, not a second file.
4. A retention job (run by the worker in `35`) that deletes export files older than `EXPORT_RETENTION_DAYS` and records a count in the audit trail; the function lives here, scheduling lives in `35`.
5. Re-verify CSV escaping and the field allow-list end to end through the storage path.

## Process
1. **Explore (read-only):** read the attached docs and the F4 export code; find the audit writer and rate limiter.
2. **Plan:** at most 6 bullets (storage target, link strategy, retention function, risks). Ask if EL-06 retention or the storage target is unknown.
3. **Tests first:** failing tests named by case ID: `EL-X6 export file is not reachable by any public URL`, path traversal in a requested name is rejected, `EL-X6 retention removes files older than the limit and keeps newer ones` (fixed clock), expired or reused download link is rejected, `EL-X3 repeated export request creates one file`, entrance without grant gets 403. Show failures first.
4. **Implement:** minimal code passing the tests.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small functions with domain names (`writeExport`, `exportLink`, `purgeExpiredExports`), no generic storage abstraction with one backend.
- Standards for this stage: `§S1` File handling and Access control (private storage, signed or single-use links, no traversal, never executed), `§S1` CSV injection, `§S3` Retention and Data inventory (minimal fields, scheduled deletion), `§S6` (idempotency, pagination cap).
- Do not build: file upload of any kind, PDF or DOCX export, email delivery of exports, public file URLs, cloud sync, report builders, an export field picker beyond the approved list.
- No new dependencies unless named in `_state/PLAN.md`. Stop and ask with name, link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Do not write real attendee data to disk; tests use synthetic buyers only.
- Do not change protected files.

## Acceptance (done means)
- [ ] EL-F4-P (export part): organizer export produces a CSV with approved fields only, stored privately
- [ ] EL-X6: no public access path, formula escaping preserved, retention deletes old files, no buyer data in logs
- [ ] EL-X3: export retry creates no duplicate file or side effect
- [ ] Download link is short-lived and single-use; every download is audited
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 file handling, S3 retention
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or widen scope.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: file path handling, link lifetime, retention function. Propose a Conventional Commit (for example `feat(export): store attendee exports privately with retention`) and a PR description with the AI tool and model.

## Stop and ask if
EL-06 has no retention value; the host cannot provide private storage; the client wants exports emailed or shared by public link (out of scope).
