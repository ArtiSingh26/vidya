# 04 — Box it up

[Course home](../README.md) · [Previous](../03-a-face-for-rupa/README.md) · [Next](../05-three-friends/README.md)

Write Dockerfiles for both applications.

## Your mission

1. Add .dockerignore to both repos to exclude .git, virtual environments, caches and .env files.
2. Write Karya's Dockerfile using a pinned supported Python base, install requirements, copy application and migration files, and run uvicorn. Prefer a non-root runtime user and document its permissions.
3. Write Rupa's Dockerfile using a pinned Nginx base and copy static assets and proxy configuration.
4. Build each image from its own repository. Inspect image tags, logs and layers. Use a temporary Docker network and accessible database to test connections; the full setup comes next.
5. Compare what happens if a dependency file changes versus application source.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```dockerfile
# Karya example (adapt to the actual repo)
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
COPY migrations ./migrations
RUN useradd --system --uid 10001 appuser
USER appuser
EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Ask your AI mentor

> Review the actual Karya and Rupa repo structures, then tutor me through each Dockerfile line by line. Help me write .dockerignore, build with a version tag, inspect logs and diagnose one intentional build failure. Explain image versus container and what EXPOSE actually does.

## Checkpoint

Build both images locally (e.g. docker build -t karya:dev .), list images, and show that the backend starts with its required configuration. Explain layer caching. Example Dockerfiles are starting points, not verified production images.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../03-a-face-for-rupa/README.md) · [Next](../05-three-friends/README.md)
