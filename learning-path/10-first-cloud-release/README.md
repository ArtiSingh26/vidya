# 10 — First cloud release

[Course home](../README.md) · [Previous](../09-terraform-foundry/README.md) · [Next](../11-harness-control-room/README.md)

Deploy manually once before automating.

## Your mission

1. Verify K3s on EC2 and connect through the approved access path; keep kubeconfig private and Kubernetes API restricted.
2. Build both images for the actual EC2 CPU architecture. Authenticate to ECR using approved temporary AWS identity, tag and push unique versions.
3. Configure K3s private ECR image pull authentication using a supported credential mechanism; if using a temporary imagePullSecret for the lab, document expiry and renewal before later deployments. Give permissions only to required repos.
4. Create the database Secret outside Git, deploy PostgreSQL chart, apply migrations, deploy Karya and Rupa using ECR image values.
5. Port-forward Rupa via authenticated access and run smoke tests. Verify readiness, logs, tasks and storage.
6. Stop the EC2 instance after practice if not needed; consider that storage and other resources continue billing.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# Example ECR login, replace placeholders locally
aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.eu-west-1.amazonaws.com
# Tag and push a unique build, not latest:
# docker tag karya:dev REGISTRY/karya:manual-001
# docker push REGISTRY/karya:manual-001
```

## Ask your AI mentor

> Guide me through a manual deployment to the actual AWS infrastructure I created. Ask for the relevant non-sensitive resource details and chart values; don't assume access to my AWS account or local cluster. Check CPU architecture, private ECR pulls, secret injection and migrations. Give me exact commands with clearly marked placeholders, working directories and verification steps. I'll execute them and share redacted output. Don't expose public app ports or ask for credentials.

## Checkpoint

Trace a manually built image to ECR and a running pod, then show working CRUD via port-forward. Explain what happens when registry credentials expire and how to renew them.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../09-terraform-foundry/README.md) · [Next](../11-harness-control-room/README.md)
