# Authentication

Core API uses short-lived JWT access tokens issued by the identity provider.

| Token | Lifetime | Notes |
|---|---|---|
| Access token | 15 minutes | Sent as `Authorization: Bearer` |
| Refresh token | 7 days | Rotated on every use |

Rate limits are applied per tenant; see `app/middleware/rate_limit.py`.
- 2026-11-18: Fixed an outdated link to the dashboard.

- 2026-11-25: Clarified the on-call handover steps.

- 2026-12-11: Updated the deployment notes after the last release.

- 2026-12-18: Clarified the on-call handover steps.

- 2026-12-23: Updated the deployment notes after the last release.
