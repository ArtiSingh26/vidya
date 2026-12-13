# The Shilpa learning path

Welcome! This is the build guide for the entire project. Start at the launchpad and work through the chapters in order. Each chapter has a goal, a small sequence of tasks, an example, a prompt to use with your AI mentor and a checkpoint.

You don't need to finish a chapter in one sitting. Run the commands yourself, make small commits, and ask questions when something doesn't make sense. The snippets are examples, not a fully tested application or a copy-and-paste deployment. Adapt them to your actual operating system, repository contents and tool versions.

Read the [architecture and project scope](../ARCHITECTURE.md) for the big picture, including the €25/month target and the repository boundaries. No need to read it all before starting.

## 🌍 What we're building

**[Explore the full end-state diagrams →](what-we-are-building/README.md)**

See the complete system before writing any code. The diagrams cover the five repositories, AWS networking and services, Kubernetes, security, and the journey from pull request to deployment. Don't worry if some of the boxes are unfamiliar — you'll build them one at a time.

For a breakdown of every service and estimated monthly bills, see [What will Shilpa cost?](../COSTS.md).

## Chapters

### Part I — The Foundations

- **00** [The launchpad](00-the-launchpad/README.md) — Get set up without spending anything.
- **01** [Hello, Karya!](01-hello-karya/README.md) — Build the smallest backend and learn what a test does.
- **02** [The memory vault](02-the-memory-vault/README.md) — Give Karya a real PostgreSQL database.
- **03** [A face for Rupa](03-a-face-for-rupa/README.md) — Give the API a small browser interface.

### Part II — Into the Containers

- **04** [Box it up](04-box-it-up/README.md) — Write Dockerfiles for both applications.
- **05** [Three friends](05-three-friends/README.md) — Wire everything together with Docker Compose.

### Part III — The Kubernetes Journey

- **06** [Welcome to Kube](06-welcome-to-kube/README.md) — Move the three containers into local Kubernetes.
- **07** [Helm magic](07-helm-magic/README.md) — Turn the practice manifests into reusable charts.

### Part IV — Into the Cloud

- **08** [Cloud camp](08-cloud-camp/README.md) — Understand AWS and costs before creating resources.
- **09** [Terraform foundry](09-terraform-foundry/README.md) — Build the infrastructure as code.
- **10** [First cloud release](10-first-cloud-release/README.md) — Deploy manually once before automating.

### Part V — The Pipeline Engineer

- **11** [Harness control room](11-harness-control-room/README.md) — Set up CI execution and understand the moving parts.
- **12** [The build machine](12-the-build-machine/README.md) — Create independent CI pipelines for Karya and Rupa.
- **13** [The release train](13-the-release-train/README.md) — Automate delivery with Harness and Helm.

### Part VI — The Engineering Challenge

- **14** [Break it, fix it](14-break-it-fix-it/README.md) — Practise troubleshooting like a CI engineer.
- **15** [The final boss](15-the-final-boss/README.md) — Demonstrate the full delivery lifecycle and clean up.

## How to use ChatGPT in your browser

Keep the course open in GitHub and ChatGPT open in another browser tab. Use your own editor and terminal for the actual engineering work; no Cursor or local AI agent is needed. ChatGPT can read committed code if it has GitHub access, but cannot automatically see your unsaved or uncommitted changes or execute commands on your laptop. If GitHub access isn't available, paste the relevant file contents or upload a non-sensitive copy.

For each task, ask for the repository, directory, file name, copyable code, command and expected result. Run it yourself, then report back with the result. For AWS or Harness, ask for browser walkthroughs and share redacted screenshots if a screen differs. Never paste passwords, tokens, state files, kubeconfigs or work data. At the end of a chapter, ask for a Markdown progress entry to commit to your own fork.

At the beginning of each chapter, ask ChatGPT to read this [course index](README.md), [AGENTS.md](../AGENTS.md), [PROGRESS.md](../PROGRESS.md) and the chapter you're working on. Use the prompt at the end of the chapter. If you're stuck, share redacted logs and ask for one hint at a time. Save working code in the appropriate project repository, not here.

Before moving on, complete the checkpoint, update PROGRESS.md with a link to your work and write a couple of sentences about what you learned. No cloud resources or spending until you have explicitly approved them. Use only permitted personal environments and dummy data.

The goal is to become a CI engineer, not to race through a tutorial.
