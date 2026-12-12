---
name: Infrastructure Code
description: "Use when creating or changing infrastructure as code (AWS CDK or Terraform), deployment configuration, or deployment packaging for the cloud deployment lane."
applyTo: "infra/**"
---

# Infrastructure Code Rules

- Write the resource list in `docs/delivery/deployment-plan.md` before writing code for it. Change these files only in the `Cloud Engineer` lane, after 設計 is `仮完了` or `完了`, and only for resources in that list.
- Implement the hosting choice in the ADR. A different service, size tier, or region is an architecture change that goes back to the Lead.
- Use AWS CDK in TypeScript unless the ADR names Terraform. Keep one stack, or one Terraform state, per project and environment. Use the region the ADR records, `ap-northeast-1` by default.
- Parameterize the environment name and region. Tag every resource with `Project` and `Environment`, for example with `Tags.of(app).add()` in CDK or `default_tags` in Terraform.
- Keep secrets out of code, `cdk.json`, CDK context, and `*.tfvars` files. Put a value that must stay secret in AWS Secrets Manager or SSM Parameter Store, or supply it at deploy time.
- Give the app its own IAM role with least-privileged actions on specific resource ARNs. Avoid `*` actions and resources; when a service has no resource-level permission, record why. Never attach broad managed policies such as `AdministratorAccess`, `PowerUserAccess`, or `IAMFullAccess`, and never create IAM users or access keys.
- Encrypt stored data and block public access to S3 buckets.
- Use the lowest-cost or free option that meets the ADR, and avoid optional resources the primary flow does not need.
- Set an explicit removal policy for every resource that stores data, and record which resources cleanup leaves behind. CDK keeps S3 buckets and DynamoDB tables by default.
- Validate before any deployment with `cdk synth` and `cdk diff`, or `terraform validate` and `terraform plan`. Record the commands and actual results in `deployment-plan.md`.
- Never add commands that change or delete resources outside the project's dedicated stack, or that delete resources inside it. Updates and redeploys of the planned resources are allowed. The only planned step outside the stack is the first `cdk bootstrap` in an account and region, within `artifact-workflow` > `Cloud Deployment Lane`.
- Access to an existing resource that the kickoff named, within `artifact-workflow` > `Cloud Deployment Lane`: reference it read-only (for example `Bucket.fromBucketArn` in CDK or a `data` source in Terraform), grant least-privileged actions on that resource's ARN only through the app IAM role in the dedicated stack, and never change that resource, its resource-based policy (such as a bucket policy or KMS key policy), or other identities' permissions.
- Commit no `cdk.out/`, `.terraform/`, or Terraform state files.
