# 07 — Helm magic

[Course home](../README.md) · [Previous](../06-welcome-to-kube/README.md) · [Next](../08-cloud-camp/README.md)

Turn the practice manifests into reusable charts.

## Your mission

1. Create setu/helm/{postgres,karya,rupa}, with Chart.yaml, values.yaml and templates in each.
2. Move the working manifests into templates, parameterise image repository/tag, ports and resource requests. Keep defaults suitable for local testing.
3. Reference an existing database Secret rather than templating credentials into Git or Helm release values.
4. Lint and render each chart before installation. Use a fresh namespace or uninstall the practice manifests safely; avoid conflicts with existing resources and preserve any data you need. If using a fresh namespace, create the database Secret again there and keep all three releases in that namespace.
5. Install postgres, run migrations, install karya and rupa. Upgrade one application and roll back.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```yaml
# values.yaml example
image:
  repository: karya
  tag: dev
  pullPolicy: IfNotPresent
service:
  port: 8000
# template fragment:
# image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

## Ask your AI mentor

> Help me convert my working Kubernetes manifests into three small Helm charts. Read the committed manifests if available or ask me to share them. Give me a directory tree and the contents of each new file in small steps. Explain Chart.yaml, values.yaml, templates and releases. Keep each release independent, use existing secrets and show lint/template before install. I'll run the commands, share redacted results and perform one upgrade and rollback myself.

## Checkpoint

Run helm lint, helm template, helm list and helm history. Demonstrate a Rupa upgrade/rollback without rebuilding Karya or losing task data.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../06-welcome-to-kube/README.md) · [Next](../08-cloud-camp/README.md)
