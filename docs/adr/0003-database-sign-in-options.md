# 0003. Database sign-in: RDS Proxy by design, a password where the account refuses the proxy

- **Status:** Accepted. Supersedes [0002](0002-iam-database-authentication.md).
- **Date:** 18 November 2026

## Context

With IAM sign-in, two forced Multi-AZ failovers cost 6 and 11-14 minutes of database errors, against 29 and 48 s for RDS itself ([0002](0002-iam-database-authentication.md)). Multi-AZ exists for exactly that event. I wanted to keep the service free of long-lived secrets if I could, but not at that price.

## Decision

The data and compute stacks take `DbAppAuth`, which chooses one of three sign-ins:

| Value | Service signs in to | With | Secret in the service |
|---|---|---|---|
| `iam` | PostgreSQL | 15-minute IAM token | None |
| `password` | PostgreSQL | Generated password, injected by ECS from Secrets Manager | A password |
| `proxy` | RDS Proxy | 15-minute IAM token; the proxy uses the password | None |

- **Design: `proxy`.** Prod's parameter files select it. The proxy takes the IAM sign-ins, so the instance's IAM check is out of the path, and it holds the database connections across a failover.
- **On my account: `password`.** The AWS Free plan refused to create the proxy (*"This feature isn't available with free plan accounts"*), so I deploy prod with `DB_APP_AUTH=password`, like the other Free plan overrides.

## Consequences

- **Measured with `password`:** on a Multi-AZ dev database on 18 November 2026, two forced failovers cost the app **23 s and 22 s** of errors (RDS: 35 s and 45 s). No sign-in failed.
- What remains is the endpoint's DNS moving: for about 20 s the app still tried the old primary and got `ECONNREFUSED`. RDS Proxy should hide that too.
- The service now holds a password. Only the service's execution role and the migration task can read it, and it is encrypted with the data key, but it is **not rotated automatically yet**.
- `proxy` is written and linted but **not measured**. Its claims above are what it is for, not what I saw.

Details: [measurements.md, session 5](../measurements.md#session-5-fixing-the-database-failover-18-november-2026).
