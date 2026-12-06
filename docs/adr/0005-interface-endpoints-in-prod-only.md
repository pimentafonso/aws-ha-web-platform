# 0005. Interface endpoints in prod only

- **Status:** Accepted
- **Date:** 13 November 2026

## Context

Fargate needs four AWS APIs: ECR (`ecr.api`, `ecr.dkr`), CloudWatch Logs and Secrets Manager. It can reach them through NAT or through interface endpoints. Four endpoints in two AZs cost 8 × $0.011 = $0.088/hour (about $64 a month), plus $0.01 per GB.

## Decision

- **Everywhere:** the S3 gateway endpoint. It is free, and ECR stores image layers in S3, so image pulls skip NAT's per-GB charge. Its policy allows only `s3:GetObject` on the Region's ECR layer bucket.
- **Prod only:** the four interface endpoints (`EnableInterfaceEndpoints`).

## Consequences

- **On cost alone, the endpoints do not pay off here.** They save $0.048 − $0.01 = $0.038 per GB against NAT Gateway processing, so they cover their $64 a month only above roughly 1.7 TB a month, far beyond this project's traffic.
- In dev they would add cost and remove nothing: the NAT instance that dev needs anyway already reaches those APIs, with no per-GB charge.
- I enable them in prod for a reason other than cost: image pulls, secret retrieval and log delivery stay on the AWS network and keep working if NAT fails.
