# Vidya (विद्या)

A hands-on learning path for becoming a CI engineer.

We'll build a small to-do app and learn how to take it from source code to a running system in AWS, using Docker, Kubernetes, Helm, Terraform and Harness. The app is just something to deploy; the real goal is learning how to build, test, deliver and troubleshoot software.

## 🌍 [What we're building](learning-path/what-we-are-building/README.md)

Before you start, explore the finished system: five repositories, CI/CD pipelines, AWS infrastructure and Kubernetes. Eight visual diagrams show how it all fits together.

## [Start the learning path →](learning-path/README.md)

Begin with [Chapter 00 — The launchpad](learning-path/00-the-launchpad/README.md). Each of the 16 chapters has practical tasks, code examples, a ChatGPT prompt and a checkpoint. Work at your own pace.

## The course

### Part I — The Foundations

- **00** [The launchpad](learning-path/00-the-launchpad/README.md) — Get set up without spending anything.
- **01** [Hello, Karya!](learning-path/01-hello-karya/README.md) — Build the smallest backend and learn what a test does.
- **02** [The memory vault](learning-path/02-the-memory-vault/README.md) — Give Karya a real PostgreSQL database.
- **03** [A face for Rupa](learning-path/03-a-face-for-rupa/README.md) — Give the API a small browser interface.

### Part II — Into the Containers

- **04** [Box it up](learning-path/04-box-it-up/README.md) — Write Dockerfiles for both applications.
- **05** [Three friends](learning-path/05-three-friends/README.md) — Wire everything together with Docker Compose.

### Part III — The Kubernetes Journey

- **06** [Welcome to Kube](learning-path/06-welcome-to-kube/README.md) — Move the three containers into local Kubernetes.
- **07** [Helm magic](learning-path/07-helm-magic/README.md) — Turn the practice manifests into reusable charts.

### Part IV — Into the Cloud

- **08** [Cloud camp](learning-path/08-cloud-camp/README.md) — Understand AWS and costs before creating resources.
- **09** [Terraform foundry](learning-path/09-terraform-foundry/README.md) — Build the infrastructure as code.
- **10** [First cloud release](learning-path/10-first-cloud-release/README.md) — Deploy manually once before automating.

### Part V — The Pipeline Engineer

- **11** [Harness control room](learning-path/11-harness-control-room/README.md) — Set up CI execution and understand the moving parts.
- **12** [The build machine](learning-path/12-the-build-machine/README.md) — Create independent CI pipelines for Karya and Rupa.
- **13** [The release train](learning-path/13-the-release-train/README.md) — Automate delivery with Harness and Helm.

### Part VI — The Engineering Challenge

- **14** [Break it, fix it](learning-path/14-break-it-fix-it/README.md) — Practise troubleshooting like a CI engineer.
- **15** [The final boss](learning-path/15-the-final-boss/README.md) — Demonstrate the full delivery lifecycle and clean up.

## A few useful links

- [Architecture](ARCHITECTURE.md) — the system we're building, tools and project boundaries.
- [Progress](PROGRESS.md) — keep track of completed chapters.
- [AI mentor instructions](AGENTS.md) — how ChatGPT should help you learn.

## Using ChatGPT

Connect GitHub to ChatGPT and start with:

> Read DonalGeraghty/vidya, especially AGENTS.md, PROGRESS.md and learning-path/README.md. Be my CI engineering mentor and guide me through the next unfinished chapter, one task at a time. Help me understand the work rather than doing it all for me.

Keep credentials, personal data and work information out of this public repository.
