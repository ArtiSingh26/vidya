# Things to break and fix

Once the system works, deliberately introduce small problems and practise working out what happened. This is a chance to get comfortable with the sorts of failures that happen in CI and deployments.

| Try this | What you'll learn |
|---|---|
| Make a unit test fail | How CI quality gates stop a bad build |
| Break a Dockerfile | Reading build logs and exit codes |
| Use an image tag that doesn't exist | Artifact traceability and ImagePullBackOff |
| Use an image built for the wrong architecture | Diagnosing platform mismatches |
| Deny a narrowly scoped test IAM permission | Investigating access errors |
| Set an incorrect application environment variable | Diagnosing CrashLoopBackOff and reading logs |
| Break the Nginx upstream service name | Kubernetes DNS and service connectivity |
| Temporarily stop the database | Dependency and readiness problems |
| Give Helm invalid values | Validating deployment templates |
| Deploy a broken app release | Smoke tests and rollback |
| Change disposable infrastructure outside Terraform | Detecting drift |

Start from a working baseline and use only the isolated lab, dummy data and reversible changes. Write down what you noticed, your first theory, the logs and commands you used, the actual cause, how you fixed it, how to prevent it and how you know it works again.

Restore the lab after each exercise. Never expose secrets or public endpoints, or run destructive experiments against shared or employer systems.
