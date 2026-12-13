# 13 — The release train

[Course home](../README.md) · [Previous](../12-the-build-machine/README.md) · [Next](../14-break-it-fix-it/README.md)

Automate delivery with Harness and Helm.

## Your mission

1. Define CD services and a single dev environment in Harness. Connect the K3s runtime using an approved delegate and least-privilege credentials.
2. Select the exact image tag/digest produced by CI; do not rebuild during CD. Keep deployment config in Setu.
3. Configure Helm release upgrade with readiness checks and bounded timeout; use the supported Harness deployment integration or a verified Helm execution step.
4. Ensure database deployment and migrations are handled separately; avoid automatic destructive migrations.
5. Add a smoke test from an execution location that can access the private service. Test create/list/complete/delete with a uniquely named dummy task and cleanup.
6. Deploy a bad Rupa version in the lab, observe failure and restore the previous release. Distinguish Helm rollback from database rollback.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# Illustrative Helm command, executed from Setu with authorised cluster access.
# Confirm the target context and existing shilpa namespace first.
# RUPA_REPOSITORY and IMAGE_TAG must refer to the approved CI artifact.
helm upgrade --install rupa ./helm/rupa \
  --namespace shilpa \
  --set image.repository="$RUPA_REPOSITORY" \
  --set-string image.tag="$IMAGE_TAG" \
  --wait --timeout 5m
# Check the actual release before choosing a rollback revision. Helm --wait is not an application smoke test.
helm -n shilpa history rupa
```

## Ask your AI mentor

> Help me implement Harness CD using my exact CI artifact and Helm charts. Ask for the relevant chart values, image reference and redacted pipeline configuration rather than assuming access to my runtime. Walk me through the browser settings for services, environments, delegate permissions, artifact selection, deployment verification and rollback. Give me any commands or YAML changes to apply myself and wait for my reported result. Show how to run smoke tests privately. Don't guess Harness YAML; use the supported configuration for my account.

## Checkpoint

Merge a small Rupa change and trace it through CI, ECR and CD. Repeat independently for Karya. Prove a failed release can be rolled back and data remains intact.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../12-the-build-machine/README.md) · [Next](../14-break-it-fix-it/README.md)
