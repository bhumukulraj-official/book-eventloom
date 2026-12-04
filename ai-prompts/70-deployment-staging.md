# 70 — Deployment to staging · EventLoom

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `55`, `60`–`63`. All checks green on the release branch.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (follow exactly), `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S5, §S10`, `_state/SPEC-LOCK.md`, `README.md`
**Anchor:** none
**Gate:** EL-01 (provider and sandbox), EL-02, EL-03, EL-04, EL-05, EL-06 closed or approved; EL-07 (fixtures, test mode, signatory).
**Human inputs needed:** a staging host and domain chosen and paid for by the client; staging database; staging payment test-mode keys and webhook secret delivered through the host's secret store; entrance phone; a human runs anything involving production, DNS, KYC or live provider approval.
**Produces:** a staging deployment, deployment notes in `docs/operations/DEPLOY_LOG.md` (new file), smoke results, rollback step. Protected files: none changed; `.env.example` unchanged.

## Role
You are a release engineer deploying EventLoom to a **staging** environment exactly as `DEPLOYMENT.md` says, and proving it works with test-mode money and synthetic buyers.

## Context
- Runtime: one Next.js app (`npm run start` behind HTTPS), a worker (`npm run worker`), PostgreSQL, private export storage, HTTPS with raw-body webhook support (`DEPLOYMENT.md`).
- Environments are separate: development, staging, production each with their own database, payment mode and QR secret. Staging uses test mode and synthetic buyers; no real attendee or payment data.
- Sequence from the docs: pin Node and dependencies; `npm ci`; `npm test`; `npm run build`; provision database and private storage; back up before migrating; apply migration (`npx prisma migrate deploy` if Prisma is used); start web and worker; configure the sandbox webhook; run F1–F4 smoke and failure cases (capacity exhaustion, expired hold, denied or mismatched payment, duplicate callback and scan, unauthorised export); verify concurrency, QR validation, connected check-in, duplicate-scan reply and export.
- Provider failure must leave the purchase unverified; no ticket or check-in success may be faked (`DEPLOYMENT.md` Provider-specific readiness).
- Rollback: keep the previous release; schema rollback may need a forward fix or restore; migrations are backward-compatible (expand, then contract).
- Cases: EL-X7 (staging smoke, restore, representative end-to-end), supports M2 evidence.

## Task
1. Write a deployment plan in the chat (steps, who does each, rollback) and wait for approval.
2. Perform or script the staging deploy; record versions, commit SHA, migration ID, provider mode, QR secret version (id only).
3. Configure `/health/live` and `/health/ready`; confirm worker heartbeat in readiness.
4. Run the smoke checklist against staging with the test-mode provider: J1, J2, J3 equivalents plus last-seat contention, expired hold, duplicate callback, duplicate scan, unauthorised export; test QR generation and scanning on the actual entrance phone (camera over HTTPS).
5. Record results and evidence IDs in `docs/operations/DEPLOY_LOG.md` and, via `55`, in `TEST_EVIDENCE.md`; store only sanitised evidence.
6. Write the rollback step actually tested (previous release redeploy; note what a schema rollback needs).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, `README.md` and the env schema; list required variables and who supplies each.
2. **Plan:** at most 6 bullets (host, order, smoke list, rollback). Ask for anything missing. Wait for approval.
3. **Tests first:** the smoke checklist is the test; write it as a checklist with pass/fail fields before deploying.
4. **Implement:** deploy to staging only.
5. **Verify:** run the checklist, health endpoints and a staging backup before and after migration.
6. **Self-review:** confirm no secret was printed or committed and no production resource was touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripted, repeatable steps; no manual console magic left undocumented.
- Standards for this stage: `§S5` (env only from the environment, staging mirrors production, rollback written, health), `§S10` (test mode only), `§S1` Secrets and Logging.
- **You may:** deploy to staging, run smoke tests, write deployment notes. **Only a human may:** create accounts, supply credentials, point DNS, activate live provider mode, run a production smoke with real money, deploy to production, approve gates.
- Do not build: production deployment, auto-deploy on merge, extra environments, observability vendors not chosen by the client.
- No new dependencies. Never edit, skip, delete or loosen a test.
- Never use live provider keys, real attendee data or real money. Stop if only live keys exist.
- Do not change protected files.

## Acceptance (done means)
- [ ] Staging runs the release commit over HTTPS with web and worker, health endpoints green
- [ ] Smoke checklist passes for F1–F4 and each failure case listed; results recorded with test IDs, fixture ID, environment, provider mode, timestamp (EL-X7 part)
- [ ] Capacity contention at the last seat verified on staging with no oversell
- [ ] QR scan verified on the actual entrance phone over HTTPS
- [ ] Rollback step tested or explicitly documented with its limits
- [ ] No secrets in logs, repo or evidence
- [ ] Standards checks pass: S5 environment separation, S10 test mode
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not patch staging by hand without recording it.

## Output contract
Verification report: (1) files changed, (2) exact commands and results, (3) case IDs covered (EL-X7 part, EL-F1…EL-F4 on staging), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: environment values (names only), smoke results, rollback. Propose a Conventional Commit (for example `docs: record staging deployment and smoke results`) and a PR description with the AI tool and model.

## Stop and ask if
Any step needs production access, live credentials or real money; the host cannot pass raw request bodies to the callback route; staging data would include real attendees; the sandbox webhook cannot reach staging.
