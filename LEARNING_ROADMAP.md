# Learning roadmap

The [hands-on learning path](learning-path/README.md) expands this roadmap into numbered build chapters. Use it as the main implementation guide.

There's no fixed deadline for this project. We'll work through small tasks and move on when we can demonstrate that something works and explain why.

| Step | What we'll do | How to check it |
|---|---|---|
| 1. Git and setup | Check laptop permissions, install tools, create repos, clone, branch and merge a PR | Tools work and a PR has been merged |
| 2. Application | Run the UI, API and database; try task operations and the health endpoint | Both the UI and API work |
| 3. Docker | Write both Dockerfiles, build and tag images, run containers and read logs | Builds can be repeated |
| 4. Compose | Connect all three services, configure environment variables and add storage | Tasks survive a local restart |
| 5. Kubernetes | Deploy locally and learn pods, services, DNS, ConfigMaps, Secrets, probes and PVCs | kubectl shows healthy workloads and port-forward works |
| 6. Helm | Turn manifests into charts, values and separate releases | Install, upgrade and roll back |
| 7. AWS and Terraform | Set up personal AWS access, budgets, remote state, EC2, ECR, VPC, IAM and EBS; install K3s | Review a plan, apply it, verify access and demonstrate cleanup |
| 8. Harness CI | Set up connectors and execution, PR triggers, tests and quality gates; tag images by commit and push to ECR after merge | Both independent pipelines pass, and a bad change is blocked |
| 9. CD | Deploy the exact CI artifact through Helm, check readiness and run smoke tests | Trace a release to its artifact and roll it back |
| 10. Troubleshooting | Work through the failure exercises and repeat the lifecycle independently | Incident notes, successful recovery and cost review |

## Spend extra time on CI

Learn what happens during checkout, where the runner or agent executes, how dependency caching works, how test reports and exit codes affect a build, and how image tags, digests, secrets and triggers are handled. Start with two simple pipelines. Once both work, look at reusable pipeline logic. Don't rebuild an artifact when deploying it.

After each step, jot down what you tried, the commands you used, what worked, what went wrong, what you learned, any cleanup and what to do next. Include evidence. Generating code with AI is not enough to mark a step complete.
