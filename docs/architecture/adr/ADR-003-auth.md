# ADR-003 — Organizer, buyer and entrance authorization

- **Status:** Accepted
- **Context:** Organizers configure/export, buyers access only their own tickets, and entrance operators need check-in without full admin rights.
- **Decision:** Use one maintained authentication mechanism with secure sessions and event-scoped authorization. Organizer manages event/refunds/exports. Buyer receives a secure ticket capability or authenticated access to only their ticket. Entrance operator may validate/check in only for the assigned event. Worker may verify/issue but cannot approve refunds. Public routes expose only published event fields.
- **Consequences:** No public attendee list or cross-event access is built. The client must own operator provisioning/offboarding. Multi-organizer access needs a new ADR and price.
