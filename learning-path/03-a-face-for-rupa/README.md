# 03 — A face for Rupa

[Course home](../README.md) · [Previous](../02-the-memory-vault/README.md) · [Next](../04-box-it-up/README.md)

Give the API a small browser interface.

## Your mission

1. In rupa create src/index.html, src/app.js and src/style.css.
2. Show a task list, text box, add button, complete checkbox and delete button.
3. Make fetch requests to relative /api/tasks paths. Render user text with textContent, not innerHTML.
4. Configure Nginx to serve static files and proxy /api/ to Karya. For initial local testing use a local proxy with a reachable backend; the Compose and Kubernetes DNS names arrive later.
5. Add a basic frontend check (e.g. node --check src/app.js if Node is approved) and test all actions manually.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```javascript
async function getTasks() {
  const response = await fetch('/api/tasks');
  if (!response.ok) throw new Error('Could not load tasks');
  return response.json();
}

// Example safe rendering:
const item = document.createElement('li');
item.textContent = 'A task title';
```

## Ask your AI mentor

> Help me build Rupa one file at a time with plain HTML, CSS and JavaScript. Read the actual committed Karya API contract through GitHub if available, or ask me to paste the relevant routes. Give me exact file paths and code to copy into my editor, then guide me through opening the UI and inspecting the browser network tab. Explain why the browser calls /api rather than a Kubernetes DNS name. Keep the UI plain and show error handling.

## Checkpoint

Use the browser network tab to identify requests and status codes. Confirm create, complete and delete work once the proxy is connected. No frameworks or extra features.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../02-the-memory-vault/README.md) · [Next](../04-box-it-up/README.md)
