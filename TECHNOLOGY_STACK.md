# The tools we're using

Each tool has a job. We'll learn where it fits as we build the system rather than trying to learn everything at once.

| Technology | Why we're using it |
|---|---|
| Git and GitHub | Keep track of changes, raise PRs and trigger builds |
| HTML, CSS, JS and Nginx | Serve a basic UI and forward API requests |
| Python, FastAPI and pytest | Run the backend and test it |
| PostgreSQL | Store tasks |
| Docker | Package the apps into repeatable images |
| Docker Compose | Run the frontend, backend and database together locally |
| Kubernetes (Kind locally, K3s on EC2) | Run containers and manage services, configuration, probes and storage |
| Helm | Package Kubernetes configurations and manage releases |
| Harness | Run CI, publish artifacts, deploy and verify releases |
| Terraform | Create, change and remove AWS infrastructure through code |
| EC2 and EBS | Provide the server and disk storage |
| ECR | Store the frontend and backend images |
| IAM | Manage identities and give them only the permissions they need |
| VPC and security groups | Control how resources connect and who can reach them |
| S3 | Store Terraform state remotely |
| Linux and shell scripting | Administer and troubleshoot the system |

We'll start with Harness and try Jenkins later to see how the two compare. Check current features and costs before setting either up. The repositories have Sanskrit names, but we'll stick to conventional technical names and filenames inside them.

## Useful documentation

- [Harness](https://developer.harness.io/)
- [Docker](https://docs.docker.com/)
- [Kubernetes](https://kubernetes.io/docs/)
- [K3s](https://docs.k3s.io/)
- [Helm](https://helm.sh/docs/)
- [Terraform](https://developer.hashicorp.com/terraform/docs)
- [AWS](https://docs.aws.amazon.com/)
