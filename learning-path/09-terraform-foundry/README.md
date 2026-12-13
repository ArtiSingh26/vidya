# 09 — Terraform foundry

[Course home](../README.md) · [Previous](../08-cloud-camp/README.md) · [Next](../10-first-cloud-release/README.md)

Build the infrastructure as code.

## Your mission

1. In adhara add .gitignore for .terraform/, state, plans and secret tfvars; commit .terraform.lock.hcl.
2. Bootstrap an encrypted, versioned S3 state bucket with public access blocked and supported locking (e.g. use_lockfile with a compatible Terraform version). Keep bootstrap lifecycle separate.
3. Start with provider, variables, outputs and two ECR repositories. Set lifecycle retention and review plan.
4. Add VPC/subnet/route, security group, IAM role/instance profile and EC2 with suitable EBS storage. Use a supported OS and restricted access, preferably SSM if feasible.
5. Add an auditable K3s bootstrap script/user data with pinned version and unnecessary ingress/load-balancer components disabled. Avoid credentials in user data or outputs.
6. Format, validate, plan, inspect cost and permissions, then apply only with approval. Verify access. Learn safe stop and destroy; protect state and database data separately.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```hcl
# ecr.tf — example, within a configured AWS provider
resource "aws_ecr_repository" "karya" {
  name                 = "karya"
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration {
    scan_on_push = true
  }
}
# Repeat for rupa, then add lifecycle policies.
```

## Ask your AI mentor

> Guide me through Adhara one Terraform resource group at a time. Start with remote state bootstrap, explain state and locking, then ECR, networking, IAM and EC2. Show complete files for the current step, but do not apply without my approval. Explain plan changes and cost before proceeding.

## Checkpoint

terraform fmt -check, terraform validate and a reviewed plan. After authorised apply, verify the resources and cluster access. Record state recovery and cleanup steps. Never publish plan or state files.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../08-cloud-camp/README.md) · [Next](../10-first-cloud-release/README.md)
