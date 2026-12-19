# Outbound webhooks

Order state changes are delivered to registered endpoints.

- Signed with HMAC-SHA256 (`X-BrightLoop-Signature`)
- Retried with exponential backoff for up to 24 hours
- Endpoints that fail 50 consecutive deliveries are disabled automatically
- 2026-11-16: Updated the deployment notes after the last release.

- 2026-11-23: Fixed an outdated link to the dashboard.

- 2026-11-24: Fixed an outdated link to the dashboard.

- 2026-11-26: Updated the deployment notes after the last release.

- 2026-12-05: Updated the deployment notes after the last release.

- 2026-12-14: Added a troubleshooting tip for local setup.

- 2026-12-19: Clarified the on-call handover steps.
