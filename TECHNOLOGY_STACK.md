# Technology stack

| Technology | Role |
|---|---|
| Git/GitHub | Version control, PRs, triggers |
| HTML/CSS/JS + Nginx | Minimal frontend and reverse proxy |
| Python/FastAPI + pytest | Backend API and tests |
| PostgreSQL | Persistent to-do data |
| Docker | Reproducible image packaging |
| Docker Compose | Local three-tier integration |
| Kubernetes (Kind locally, K3s on EC2) | Scheduling, services, configuration, probes, storage |
| Helm | Versioned deployment charts and releases |
| Harness | CI orchestration, artifact publishing, CD and verification |
| Terraform | Declarative AWS infrastructure and lifecycle |
| EC2/EBS | Compute and persistent disk |
| ECR | Frontend/backend image registry |
| IAM | Identity and least-privilege permissions |
| VPC/security groups | Network and access boundaries |
| S3 | Remote Terraform state |
| Linux/shell | Administration and troubleshooting |

Harness is the proposed first CI/CD platform; Jenkins is a later comparative exercise. Verify current feature availability and costs before implementation. Prefer standard filenames and concepts even though repositories use Sanskrit names.

Official references: https://developer.harness.io/ ; https://docs.docker.com/ ; https://kubernetes.io/docs/ ; https://docs.k3s.io/ ; https://helm.sh/docs/ ; https://developer.hashicorp.com/terraform/docs ; https://docs.aws.amazon.com/ .
