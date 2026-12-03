# Integration contract — Payment provider (EventLoom)

Status: **proposed; provider and sandbox/live access not yet confirmed**. Owner: Client organizer + Studio lead. Close EL-01 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved provider-hosted checkout; outbound checkout creation and inbound payment callback/webhook. No card data touches EventLoom. |
| Sandbox vs live | Provider test mode and synthetic buyers first; live only after client approval and a low-value production smoke if approved. |
| Credentials / scopes | Server-side secret reference with minimum checkout/refund-read scopes required; rotate at handover. Refund execution remains manual unless separately scoped. |
| Webhook/callback | Verify signature over the required raw payload, validate event/type/amount/currency/reservation, reject stale/replayed events and persist before acknowledging. |
| Idempotency | Unique provider payment/reference and provider event ID; replay returns the existing reservation/ticket and cannot issue a second ticket. |
| Failure / timeout | Provider unavailable, invalid signature, mismatch, timeout or rate limit leaves visible unverified/retry state and issues no ticket. |
| Retry | Bounded backoff for transient provider/API failures; permanent failures stop for organizer review. Reservation expiry/release follows EL-02. |
| Refunds | Refund/cancellation policy and capacity treatment follow EL-05; provider refund execution is not implied by the app. |
| Data limits | Store only approved buyer/ticket fields; attendee export and QR payload exclude unnecessary PII and follow EL-03/EL-06. |
