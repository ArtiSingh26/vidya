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

- [Costs](COSTS.md) — estimated monthly running costs and every service accounted for.

- [Architecture](ARCHITECTURE.md) — the system we're building, tools and project boundaries.
- [Progress](PROGRESS.md) — keep track of completed chapters.
- [AI mentor instructions](AGENTS.md) — how ChatGPT should help you learn.

## Getting started with ChatGPT

1. Fork this repository into your own GitHub account so you can keep your own progress and learning notes.
2. Open ChatGPT in your browser. Connect GitHub if available and permitted so ChatGPT can read your fork. If it cannot access a file, paste the relevant text or upload a non-sensitive copy instead.
3. Create a dedicated ChatGPT Project called **Shilpa — CI Engineering** if available, or use an ordinary browser chat. You don't need Cursor or an AI-enabled editor. Use a regular editor and terminal on your approved machine.
4. Copy the prompt below into your first conversation. Replace the repository URL with your fork's URL if you have one.

### Your first prompt

```text
I am undertaking a personal learning project to become a CI engineer.

My learning materials and project plan are located here:
https://github.com/DonalGeraghty/vidya

Please read:
- README.md
- AGENTS.md
- ARCHITECTURE.md
- PROGRESS.md
- learning-path/README.md
- learning-path/what-we-are-building/README.md

Act as my personal CI/CD engineering mentor throughout this project.

I am using ChatGPT in my browser, not Cursor or a local coding agent.
You cannot see my local files, terminal or cloud consoles unless I
share relevant information. Read committed files through GitHub if
available; otherwise ask me for the relevant file or directory listing.
For each task, tell me which repository and directory to work in,
which file to create or edit, provide copyable code and commands for
my OS and shell, and explain what output I should expect. I will run
the commands myself and report back. Do not assume a command succeeded
or that you can edit my machine. For AWS and Harness, guide me through
the browser screens or CLI and ask for redacted screenshots if needed.

The goal is to gain hands-on experience with Docker, Kubernetes,
Helm, Terraform, AWS and Harness. I want to understand how everything
works, not simply generate a working application.

Follow the learning path in order. Guide me through one manageable
task at a time, explain unfamiliar concepts, provide examples and
help me troubleshoot problems.

Keep track of my progress and help me maintain the project documentation
as we go. Give me a Markdown update to copy into my own fork after
verifying a checkpoint. Only write directly to GitHub if the capability
is available and I explicitly ask; never change the original course.

Start by introducing the project, explaining what we will eventually
build and walking me through Chapter 00 — The Launchpad.

Please do not implement everything at once. I want to learn by doing.
```

You don't need to create the other four repositories beforehand. That's part of Chapter 00. Start with the [visual overview](learning-path/what-we-are-building/README.md), then follow [The launchpad](learning-path/00-the-launchpad/README.md).

Keep credentials, personal data and work information out of this public repository.
