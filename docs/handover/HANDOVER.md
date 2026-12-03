# Handover — EventLoom

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹29,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for event/capacity, checkout, QR ticket and check-in/export |
| Live/staging application and worker | Not deployed | HTTPS URL, organizer/entrance access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Payment provider and credentials | Not configured | Client-owned hosted checkout, sandbox/live webhook evidence and rotated secrets |
| Entrance device/QR configuration | Not configured | Device/browser owner, QR secret custody and connected-only check |
| Private attendee export | Not configured | CSV sample, access policy and retention |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named organizer signatory and approval date |

## Product-specific artifacts to verify

- Capacity-limited event with transactional hold/expiry/release and oversell prevention under concurrent reservations.
- Provider-hosted checkout and signed callback evidence; unverified/mismatched/refunded purchases receive no valid ticket.
- Unique signed QR ticket and one-time connected check-in, including duplicate-scan response and entrance permissions.
- Attendee export with approved fields/consent/retention and export audit; refund/cancellation treatment is recorded.
- Permission evidence: buyer/entrance/worker cannot alter event/payment configuration or access other events' attendees.

## Open integration/compliance gates

- EL-01: payment provider, hosted checkout, credentials, webhook/signature and sandbox — Client organizer + provider — **Open — blocker**.
- EL-02: capacity hold, reservation expiry, release and oversell behavior — Client organizer + Studio lead — **Open — blocker**.
- EL-03: QR payload/secret/format, rotation and ticket privacy — Studio lead + Client organizer — **Open — blocker**.
- EL-04: duplicate scan response, entrance permissions and connected-only check-in — Client organizer — **Open — blocker**.
- EL-05: refund/cancellation policy, capacity treatment and provider refund handling — Client organizer — **Open — blocker**.
- EL-06: attendee export fields, buyer consent and retention — Client organizer — **Open — blocker**.
- EL-07: representative event/payment fixtures, acceptance signatory and provider test mode — Client owner — **Open — blocker**.
- EL-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, payment/QR configuration, synthetic fixtures, ticket/export samples and known limitations. Invite the client to its own hosting and payment provider rather than emailing passwords. Rotate temporary payment/QR/session secrets and remove developer access only after the client verifies checkout, ticket, check-in and restore. Confirm attendee/ticket/payment export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test mode, reservation/payment/ticket/check-in IDs, export checksum, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed EventLoom pilot for one capacity-limited paid event**. Do not call it built, payment-live or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed attendee/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm payment/capacity/QR/check-in/refund/export rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
