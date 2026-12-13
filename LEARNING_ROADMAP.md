# Learning roadmap

Work in small tickets, not a fixed calendar. Each milestone requires a working demonstration and a short explanation in the learner's own words.

| Milestone | Hands-on task | Completion evidence |
|---|---|---|
| 1. Git and setup | Check device permissions; create repos, clone, branch, PR, merge | PR and local tools verified |
| 2. Application | Run simple frontend/backend/database; exercise CRUD and health | Successful API and UI operations |
| 3. Docker | Write Dockerfiles, build/run/tag both images; inspect logs | Repeatable builds |
| 4. Compose | Wire services, environment and persistent volume | Local CRUD survives restart |
| 5. Kubernetes | Deploy locally; learn pods, services, DNS, ConfigMaps, Secrets, probes and PVCs | kubectl output and working port-forward |
| 6. Helm | Convert manifests to charts, values and separate releases | Install, upgrade and rollback |
| 7. AWS/Terraform | Configure personal AWS access, budgets, remote state, EC2/ECR/VPC/IAM/EBS; bootstrap K3s | Reviewed plan, apply, connectivity and cleanup evidence |
| 8. CI with Harness | Configure connectors and execution; PR triggers, tests, quality gates, images tagged by commit and pushed to ECR on merge | Two independent successful pipelines and one blocked failure |
| 9. CD | Deploy exact CI artifact via Helm, verify readiness and smoke tests, rollback | Release traceability and rollback demonstration |
| 10. Troubleshooting | Complete failure exercises and independently repeat full lifecycle | Incident notes, working recovery and cost review |

CI emphasis: source checkout, runner/agent execution, dependency caching, test reports, exit codes, immutable artifacts, image tags/digests, secrets, triggers and reusable pipeline logic. Start with simple pipelines; abstract duplication after both work. Avoid rebuilding an artifact during deployment.

For every milestone record: objective, commands used, evidence, problems, lessons, cleanup and next action. Do not mark complete merely because an AI generated the code.
