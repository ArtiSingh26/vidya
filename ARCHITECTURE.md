# Architecture

This is the reference design for the learning path, not a deployed system. Start with the [visual end-state overview](learning-path/what-we-are-building/README.md) for a guided tour of the complete system.

## How the app works

```mermaid
flowchart TD
 B[Browser via authenticated port-forward] --> R[Rupa: Nginx frontend]
 R -->|/api reverse proxy| K[Karya ClusterIP service / FastAPI]
 K -->|PostgreSQL protocol| P[PostgreSQL ClusterIP service]
 P --> V[Persistent volume]
```

All three workloads will run on the same K3s cluster on EC2. Each has a ClusterIP service. Nginx serves the frontend and forwards requests to /api to the backend using Kubernetes DNS. We'll make sure its path rewriting matches the API routes.

The browser doesn't need direct access to either the backend or database. We can open the app using an authenticated kubectl port-forward or SSH tunnel rather than paying for a load balancer. Since there is no login, we won't expose the app or database to the internet.

## How code gets deployed

```mermaid
flowchart LR
 R[rupa] --> H[Harness CI]
 K[karya] --> H
 S[setu: pipelines and Helm] --> H
 H --> E[ECR: versioned images]
 E --> D[Harness CD / Helm]
 D --> C[K3s on EC2]
 A[adhara: Terraform] --> C
 A --> E
 A --> T[S3 state]
```

Adhara builds the infrastructure. Setu handles getting the applications onto it. This means we can change the frontend without running Terraform, and resize the server without rebuilding the app.

## Things to work out as we build

**The server.** Start by considering an EC2 instance with 4 GB of RAM. It needs enough memory for K3s, PostgreSQL and possibly a Harness delegate. Check the delegate's requirements and where it will run. If we choose ARM, both application images need to support that architecture.

**Networking.** We'll use a public subnet for outbound access without a NAT gateway, but restrict inbound access. Prefer SSM where feasible or narrowly restricted SSH. Don't expose the Kubernetes API broadly. Disable the default K3s ingress and load-balancer components if we aren't using them.

**Terraform state.** Bootstrap an S3 backend with encryption, versioning and supported state locking. Keep the state protected and out of Git.

**Images.** Work out how the cluster pulls private ECR images, and test that authentication still works when credentials need renewing.

**Helm and storage.** Use separate releases for Rupa, Karya and PostgreSQL. The database needs a persistent volume claim. K3s local volumes are tied to the node, so check disk retention, backups and recovery before destroying infrastructure.

**Secrets.** Use Kubernetes Secrets for the lab, inject them securely and restrict access through RBAC. Base64 isn't encryption, and credentials shouldn't appear in Helm values in Git.

**Harness.** Hosted CI execution may be an option. A CD delegate may run on EC2 or another approved execution environment. Set it up separately before running pipelines that depend on it. Check free-tier limits, connectors and least-privilege AWS authentication.

We're deliberately using one node and one database. They aren't highly available, and that's fine for a learning lab rather than a production service.

## Project scope and boundaries

We'll use a basic to-do app. It only needs to let us add, view, complete and delete tasks. There won't be a login or any AI features.

Rupa is the frontend: plain HTML, CSS and JavaScript served by Nginx. Karya is the backend: a Python FastAPI service with a health endpoint and a PostgreSQL database. We'll use dummy data and keep the app private.

## Repositories

| Repository | What's in it |
|---|---|
| rupa | Frontend code, tests and Dockerfile |
| karya | Backend code, tests, database migrations and Dockerfile |
| adhara | Terraform, AWS resources and K3s setup |
| setu | Harness pipelines, Helm charts, Docker Compose and smoke tests |
| vidya | The learning path, architecture, progress and learning notes |

We'll create the other four repositories as part of the exercises. The application code can be supplied by a developer, leaving the learner to handle packaging, infrastructure and delivery.

Keeping the frontend and backend separate gives us a chance to learn how multiple repositories, builds and services work together.

## Cost estimate

See [COSTS.md](COSTS.md) for the itemised service inventory, continuous and intermittent operation estimates, and budget assumptions. The €25 target assumes intermittent use, not a continuously running server.

## What we'll build first

- Run the app locally using Docker and Docker Compose, then move it to Kubernetes and Helm.
- Use one AWS account and one environment, with K3s on a single EC2 instance. PostgreSQL will run in Kubernetes with persistent storage.
- Create two ECR image repositories, S3 for Terraform state, IAM permissions, VPC/security groups and EBS storage.
- Build separate frontend and backend pipelines in Harness, once we've checked that the free tier and execution setup are suitable.

We don't need a load balancer, NAT gateway, EKS, RDS, public app endpoint, custom domain, multiple environments or advanced monitoring yet.

We're aiming to spend less than €25 a month. That's a target, not a hard limit. Practise locally where possible, stop cloud compute when it isn't needed and remember that storage may still cost money. Check current regional prices and set up AWS budget alerts before provisioning anything.

Everything should be manageable from a laptop, without relying on home hardware. Check employer permission and tool availability first; use a personal device and account if necessary.

## How we'll know it works

1. Both applications build and run in Compose, and the backend talks to PostgreSQL.
2. Helm installs all three workloads in Kubernetes, and task data survives application redeployment.
3. Terraform can create the AWS lab again from scratch and tear it down safely.
4. Pull requests trigger tests, and failed tests block releases.
5. Merges build independently versioned images, publish them to ECR and deploy through Helm.
6. Smoke tests confirm that the UI, API and database work together. We can investigate and roll back a bad release.
7. We can explain every step and document the evidence, costs and limitations.

Later we can try Jenkins, EKS, RDS, reusable pipeline templates, security scanning, multiple environments, ingress and load balancing, GitOps and monitoring. We'll add these when there's something specific we want to learn.

## Tools and official documentation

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

## Recording decisions

Use this section to record the reasoning behind architecture choices, so we remember why we did something when we come back to it later.

For each decision, note the date, what problem we were trying to solve, the options we considered, what we chose, the trade-offs and whether the decision still stands.

So far we've agreed to keep the frontend and backend separate, split infrastructure from delivery, include Helm from the start, use one low-cost K3s node and avoid a load balancer. Harness is our first choice if it proves suitable, and Vidya is where we'll document everything.

We can revisit any of these choices as we learn.

