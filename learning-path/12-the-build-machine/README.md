# 12 — The build machine

[Course home](../README.md) · [Previous](../11-harness-control-room/README.md) · [Next](../13-the-release-train/README.md)

Create independent CI pipelines for Karya and Rupa.

## Your mission

1. Build Karya CI first: checkout, install pinned dependencies, run pytest and publish test reports where supported.
2. Configure PostgreSQL test service if integration tests require it. Use disposable credentials and wait for readiness.
3. Build the image only after tests pass, tag by commit SHA, scan where supported and push to ECR on approved main builds. Avoid permanent AWS keys; use supported temporary credentials/role-based authentication.
4. Add a PR trigger for tests and a main trigger for publishing. PR builds must not receive production secrets or deploy.
5. Repeat for Rupa using syntax/static checks and a container test. Configure the two repositories independently.
6. Protect main with required checks where supported. Introduce a failing test and confirm it blocks release. Then investigate reusable pipeline steps.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# Example CI test commands (from Karya checkout)
python -m pip install -r requirements.txt
mkdir -p reports
python -m pytest --junitxml=reports/junit.xml
# On successful main build:
# tag the image using the checked-out commit SHA.
# Push once and record the resulting digest.
```

## Ask your AI mentor

> Help me build Karya CI in Harness stage by stage. Guide me through the browser interface or show exact supported YAML edits with their Setu file paths. Ask me for the existing pipeline configuration and relevant Karya files if you cannot read them. I'll run each pipeline and share its redacted logs and test results. Explain checkout, runner image, dependency installation, test reporting, exit codes, image tags, caching and artifact digests. Verify actual Harness syntax against my account and docs. Once Karya works, give me a challenge to implement Rupa CI myself.

## Checkpoint

Show two successful independent pipelines, test reports, immutable ECR artifacts and a failed PR test that never publishes or deploys. Record commit-to-image traceability.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../11-harness-control-room/README.md) · [Next](../13-the-release-train/README.md)
