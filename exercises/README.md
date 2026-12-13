# Failure exercises

Perform only in the isolated lab, using synthetic data and reversible changes. For each exercise, record symptoms, hypothesis, logs/commands, root cause, fix, prevention and proof of recovery.

| Exercise | Target skill |
|---|---|
| Introduce failing unit test | CI quality gate |
| Break Dockerfile | Build logs and exit codes |
| Reference nonexistent image tag | Artifact traceability / ImagePullBackOff |
| Use wrong image architecture | Build platform diagnosis |
| Deny a narrowly scoped test IAM permission | Access debugging |
| Misconfigure application environment | CrashLoopBackOff and logs |
| Break Nginx upstream service name | Kubernetes DNS and service wiring |
| Make database temporarily unavailable | Dependency and readiness diagnosis |
| Supply invalid Helm values | Template validation |
| Deploy a broken app release | Smoke checks and rollback |
| Change disposable infrastructure outside Terraform | Drift detection |

Start with a known-good baseline. Never intentionally expose secrets or public endpoints, or perform destructive tests on shared or employer systems. Restore the lab after each exercise.
