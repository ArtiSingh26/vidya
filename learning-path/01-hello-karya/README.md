# 01 — Hello, Karya!

[Course home](../README.md) · [Previous](../00-the-launchpad/README.md) · [Next](../02-the-memory-vault/README.md)

Build the smallest backend and learn what a test does.

## Your mission

1. In karya create app/__init__.py, app/main.py, tests/test_health.py and requirements.txt.
2. Use FastAPI and uvicorn; add pytest and httpx for tests. Create a virtual environment and pin compatible dependencies after testing.
3. Start with GET /health and an automated test. Run it locally.
4. Add GET /tasks, POST /tasks, PATCH /tasks/{id} and DELETE /tasks/{id} using a temporary in-memory list. Keep the payload contract simple: id, title, completed.
5. Write tests for create/list/complete/delete and missing task. Do not worry about persistence until the next chapter.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```python
# app/main.py
from fastapi import FastAPI
app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}

# tests/test_health.py (separate file)
from fastapi.testclient import TestClient
from app.main import app

def test_health():
    assert TestClient(app).get("/health").json() == {"status": "ok"}

# Run in the repo root:
# python -m pytest
# python -m uvicorn app.main:app --reload
```

## Ask your AI mentor

> I'm using ChatGPT in my browser. Help me implement only the Karya health endpoint first, then guide me through a pytest test and the four task endpoints in separate small steps. For each file, give me its exact path and copyable contents or a clearly identified edit. Tell me which terminal directory to use, how to run it and what output to expect. I'll report the results before we move on. Explain requests, responses, status codes and test failures. Do not add authentication or infrastructure.

## Checkpoint

Run pytest and exercise the API through /docs. Explain why an in-memory list is not persistent.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../00-the-launchpad/README.md) · [Next](../02-the-memory-vault/README.md)
