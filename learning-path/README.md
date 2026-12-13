# The Shilpa learning path

Welcome! This is the build guide for the entire project. Start at the launchpad and work through the chapters in order. Each chapter has a goal, a small sequence of tasks, an example, a prompt to use with your AI mentor and a checkpoint.

You don't need to finish a chapter in one sitting. Run the commands yourself, make small commits, and ask questions when something doesn't make sense. The snippets are examples, not a fully tested application or a copy-and-paste deployment. Adapt them to your actual operating system, repository contents and tool versions.

Read the [architecture and project scope](../ARCHITECTURE.md) for the big picture, including the €25/month target and the repository boundaries. No need to read it all before starting.

## Chapters

1. [The launchpad](00-the-launchpad/README.md) — Get set up without spending anything.
2. [Hello, Karya!](01-hello-karya/README.md) — Build the smallest backend and learn what a test does.
3. [The memory vault](02-the-memory-vault/README.md) — Give Karya a real PostgreSQL database.
4. [A face for Rupa](03-a-face-for-rupa/README.md) — Give the API a small browser interface.
5. [Box it up](04-box-it-up/README.md) — Write Dockerfiles for both applications.
6. [Three friends](05-three-friends/README.md) — Wire everything together with Docker Compose.
7. [Welcome to Kube](06-welcome-to-kube/README.md) — Move the three containers into local Kubernetes.
8. [Helm magic](07-helm-magic/README.md) — Turn the practice manifests into reusable charts.
9. [Cloud camp](08-cloud-camp/README.md) — Understand AWS and costs before creating resources.
10. [Terraform foundry](09-terraform-foundry/README.md) — Build the infrastructure as code.
11. [First cloud release](10-first-cloud-release/README.md) — Deploy manually once before automating.
12. [Harness control room](11-harness-control-room/README.md) — Set up CI execution and understand the moving parts.
13. [The build machine](12-the-build-machine/README.md) — Create independent CI pipelines for Karya and Rupa.
14. [The release train](13-the-release-train/README.md) — Automate delivery with Harness and Helm.
15. [Break it, fix it](14-break-it-fix-it/README.md) — Practise troubleshooting like a CI engineer.
16. [The final boss](15-the-final-boss/README.md) — Demonstrate the full delivery lifecycle and clean up.

## How to use ChatGPT

At the beginning of each chapter, ask ChatGPT to read this [course index](README.md), [AGENTS.md](../AGENTS.md), [PROGRESS.md](../PROGRESS.md) and the chapter you're working on. Use the prompt at the end of the chapter. If you're stuck, share redacted logs and ask for one hint at a time. Save working code in the appropriate project repository, not here.

Before moving on, complete the checkpoint, update PROGRESS.md with a link to your work and write a couple of sentences about what you learned. No cloud resources or spending until you have explicitly approved them. Use only permitted personal environments and dummy data.

The goal is to become a CI engineer, not to race through a tutorial.
