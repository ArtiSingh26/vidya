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

## Chapter 01 — Hello, Karya!

### Achievements

- Created a Python 3.12 virtual environment.
- Built a REST API using FastAPI and Uvicorn.
- Implemented five API endpoints:
  - GET /health
  - GET /tasks
  - POST /tasks
  - PATCH /tasks/{id}
  - DELETE /tasks/{id}
- Used Pydantic for request validation.
- Implemented temporary in-memory task storage.
- Wrote seven automated tests using pytest and TestClient.
- All seven tests passed.
- Pinned dependencies in requirements.txt.
- Created and merged the Karya implementation PR.

### What I learned

- How FastAPI processes HTTP requests and responses.
- The difference between pytest, TestClient and HTTPX.
- HTTP status codes: 200, 201, 204, 404 and 422.
- Positive and negative API testing.
- How to investigate assertion failures and distinguish application bugs from incorrect test expectations.
- Why dependency pinning is important for reproducible CI/CD builds.
- Why in-memory storage is not persistent: application restarts discard the task list.

### Known issues

- Starlette reports an HTTPX deprecation warning. Existing tests pass and pip check reports no broken requirements.

### Evidence

- Repository: https://github.com/ArtiSingh26/karya
- Merged PR: [Insert PR URL]
- Automated tests: 7 passed.
- Restart experiment: [Record observed result]

## Chapter 02 — The Memory Vault

**Status: Completed**

### Achievements

- Downloaded and ran PostgreSQL 16 using Docker.
- Configured a named Docker volume (`karya_pgdata`) for persistent storage.
- Configured database credentials using environment variables.
- Created and executed a version-controlled SQL migration (`migrations/001_tasks.sql`).
- Integrated FastAPI with PostgreSQL using psycopg.
- Replaced in-memory CRUD operations with parameterised SQL queries.
- Implemented the `/ready` endpoint to verify database connectivity.
- Verified liveness and readiness behaviour during database failure and recovery.
- Created a separate disposable PostgreSQL test container.
- Implemented shared pytest fixtures using `conftest.py` and monkeypatch.
- Successfully executed all nine automated tests.
- Verified test isolation and data persistence after database restart.
- Pinned new dependencies in `requirements.txt`.
- Cleaned up the disposable test container.
- Created and merged the Chapter 02 pull request.

### What I learned

- Docker images, containers, named volumes and port mapping.
- Persistent storage and container lifecycle management.
- Database connectivity using psycopg.
- Environment variables and secure credential management.
- Version-controlled database migrations.
- Parameterised SQL and SQL injection prevention.
- Database transactions and Python context managers.
- Difference between liveness and readiness checks.
- Database integration testing and test isolation.
- Shared pytest fixtures, monkeypatch and simulated database failures.

### Evidence

- Repository: https://github.com/ArtiSingh26/karya
- Merged PR: [Insert Chapter 02 PR URL]
- Automated tests: 9 passed.
- Database persistence: Verified.
- Test isolation: Verified.
- Cloud resources created: None.