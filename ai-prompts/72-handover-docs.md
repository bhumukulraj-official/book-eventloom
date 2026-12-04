# 72 — Handover documentation · EventLoom

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `63`, `70`, `71`; features and tests final.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (the deliverable register and source/access transfer), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S3, §S13`, `_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/DEPENDENCIES.md`, `docs/operations/RUNBOOK.md`, `package.json`
**Anchor:** none
**Gate:** EL-08 (IP, support, warranty terms) for the limitations section; EL-06 for the data inventory.
**Human inputs needed:** hosting and provider account owners; support contact; retention owner; the client signatory.
**Produces:** `docs/handover/AS-BUILT.md` (new file), `CHANGELOG.md`, a refreshed `README.md` (commands verified), `docs/architecture/adr/ADR-005…` for any approved deviation. The existing planning docs are not edited.

## Role
You are a technical writer-engineer documenting what EventLoom actually is, from the final code, facts only.

## Context
- The handover register lists: approved request/agreement, source repository and licence/IP, F1–F4 evidence, staging/live application and worker, database and migrations with tested restore, payment provider and credentials, entrance device and QR configuration, private attendee export, operational transfer, final acceptance (`HANDOVER.md`).
- Source and access transfer: source, lockfile, commands, worker configuration, redacted `.env.example`, migrations, payment and QR configuration, synthetic fixtures, ticket and export samples, known limitations. Invite the client to its own hosting and provider; rotate temporary payment, QR and session secrets; remove developer access only after the client verifies checkout, ticket, check-in and restore.
- The docs forbid calling it built, payment-live or delivered until real evidence and client acceptance exist.
- Data inventory and processors list are required (`02-STANDARDS.md §S3`, `§S13`).
- A public case study needs explicit consent and scrubbed data; do not draft one.

## Task
Write from the code and the recorded evidence:
1. `docs/handover/AS-BUILT.md`: architecture as built (modules, data flow, state machine with the implemented state names and where each is stored); environment variables (names, purpose, who owns, rotation step); worker jobs and schedules; provider mode and onboarding steps; QR format, secret custody and rotation; roles and permissions as implemented; export fields and retention values.
2. Data inventory and processor list (from `39`): field, purpose, storage, role access, retention, processor; hosting, database, payment provider, and any other processor the client chose.
3. Known limitations and non-goals: online-only check-in, one event, no refund execution, no email/SMS, no offline scanning, no SLA, plus every accepted risk from `61`/`62`.
4. Secret rotation list and the access-transfer checklist with each item pending until a human completes it.
5. `CHANGELOG.md` in Keep a Changelog 1.1.0 format; version `0.x` (never `1.0.0` before the signatory accepts).
6. Refresh `README.md` so every command works from a clean checkout (run each).
7. ADRs numbered after ADR-004 for each deviation approved in `_state/SPEC-LOCK.md` (state names, worker mechanism, buyer access model).

## Process
1. **Explore (read-only):** read the final code, config, migrations, tests and the evidence file; list every claim you plan to make.
2. **Plan:** at most 6 bullets (documents, sources, gaps). Ask about missing owners.
3. **Tests first:** not applicable; verify each command and each env variable against the code instead.
4. **Implement:** write documents; every statement has a source file or recorded run.
5. **Verify:** run each README command; diff env names against the env schema; check `.env.example`.
6. **Self-review the diff:** remove anything not provable from code or evidence.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short sentences, no marketing words, no "secure" or "compliant" claims.
- Standards for this stage: `§S13` (as-built docs, ADRs for deviations, handover pack contents), `§S3` (inventory and processors, with counsel items marked), `§S8` (SemVer, changelog).
- Do not build: code changes, new features, a case study, a quote or invoice.
- No new dependencies. Never edit, skip, delete or loosen a test.
- Do not edit `docs/product/**`, `docs/architecture/ARCHITECTURE.md`, existing ADRs, `docs/handover/HANDOVER.md` or `internal-files/**`; new files and `README.md` only.
- Do not mark any handover item delivered, paid or accepted; those are human actions.
- Never include secrets, real attendee data or real provider payloads.

## Acceptance (done means)
- [ ] `AS-BUILT.md` describes only what exists in code, with file references
- [ ] Every env variable in the schema is documented with owner and rotation step; none missing, none invented
- [ ] Data inventory and processor list complete and match `39`
- [ ] Limitations list includes every accepted risk and every do-not-build item
- [ ] README commands run from a clean checkout
- [ ] `CHANGELOG.md` present, version `0.x`
- [ ] ADRs exist for each approved deviation
- [ ] Standards checks pass: S13, S3 inventory
- [ ] Diff contains only documents; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not document intended behaviour as built.

## Output contract
Verification report: (1) files changed, (2) commands run and results, (3) case IDs referenced (EL-X7, EL-X8 evidence links), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: limitations, processors list, access-transfer checklist. Propose a Conventional Commit (for example `docs: add as-built handover pack and changelog`) and a PR description with the AI tool and model.

## Stop and ask if
A documented behaviour cannot be found in the code; an env variable exists with no owner; a statement would imply acceptance, payment or live status.
