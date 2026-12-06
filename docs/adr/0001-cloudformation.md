# 0001. CloudFormation rather than CDK or Terraform

- **Status:** Accepted
- **Date:** 12 November 2026

## Context

The platform is eleven stack templates in two Regions, deployed from a laptop and from GitHub Actions. I wanted CI to deploy without holding broad AWS permissions, and nothing outside AWS to store or protect.

## Decision

Plain CloudFormation templates in YAML (`infra/templates/`), deployed by one script, `scripts/deploy.sh`, from the laptop and from CI alike.

## Consequences

- Deploying needs only the AWS CLI. There is no state file to store, lock and protect, because CloudFormation keeps the state.
- A CloudFormation execution role lets CI deploy without holding the permissions itself. The GitHub role can only create change sets with that role (README, [CI/CD and deploy access](../../README.md#cicd-and-deploy-access-cicdyaml-githubworkflows-scripts)).
- Rollback on a failed create or update is built in. The deploy sessions used it many times, including after every Free plan refusal.
- YAML is a weaker language than TypeScript or HCL. Choosing a `DeletionPolicy` from a parameter needed the `AWS::LanguageExtensions` transform, which then needed its own IAM permission and broke `update-stack --use-previous-template` (bugs 5 and 7 in the [write-up](../write-up.md#bugs-that-only-a-real-deploy-found)).
- Feedback is slow. A failed RDS create takes 10 minutes or more to roll back, and two Free plan refusals each cost about 11 minutes.
