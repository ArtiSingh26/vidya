# Shilpa — project plan

This is our starting plan. We'll change it as we learn more.

## What we want to achieve

The goal is to gain hands-on experience to become a CI engineer. We'll also learn how continuous delivery, cloud infrastructure and Kubernetes fit into that role. By the end, we should be able to build and troubleshoot the delivery process ourselves.

## The application

We'll use a basic to-do app. It only needs to let us add, view, complete and delete tasks. There won't be a login or any AI features.

Rupa is the frontend: plain HTML, CSS and JavaScript served by Nginx. Karya is the backend: a Python FastAPI service with a health endpoint and a PostgreSQL database. We'll use dummy data and keep the app private.

## Repositories

| Repository | What's in it |
|---|---|
| rupa | Frontend code, tests and Dockerfile |
| karya | Backend code, tests, database migrations and Dockerfile |
| adhara | Terraform, AWS resources and K3s setup |
| setu | Harness pipelines, Helm charts, Docker Compose and smoke tests |
| vidya | The plan, learning notes, progress and runbooks |

We'll create the other four repositories as part of the exercises. The application code can be supplied by a developer, leaving the learner to handle packaging, infrastructure and delivery.

Keeping the frontend and backend separate gives us a chance to learn how multiple repositories, builds and services work together.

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
