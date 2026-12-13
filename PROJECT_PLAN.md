# Project plan — Shilpa

Status: initial design, subject to refinement.

## Goal
Hands-on learning to become a CI engineer, with supporting CD, cloud and infrastructure skills. Success is independent competence, not a feature-rich application.

## Workload
A no-login to-do application: create, list, complete and delete tasks. Frontend (Rupa) is plain HTML/CSS/JavaScript served by Nginx. Backend (Karya) is Python FastAPI with PostgreSQL and a health endpoint. Use synthetic data. Keep application access private.

## Repository boundaries
| Repo | Responsibility |
|---|---|
| rupa | Frontend source, tests, Dockerfile |
| karya | Backend source, tests, migrations, Dockerfile |
| adhara | Terraform, AWS infrastructure and K3s bootstrap |
| setu | Harness pipeline definitions, Helm charts, local Compose and smoke tests |
| vidya | Plan, documentation, learning evidence and runbooks |

Only Vidya is created at this stage. Other repos are learner tasks. The developer may provide simple app code while the learner owns packaging, delivery and infrastructure. Separate frontend and backend deliberately to teach multi-repo builds and service wiring.

## MVP
- Docker and Compose locally, then Kubernetes and Helm.
- One AWS account, one environment, one EC2 instance running K3s, PostgreSQL in Kubernetes with persistent storage, two ECR image repositories, S3 remote Terraform state, IAM, VPC/security groups and EBS.
- Harness CI/CD (subject to free-tier and execution feasibility); independent frontend and backend pipelines.
- No load balancer, NAT gateway, EKS, RDS, public app endpoint, login, AI, custom domain, multiple environments or advanced observability.
- Target under EUR 25/month, not a guaranteed cap. Use local practice and stop cloud compute when not needed; persistent resources may continue billing. Review current regional prices and set budgets before provisioning.
- Work from a laptop, without home hardware dependencies. Employer permission and local tooling availability are prerequisites; use a personal device/account if required.

## Acceptance criteria
1. Both applications build and run locally in Compose and communicate with PostgreSQL.
2. Helm installs the three workloads in Kubernetes; task data survives application redeployment.
3. Terraform provisions a reproducible AWS lab and supports safe teardown.
4. Pull requests trigger tests; failures prevent release.
5. Merges build independently versioned images, publish to ECR and deploy with Helm.
6. Smoke tests verify UI/API/database flow; a broken release can be diagnosed and rolled back.
7. Learner explains each step and documents evidence, costs, and limitations.

Future: Jenkins comparison, EKS/RDS migration, reusable templates, security scanning, multiple environments, ingress/load balancing, GitOps and monitoring. Add only when the corresponding learning objective justifies it.
