# Architecture — EventLoom

Status: proposed minimal design for the ₹29,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with one provider-hosted checkout and a bounded worker.** Modules: organizer identity/event setup → public event → transactional reservation/capacity hold → provider checkout/callback verification → signed QR ticket → connected entrance check-in → attendee export/refund decision → audit. Every mutation passes server-side validation and event-scope authorization. No card handling, offline sync, resale or marketplace module exists.

Data flow: published event → reservation/capacity hold → provider checkout → verified callback → ticket/QR → online check-in → export. Reservation expiry and provider processing are queued/retryable; event setup and check-in are synchronous. Provider failure leaves visible unverified state and no unpaid ticket.

## Conceptual data model and access

- `Event(id,businessId,title,description,startsAt,timeZone,venue,capacity,priceMinor,currency,salesWindow,status)` — Organizer read/write/publish; Buyer/Public read published fields; Entrance read assigned event.
- `Reservation(id,eventId,buyerRef,quantity,status,expiresAt,providerCheckoutRef,version)` — Organizer read; Buyer read/create own; Worker create/update. Capacity hold is transactional.
- `Ticket(id,eventId,reservationId,ticketNumber,qrTokenHash,status,issuedAt)` — Organizer read; Buyer read own; Entrance read/validate; Worker create. Unique QR/ticket identifier.
- `CheckIn(id,ticketId,eventId,operatorId,status,checkedInAt)` — Organizer/Entrance read/create for assigned event; Worker read. Unique successful check-in per ticket.
- `ProviderEvent(id,businessId,providerEventId,providerReference,payloadHash,processedAt)` — Worker create; unique provider event/reference.
- `RefundDecision(id,ticketId,status,reason,actor,createdAt)` — Organizer read/write; Buyer read own outcome; Entrance read admission status; Worker read.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Organizer read; service append. Redact buyer/provider fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. Capacity holds, provider references, ticket identifiers and successful check-ins have uniqueness/transaction guards. Exact constraints/retention are implemented after EL-01 to EL-07 close.

## State flow and invariants

`reserved → payment_pending → paid → issued → checked_in_or_cancelled`

- Checkout start creates `reserved` with expiry and a transactional capacity hold; provider checkout moves to `payment_pending`.
- Verified payment before expiry: `payment_pending → paid`; ticket issuance: `paid → issued` with unique QR. Expired/failed payment releases the hold under EL-02 and issues no ticket.
- Valid first scan: `issued → checked_in_or_cancelled` with `checked_in`; duplicate scan returns the existing result and never a second check-in.
- Refund/cancellation under EL-05: `issued/checked_in → checked_in_or_cancelled` with `cancelled` and the approved admission/refund outcome; capacity treatment follows EL-05.
- Duplicate provider callbacks and ticket/export retries are idempotent. Offline scanning is not supported; disconnected scans are not confirmed.

Reject invalid transitions and stale versions. Capacity is enforced transactionally. A failed provider action preserves retryable state and visible evidence.

## Security and privacy model

- Single-event scope. Every reservation, ticket, check-in and export query checks event/role ownership; public routes expose only published event fields.
- Use one maintained auth mechanism with secure sessions. Organizer manages event/refunds/exports; entrance only validates/checks in; buyer accesses only own ticket; worker cannot approve refunds.
- Verify payment callback signatures over the required payload and persist before acknowledging. Validate QR signatures, event/ticket status and export fields; parameterize database access.
- Store QR token hashes and minimal PII; use signed, unguessable, event/ticket-scoped payloads. Record audit for checkout, payment, issue, check-in, refund and denied attempts.
- Use provider test mode and synthetic buyers until production approval. Agree retention/backup and entrance connectivity before live sales.

## Product-specific safety / design decisions

- Capacity is transactionally held and never oversold.
- No ticket is issued before verified payment; unpaid/expired/mismatched payments issue none.
- A ticket has at most one successful check-in; duplicate/copied/refunded/cancelled tickets are rejected.
- Check-in is online only. No offline scan is represented as confirmed.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
