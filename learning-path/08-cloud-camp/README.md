# 08 — Cloud camp

[Course home](../README.md) · [Previous](../07-helm-magic/README.md) · [Next](../09-terraform-foundry/README.md)

Understand AWS and costs before creating resources.

Start with [the Shilpa cost estimate](../../COSTS.md). Recheck the assumptions and current prices before approving any resources.

## Your mission

1. Set up a personal AWS account only if authorised; enable MFA and avoid root credentials for routine work.
2. Choose eu-west-1 as the proposed region. Review current EC2, EBS, public IPv4, ECR and S3 prices. Create budget alerts; they aren't hard caps.
3. Configure approved temporary CLI authentication (e.g. IAM Identity Center where available). Do not create permanent access keys merely for convenience.
4. Draw the network: one VPC, subnet, internet gateway and tightly restricted security group. No NAT gateway or public application endpoints.
5. Decide the instance architecture, memory and access approach. Check K3s and Harness delegate requirements; consider 4 GB or more only after cost review.
6. Learn the difference between ECR repositories, EC2 instances and S3 buckets. No EC2 provisioning in this chapter.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
aws sts get-caller-identity
aws configure list
aws ec2 describe-availability-zones --region eu-west-1
# Do not share account identifiers or credentials in public notes.
```

## Ask your AI mentor

> Walk me through AWS account safety and the smallest cloud design for Shilpa. I'll use the AWS console in my browser and run AWS CLI commands myself. Tell me which pages or settings to open, what to select and how to verify it. Check current Ireland region pricing and Harness delegate requirements before recommending an instance. Explain IAM, VPC, subnet, security group, ECR, EBS and S3 in plain English. Ask for redacted screenshots if the console differs. Do not create or instruct me to create paid resources without reviewing costs and getting my approval.

## Checkpoint

Explain the expected cost when the instance is on versus stopped, show authenticated CLI access privately, and record a cost estimate and cleanup plan.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../07-helm-magic/README.md) · [Next](../09-terraform-foundry/README.md)
