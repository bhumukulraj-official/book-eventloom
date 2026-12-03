# ADR-001 — Next.js full-stack application with provider checkout

- **Status:** Accepted
- **Context:** EventLoom needs an organizer UI, public event page, buyer ticket view and entrance scanner for one event. Payment must be provider-hosted, not card handling in the app.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one provider-hosted checkout integration. Use a bounded worker for reservation expiry, verified ticket issuance and provider events. Use a browser-based QR scanner with manual reference fallback; no offline sync service.
- **Consequences:** One deployment fits ₹29,000. The client must approve provider, hosting and connected entrance devices. Offline scanning or a marketplace requires a new ADR and scope/price review.
