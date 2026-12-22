# Runbook: Database Migrations

## Applying a migration in production

1. Confirm the migration has been reviewed and tested against a staging snapshot.
2. Take a manual RDS snapshot before applying (see infra repo's `snapshot.tf` for the on-demand snapshot module).
3. Run `alembic upgrade head` from a bastion host with the prod `DATABASE_URL` set.
4. Watch the `core-api` error rate dashboard for 15 minutes after the migration completes.

## Rolling back

Alembic migrations in this repo are written to support `alembic downgrade -1`. Only use this for migrations that haven't yet been followed by a dependent code deploy.

- 2026-11-19: Fixed an outdated link to the dashboard.

- 2026-11-20: Added a troubleshooting tip for local setup.

- 2026-11-25: Documented the new environment variable.

- 2026-12-14: Updated the deployment notes after the last release.

- 2026-12-20: Fixed an outdated link to the dashboard.

- 2026-12-22: Fixed an outdated link to the dashboard.
