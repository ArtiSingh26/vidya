# 11 — Harness control room

[Course home](../README.md) · [Previous](../10-first-cloud-release/README.md) · [Next](../12-the-build-machine/README.md)

Set up CI execution and understand the moving parts.

## Your mission

1. Check the current Harness free tier, CI build infrastructure, connectors, delegate requirements and available deployment types.
2. Create a Harness project with a personal account. Connect the GitHub repos with minimal required access and configure source-controlled pipeline definitions in Setu where supported.
3. Decide where CI jobs run and where the CD delegate runs. Do not assume a stopped EC2 or 4 GB node can host all workloads.
4. Bootstrap a delegate in an approved location if required; use secret references, restrict privileges and confirm connectivity.
5. Create a tiny manually triggered pipeline that checks out Karya and runs a harmless shell command. Inspect logs and execution details.
6. Document connectors, permissions and execution environment without secrets.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# First run step: a simple shell command
pwd
git rev-parse --short HEAD
python --version
# Run only in an execution image containing Git and Python.
```

## Ask your AI mentor

> Act as my Harness tutor. Check official current documentation and my available plan before guiding me through project setup, GitHub connectors, CI execution and delegate bootstrap. Explain control plane versus runner/delegate. Start with a simple checkout pipeline, no AWS writes. Show the YAML exported by my actual Harness configuration rather than inventing fields.

## Checkpoint

Run a successful checkout pipeline and explain where each command executed. Record any plan limitations and estimated delegate cost.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../10-first-cloud-release/README.md) · [Next](../12-the-build-machine/README.md)
