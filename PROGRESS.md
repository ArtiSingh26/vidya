# Where we are

We've put the initial plan together in Vidya. We haven't verified any application code, cloud resources, Helm releases or pipelines yet.

| Chapter | Status |
|---|---|
| 00 — The launchpad | Not started |
| 01 — Hello, Karya! | Not started |
| 02 — The memory vault | Not started |
| 03 — A face for Rupa | Not started |
| 04 — Box it up | Not started |
| 05 — Three friends | Not started |
| 06 — Welcome to Kube | Not started |
| 07 — Helm magic | Not started |
| 08 — Cloud camp | Not started |
| 09 — Terraform foundry | Not started |
| 10 — First cloud release | Not started |
| 11 — Harness control room | Not started |
| 12 — The build machine | Not started |
| 13 — The release train | Not started |
| 14 — Break it, fix it | Not started |
| 15 — The final boss | Not started |

## What's next?

Start with [chapter 00 — The launchpad](learning-path/00-the-launchpad/README.md). Check what tools and permissions are available on the laptop, then create Rupa, Karya, Adhara and Setu as described in the chapter.

Update this page as we finish tasks. Include dates, links and evidence where possible, and only mark work complete once it's verified.

## Things we haven't decided yet

We still need to check the Harness free tier and where its delegate should run, what the laptop OS and permissions allow, which EC2 instance architecture and size to use, how to access the cluster, how to inject secrets and how to retain storage. We'll work these out when we get to them.

We haven't approved any cloud spending yet.

## Chapter 00 — The Launchpad

### Repositories

- Vidya: https://github.com/ArtiSingh26/vidya
- Karya: https://github.com/ArtiSingh26/karya
- Rupa: https://github.com/ArtiSingh26/rupa
- Adhara: https://github.com/ArtiSingh26/adhara
- Setu: https://github.com/ArtiSingh26/setu

### Environment

- macOS — Apple Silicon (ARM64)
- Git: 2.50.1
- Python: 3.9.6
- VS Code: 1.146.0
- Docker: 28.5.1
- Docker Compose: 2.40.3
- Terraform: 1.17.3

### Missing tools

- kubectl
- Kind
- Helm
- AWS CLI

Install approved tools when required by subsequent chapters.

### What I learned

- Configured separate personal and work GitHub authentication.
- Created a dedicated personal SSH key and SSH host alias.
- Configured directory-specific Git identity.
- Created and cloned five repositories into a shared learning workspace.
- Created a feature branch, committed changes, pushed the branch and merged a pull request.

### Evidence

- Practice PR: https://github.com/ArtiSingh26/karya/pull/1
- Work laptop permissions: All done.

No cloud resources created.
