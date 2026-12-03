# Testing and acceptance — EventLoom

Status: **cases defined; execution not yet recorded**. Use an approved payment sandbox, synthetic event/buyers and entrance devices. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| EL-F1-P / EL-F1-F | Capacity-limited event | **Pass:** the organizer publishes one valid event with capacity, price, sales window and approved public fields. | **Fail:** invalid capacity/price/date leaves the event unpublished; buyer/entrance/anonymous cannot edit; cross-organizer access is denied. |
| EL-F2-P / EL-F2-F | Checkout/reservation | **Pass:** a buyer starts provider-hosted checkout and receives a time-limited reservation with the correct amount/currency and capacity hold. | **Fail:** sold-out/closed event, provider outage or capacity race creates no valid ticket and shows retry/sold-out state; buyer cannot set amount/confirm payment. |
| EL-F3-P / EL-F3-F | Verified payment/QR ticket | **Pass:** a valid sandbox callback for the reservation issues one unique signed QR ticket with minimal PII. | **Fail:** invalid signature, amount/currency mismatch, duplicate reference or expired reservation issues no ticket and no false paid state; buyer/entrance cannot mark paid/issue. |
| EL-F4-P / EL-F4-F | Check-in/export | **Pass:** the first valid scan records one check-in with operator/timestamp; organizer exports approved attendee fields. | **Fail:** duplicate/invalid/refunded/cancelled ticket is rejected without changing the first check-in; disconnected scan is not confirmed; entrance cannot export unless granted; anonymous/cross-event access is denied. |

## Capacity, payment and check-in checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including expiry/release, refund/cancellation and duplicate scans.
- Run concurrent checkout attempts at the last capacity unit and confirm no oversell; verify expired holds release under EL-02.
- Replay provider callbacks and ticket/export retries; confirm one payment/ticket/check-in and no duplicate export side effects.
- Test QR tampering, cross-event QR, copied QR, refund after issue and check-in after cancellation.

## Security and operational checks

- Buyer sees only own ticket; entrance sees only check-in functions; public sees only published event fields; worker cannot approve refunds.
- QR payloads, logs and exports contain no unnecessary PII/provider secrets; retention and formula escaping are verified.
- Staging smoke, backup restore and one representative event/checkout/payment/ticket/check-in/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, oversell, unpaid-ticket, duplicate-check-in or data-loss defect is accepted. The organizer approves F1–F4, provider/capacity/QR/refund/export rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Capacity/payment evidence | Capacity/hold/expiry, provider reference, verification and ticket ID |
| Check-in/export evidence | QR validation, first/duplicate scan result and export fields/retry |
| Handover | Accepted limitations, retention owner and client signatory |
