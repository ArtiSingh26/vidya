# 05 — Three friends

[Course home](../README.md) · [Previous](../04-box-it-up/README.md) · [Next](../06-welcome-to-kube/README.md)

Wire everything together with Docker Compose.

## Your mission

1. Put compose.yaml and .env.example in setu. Clone the three repos as siblings.
2. Define postgres, karya and rupa services. Set explicit image names karya:dev and rupa:dev alongside their build contexts so the next chapter can load these exact tags into Kind. Use a database hostname of postgres in the Compose DATABASE_URL. Add postgres health check, named data volume and backend database configuration. Apply migrations before testing CRUD.
3. Build from ../karya and ../rupa. Configure Nginx to proxy /api/ to http://karya:8000/ using Compose DNS.
4. Publish only the frontend to 127.0.0.1:8080. Keep database and backend ports internal.
5. Run docker compose config (avoid sharing its secret-expanded output), up --build, ps and logs. Test CRUD; stop and restart without removing the volume.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```yaml
# compose.yaml excerpt (not the whole file)
services:
  karya:
    image: karya:dev
    build: ../karya
    environment:
      DATABASE_URL: "${DATABASE_URL:?set in local .env}"
    depends_on:
      postgres:
        condition: service_healthy
  rupa:
    image: rupa:dev
    build: ../rupa
    ports:
      - "127.0.0.1:8080:80"
    depends_on:
      - karya
# Add postgres, healthcheck and named volume as described.
```

## Ask your AI mentor

> Help me build the complete Setu Compose file incrementally using the actual Dockerfiles, which I can share if GitHub access is unavailable. Tell me the expected sibling directory layout, give me copyable compose.yaml and Nginx edits, and identify which repository each belongs in. Walk me through running Compose and testing CRUD in my browser. Explain DNS, ports, networks, healthchecks, volumes and depends_on versus readiness. Ask me for redacted results, not secret-expanded configuration. Keep secrets in an ignored .env file.

## Checkpoint

Open localhost:8080 and complete all task operations. Restart without -v and confirm persistence. Explain why localhost inside a container isn't the host or another container.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../04-box-it-up/README.md) · [Next](../06-welcome-to-kube/README.md)
