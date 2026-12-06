# Architecture decision records

The decisions a reviewer is most likely to question, one per file: the context, what I chose, what it costs me, and how it held up when deployed. The rest are shorter bullets under [Design decisions and trade-offs](../../README.md#design-decisions-and-trade-offs) in the README.

Each record keeps the date I decided. A record that was later reversed stays, marked *Superseded*, with a link to the one that replaced it.

| # | Decision | Status |
|---|---|---|
| [0001](0001-cloudformation.md) | CloudFormation rather than CDK or Terraform | Accepted |
| [0002](0002-iam-database-authentication.md) | The service signs in to PostgreSQL with IAM | Superseded by 0003 |
| [0003](0003-database-sign-in-options.md) | Database sign-in: RDS Proxy by design, a password where the account refuses the proxy | Accepted |
| [0004](0004-nat-instance-in-dev.md) | A NAT instance in dev, managed NAT Gateways in prod | Accepted |
| [0005](0005-interface-endpoints-in-prod-only.md) | Interface endpoints in prod only | Accepted |
| [0006](0006-three-edge-stacks.md) | Three edge stacks across two Regions | Accepted |
| [0007](0007-account-level-security-stack.md) | CloudTrail and GuardDuty per account, not per environment | Accepted |
| [0008](0008-valkey.md) | ElastiCache for Valkey rather than Redis OSS | Accepted |

Prices are AWS list prices for eu-west-1, taken from the AWS Price List on 13 November 2026 unless stated.
