# Deployment, integrations and operations — EventLoom

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, payment account, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded payment/ticket worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private attendee-export storage.
- One approved payment provider/hosted checkout with sandbox/live credentials and webhook (EL-01). One entrance device/browser per approved check-in point.
- Client organizer supplies capacity hold/reservation expiry/release/oversell rule (EL-02), QR payload/secret/format/rotation (EL-03), duplicate scan/entrance/connected-only rule (EL-04), refund/cancellation policy (EL-05), attendee export fields/consent/retention (EL-06), representative fixtures and acceptance signatory.
- The client pays payment-provider, hosting and transaction fees directly. No card handling, offline sync, resale or marketplace account is required.

## Provider-specific readiness

Close EL-01 to EL-06 before activation. Verify the payment provider in sandbox/test mode: hosted checkout, signed callback, amount/currency match, duplicate callback, refund/cancellation behavior and reservation expiry. Test QR generation and connected entrance scanning on the actual device. A provider failure must leave the purchase unverified and no ticket/check-in success may be fabricated.

## Environment separation

Use separate synthetic development, staging and production events, databases, payment modes and QR secrets. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TICKET_QR_SECRET` — application origin, PostgreSQL, organizer/entrance sessions and signed QR tickets.
- `PAYMENT_PROVIDER`, `PAYMENT_API_BASE_URL`, `PAYMENT_KEY_ID`, `PAYMENT_KEY_SECRET`, `PAYMENT_WEBHOOK_SECRET` — approved hosted checkout and callback verification.
- `EVENT_CAPACITY`, `RESERVATION_HOLD_SECONDS`, `RESERVATION_EXPIRY_RULE` — transactional capacity/hold behavior.
- `QR_ROTATION_RULE`, `CHECKIN_DUPLICATE_POLICY`, `CHECKIN_OFFLINE_POLICY=connected_only` — entrance behavior.
- `ATTENDEE_EXPORT_FIELDS`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit attendee/payment data, QR secrets, provider keys or session secrets. Use synthetic events/attendees until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed worker with `npm run worker`. Configure the payment sandbox webhook with raw-body signature verification. Run F1–F4 smoke and failure cases: capacity exhaustion, expired hold, denied/mismatched payment, duplicate callback/scan and unauthorized export.
4. Verify transactional capacity under concurrent reservations, provider-verified ticket issue, QR validation, one-time connected check-in, duplicate-scan response and attendee export. Confirm unverified/refunded purchases receive no valid ticket.
5. Deploy production only after client approval. Record version, migration, event/payment/QR versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client organizer/technical contact owns database/export backups, payment account recovery and attendee retention. Proposed baseline until EL-06/EL-07 close: daily encrypted PostgreSQL and export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Attendee/ticket/payment retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe checkout/callback failures, expired holds, oversell attempts, QR/check-in errors, export failures, database health and backup age. Alert through one client-approved channel without attendee/payment payloads or secrets. Track payment/hosting usage against the approved cap and pause ticket issue on repeated verification failure.

## Minimal incident runbook

- **Payment outage/expired credential:** pause checkout/ticket issue, preserve pending purchases, rotate/re-authorize and reconcile idempotently after recovery; verify no duplicate tickets.
- **Oversell/check-in incident:** pause sales/entrance scanning, preserve capacity/check-in evidence, correct the rule and reconcile affected attendees with the organizer.
- **Attendee/data exposure:** revoke affected sessions/exports/QR secrets as appropriate, stop public sharing, preserve sanitized evidence and notify the client owner.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
