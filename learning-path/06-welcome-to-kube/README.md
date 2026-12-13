# 06 — Welcome to Kube

[Course home](../README.md) · [Previous](../05-three-friends/README.md) · [Next](../07-helm-magic/README.md)

Move the three containers into local Kubernetes.

## Your mission

1. Create a Kind cluster named shilpa (if approved). Load the locally built images with kind load docker-image.
2. In setu create a temporary practice manifests directory and namespace shilpa.
3. Deploy PostgreSQL with a PVC and internal Service; check the default StorageClass and use a Secret created locally, not checked into Git. Run migrations against this database before testing the backend. Run the migration from an authorised in-cluster job or other execution environment that can reach PostgreSQL.
4. Add Karya Deployment, ClusterIP Service, environment variables, liveness and readiness probes. Use local image tags and imagePullPolicy: IfNotPresent.
5. Add Rupa Deployment and ClusterIP Service, pointing the proxy to karya:8000. Port-forward only Rupa.
6. Delete a stateless pod and observe it being recreated. Look at events and logs.

## A little code to get started

This example illustrates the idea; adapt it to your project and ask your mentor about prerequisites or missing pieces before running it.

```bash
# Create the cluster and load images first; apply the manifests before checking pods.
# Confirm the current context is kind-shilpa before applying anything.
kind create cluster --name shilpa
kind load docker-image karya:dev rupa:dev --name shilpa
kubectl config current-context
kubectl create namespace shilpa
# Apply the manifests you wrote, in dependency order, to this namespace.
# Wait for PostgreSQL, run migrations, then start Karya and Rupa.
kubectl -n shilpa get pods,svc,pvc
kubectl -n shilpa port-forward svc/rupa 8080:80
```

## Ask your AI mentor

> Teach me Kubernetes by helping me write one manifest at a time: PostgreSQL storage and service, then Karya, then Rupa. Give each manifest a file path in Setu and explain labels/selectors, DNS, secrets, probes and how to inspect events. Tell me how to check the cluster context, apply each manifest and verify the result. I'll execute the commands locally and report the output before we continue. Don't jump to Helm yet. Use my actual images and database contract, asking for relevant files if needed.

## Checkpoint

Show three healthy workloads and CRUD through port-forward. Delete a stateless pod, watch recovery and explain why a Deployment replaces it. Local Kind data is disposable when the cluster is deleted.

Write down what you learned, link your commits or other redacted evidence in PROGRESS.md, and move on when you can explain what happened.

[Course home](../README.md) · [Previous](../05-three-friends/README.md) · [Next](../07-helm-magic/README.md)
