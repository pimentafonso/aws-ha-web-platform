# 0004. A NAT instance in dev, managed NAT Gateways in prod

- **Status:** Accepted
- **Date:** 13 November 2026

## Context

Fargate tasks in the private-app subnets need outbound access to AWS APIs and the internet. A managed NAT Gateway costs $0.048/hour plus $0.048 per GB processed, and prod wants one per AZ. Dev only carries my test traffic and is torn down after each session.

## Decision

`NatMode` and `NatCount` in the network stack:

- **Prod:** two managed NAT Gateways, one per AZ, so losing an AZ only affects that AZ.
- **Dev:** one NAT instance on Amazon Linux 2023, doing NAT with a single iptables `MASQUERADE` rule. It has no SSH key and no inbound SSH, IMDSv2 only and an encrypted disk, and I reach it through SSM Session Manager.

Each private-app subnet has its own route table in every mode, so switching modes or counts only changes route targets.

## Consequences

- A `t4g.nano` instance costs $0.0046/hour plus $0.70 a month for its disk, with no per-GB charge. The Free plan refuses instance types outside the Free Tier, so dev actually runs a `t4g.micro` ($0.0092/hour).
- Either way, each NAT needs a public IPv4 address at $0.005/hour, the largest part of dev's network cost.
- What I give up in dev:
  - The instance does not heal itself. If it fails, private subnets lose outbound access until I replace it. Routes point at a fixed network interface, so a replacement only needs that interface reattached.
  - Its bandwidth is that of a `t4g.micro`, plenty for test traffic.
  - I own its OS patching.
