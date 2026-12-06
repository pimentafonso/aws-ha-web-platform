# 0002. The service signs in to PostgreSQL with IAM

- **Status:** Superseded by [0003](0003-database-sign-in-options.md) on 18 November 2026
- **Date:** 13 November 2026

## Context

The API needs a database login. RDS manages the master password and rotates it every 7 days, but ECS only injects secrets when a task starts, so a service holding a rotated password breaks until its tasks restart. I also wanted no long-lived secret in the service at all.

## Decision

The API connects as `notes_app`, a user that can read and write rows in the app's tables but not change the schema, with IAM database authentication. For each new connection it signs a 15-minute token with the task role's credentials. The task role can do exactly one thing: `rds-db:connect` as that user on that instance. TLS is required. Only the one-off migration task reads the master secret.

## Consequences

Expected:

- No password in the service, and no rotation problem.
- The first IAM-authenticated connection from a new task took 7.2 to 7.4 s, longer than the original 5 s connect timeout. The app now opens it at start-up, with a 10 s timeout.

Found by deploying, on 17 November 2026:

- **IAM sign-in failed on the new primary after a Multi-AZ failover.** RDS reported the failover complete in 29 s, but the new primary's IAM authentication service refused connections and then rejected valid tokens. Database requests failed for about 6 minutes. A second run failed the same way for 11 to 14 minutes. Logins waiting on it filled the connection slots.
- I cannot predict how long it lasts, so I cannot plan around it. That is why this decision was replaced.

Timelines and logs: [measurements.md, session 3](../measurements.md#session-3-prod-and-failover-tests-17-november-2026) and [session 4](../measurements.md#session-4-prod-again-for-the-dashboard-and-a-second-rds-failover-17-november-2026).
