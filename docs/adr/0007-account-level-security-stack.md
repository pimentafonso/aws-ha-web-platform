# 0007. CloudTrail and GuardDuty per account, not per environment

- **Status:** Accepted
- **Date:** 13 November 2026

## Context

Dev and prod share one AWS account. A CloudTrail trail and a GuardDuty detector are account services: a second trail bills a second copy of every management event ($0.00002 each), and GuardDuty allows one detector per Region anyway.

## Decision

`security.yaml` is deployed once for the account, not per environment. One trail records management events in every Region, with log file validation, into an audit bucket encrypted with its own KMS key. The bucket and key are retained if the stack is deleted. The deploy execution roles are explicitly denied the audit bucket, CloudTrail and GuardDuty.

## Consequences

- The account stack stays up between sessions, by design. Its billed cost is about $1.12 a month, nearly all of it the audit KMS key ([measurements.md](../measurements.md#spend-read-from-aws-billing-on-6-december-2026)).
- One environment's teardown cannot remove the audit trail the other relies on.
- The two environments are not isolated from each other at account level. Separate accounts under AWS Organizations would do that, but enabling Organizations would have ended the Free plan and its credits.
- **GuardDuty is not running.** The Free plan refuses it (`SubscriptionRequiredException`), so I deploy with `GUARDDUTY=disabled`. Its configuration, alerting and charge are untested.
