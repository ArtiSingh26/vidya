# 14 — Break it, fix it

[Course home](../README.md) · [Previous](../13-the-release-train/README.md) · [Next](../15-the-final-boss/README.md)

Practise troubleshooting like a CI engineer.

## Your mission

1. Establish a healthy lab and note release versions.
2. Pick one reversible challenge from [these troubleshooting challenges](exercises.md), starting with a failing test or bad image tag.
3. Write the symptom and hypothesis before changing anything else.
4. Inspect the relevant pipeline logs, pod events, application logs, service selectors or Terraform plan.
5. Fix the root cause, rerun verification and restore baseline.
6. Repeat for a networking fault, IAM denial and Helm rollback. Keep everything in the isolated lab.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
kubectl -n shilpa get pods,svc,pvc
kubectl -n shilpa describe pod POD_NAME
kubectl -n shilpa logs POD_NAME
kubectl -n shilpa logs POD_NAME --previous
kubectl -n shilpa get events --sort-by=.metadata.creationTimestamp
helm -n shilpa history karya
# --previous only works when a previous container instance exists.
```

## Ask your AI mentor

> Give me one safe troubleshooting challenge from Vidya without telling me the answer. I am operating the lab myself while chatting with you in my browser. Let me form a hypothesis and ask me for specific redacted evidence, such as a log excerpt, command output or screenshot. Give me diagnostic commands with their context and provide hints only as needed. Do not claim to have inspected my local machine. After I verify recovery, help me write a short incident note with root cause, prevention and proof of fix.

## Checkpoint

Complete at least five different failure exercises and explain the diagnostic sequence in your own words. Never expose secrets or test against work systems.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../13-the-release-train/README.md) · [Next](../15-the-final-boss/README.md)
