# Architecture

This is how we intend to set things up. Nothing has been deployed yet.

## How the app works

```mermaid
flowchart TD
 B[Browser via authenticated port-forward] --> R[Rupa: Nginx frontend]
 R -->|/api reverse proxy| K[Karya ClusterIP service / FastAPI]
 K -->|PostgreSQL protocol| P[PostgreSQL ClusterIP service]
 P --> V[Persistent volume]
```

All three workloads will run on the same K3s cluster on EC2. Each has a ClusterIP service. Nginx serves the frontend and forwards requests to /api to the backend using Kubernetes DNS. We'll make sure its path rewriting matches the API routes.

The browser doesn't need direct access to either the backend or database. We can open the app using an authenticated kubectl port-forward or SSH tunnel rather than paying for a load balancer. Since there is no login, we won't expose the app or database to the internet.

## How code gets deployed

```mermaid
flowchart LR
 R[rupa] --> H[Harness CI]
 K[karya] --> H
 S[setu: pipelines and Helm] --> H
 H --> E[ECR: versioned images]
 E --> D[Harness CD / Helm]
 D --> C[K3s on EC2]
 A[adhara: Terraform] --> C
 A --> E
 A --> T[S3 state]
```

Adhara builds the infrastructure. Setu handles getting the applications onto it. This means we can change the frontend without running Terraform, and resize the server without rebuilding the app.

## Things to work out as we build

**The server.** Start by considering an EC2 instance with 4 GB of RAM. It needs enough memory for K3s, PostgreSQL and possibly a Harness delegate. Check the delegate's requirements and where it will run. If we choose ARM, both application images need to support that architecture.

**Networking.** We'll use a public subnet for outbound access without a NAT gateway, but restrict inbound access. Prefer SSM where feasible or narrowly restricted SSH. Don't expose the Kubernetes API broadly. Disable the default K3s ingress and load-balancer components if we aren't using them.

**Terraform state.** Bootstrap an S3 backend with encryption, versioning and supported state locking. Keep the state protected and out of Git.

**Images.** Work out how the cluster pulls private ECR images, and test that authentication still works when credentials need renewing.

**Helm and storage.** Use separate releases for Rupa, Karya and PostgreSQL. The database needs a persistent volume claim. K3s local volumes are tied to the node, so check disk retention, backups and recovery before destroying infrastructure.

**Secrets.** Use Kubernetes Secrets for the lab, inject them securely and restrict access through RBAC. Base64 isn't encryption, and credentials shouldn't appear in Helm values in Git.

**Harness.** Hosted CI execution may be an option. A CD delegate may run on EC2 or another approved execution environment. Set it up separately before running pipelines that depend on it. Check free-tier limits, connectors and least-privilege AWS authentication.

We're deliberately using one node and one database. They aren't highly available, and that's fine for a learning lab rather than a production service.
