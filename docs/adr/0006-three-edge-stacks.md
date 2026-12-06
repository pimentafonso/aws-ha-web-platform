# 0006. Three edge stacks across two Regions

- **Status:** Accepted
- **Date:** 13 November 2026

## Context

Everything runs in eu-west-1, but CloudFront only accepts a viewer certificate from ACM in us-east-1, and a WAF web ACL with `CLOUDFRONT` scope must be created there too. CloudFormation exports cannot be imported across Regions. The distribution also needs the secret `X-Origin-Verify` header value, which lives in Secrets Manager in eu-west-1.

## Decision

Three stacks:

- **`edge-global`, us-east-1:** only the certificate and the web ACL, plus WAF's log group, which must be in the web ACL's Region.
- **`dns`, eu-west-1:** the hosted zone for a delegated subdomain, `platform.<domain>`. The parent domain stays at its own DNS provider.
- **`edge`, eu-west-1:** the distribution, the static bucket and the DNS records. CloudFront is global, so a eu-west-1 stack can create the distribution and read the origin-header secret with a dynamic reference.

`scripts/deploy.sh` passes the certificate ARN, web ACL ARN and hosted zone id between Regions. None of them is secret.

## Consequences

- The secret never leaves eu-west-1, so it needs no replica (which would cost $0.40 a month).
- The deploy script, not CloudFormation, wires the Regions together, so deploy order matters and is encoded in the script.
- WAF logs need their own KMS key in us-east-1 ($1 a month), because the eu-west-1 logs key cannot be used across Regions.
- Dev has no domain and no WAF, so in dev only the `edge` stack deploys, with CloudFront's default certificate.
