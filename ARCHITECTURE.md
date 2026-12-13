# Architecture

Proposed, not deployed.

## Runtime
```mermaid
flowchart TD
 B[Browser via authenticated port-forward] --> R[Rupa: Nginx frontend]
 R -->|/api reverse proxy| K[Karya ClusterIP service / FastAPI]
 K -->|PostgreSQL protocol| P[PostgreSQL ClusterIP service]
 P --> V[Persistent volume]
```

All workloads run on one K3s cluster on EC2. Rupa also has a ClusterIP service. Nginx proxies API requests using Kubernetes service DNS so the browser does not need access to the private API. Configure path rewriting to match API routes. Access via authenticated kubectl port-forward or SSH tunnel; do not expose the unauthenticated app or database publicly.

## Delivery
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
Adhara creates the platform; Setu deploys applications onto it. An application change does not require Terraform apply. An infrastructure change does not require rebuilding app images.

## Design details to validate
- One EC2 instance, initially consider 4 GB RAM; size for K3s, PostgreSQL and any Harness delegate. ARM images must match instance architecture. Validate delegate capacity and execution location rather than assuming it fits.
- Public subnet without NAT for outbound connectivity; restrict inbound access, preferably use SSM where feasible or narrowly restricted SSH. Do not expose Kubernetes API broadly. Disable default K3s ingress/load-balancer components if not needed.
- S3 state bootstrap, encryption, versioning and supported state locking; protect state and never commit it.
- ECR permissions and Kubernetes image pull authentication must be explicitly configured and tested, including credential renewal.
- Helm releases: rupa, karya, postgres; persistent volume claim for database. A local K3s volume is tied to the node; verify disk retention, backups and recovery before destroying infrastructure.
- Use Kubernetes Secrets for lab credentials, provision securely, limit RBAC; base64 is not encryption. No secrets in Helm values in Git.
- Harness CI execution may use hosted build infrastructure if available; CD delegate may run on EC2 or another approved execution environment. Bootstrap delegate separately from pipelines that require it. Validate free-tier limits, connector setup and least-privilege AWS authentication.
- Single node and database are deliberately not highly available. This is a learning lab, not production.
