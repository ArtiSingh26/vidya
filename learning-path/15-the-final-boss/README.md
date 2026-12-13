# 15 — The final boss

[Course home](../README.md) · [Previous](../14-break-it-fix-it/README.md)

Demonstrate the full delivery lifecycle and clean up.

## Your mission

1. Ask a collaborator to raise a harmless application PR. Review the CI logs and approve only after checks pass.
2. Merge it, trace the commit to an immutable ECR artifact and the deployed Helm release. Demonstrate CRUD.
3. Repeat with the other application and show that the releases are independent.
4. Demonstrate a rollback and explain the infrastructure and application lifecycles.
5. Record a short architecture walkthrough, screenshots with secrets redacted, incident notes and actual cost.
6. Stop or tear down the lab after review. Back up any wanted data; inspect terraform plan -destroy before any authorised destroy. Retain protected remote state until cleanup is verified. Review ECR, EBS, IPs, S3 and billing for leftovers.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# Read-only checks before deciding on cleanup
terraform state list
terraform plan -destroy
# Review the plan and back up data before any approved destroy.
# Never delete the remote state bucket before managing dependent resources.
```

## Ask your AI mentor

> Act as a reviewer for my final CI engineering demonstration. Ask me to explain every handoff from PR to running pod and diagnose a simulated failure. I'll share links to commits and redacted evidence from GitHub, Harness, AWS and my terminal. Check the evidence against the project acceptance criteria and flag anything that is unverified. Help me prepare a copyable PROGRESS.md update, review cloud costs and prepare a safe cleanup plan. I will perform any approved cleanup myself; don't destroy anything without my approval.

## Checkpoint

Update PROGRESS.md with evidence for all completed milestones, list remaining gaps, and document actual costs and cleanup. Decide what to learn next only after reviewing the core skills.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../14-break-it-fix-it/README.md)
