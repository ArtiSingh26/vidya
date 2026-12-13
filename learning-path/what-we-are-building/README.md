# 🧭 What we're building

[Course home](../README.md) · [Start chapter 00](../00-the-launchpad/README.md)

Imagine you've finished the course. A developer changes a line of code, opens a pull request and merges it. Your pipeline tests the change, builds a Docker image, publishes it to AWS and deploys it to Kubernetes. You can trace the release, check that it works and recover if it fails.

That's Shilpa. The little to-do app is just our test subject. You're building the machinery that delivers it.

> This is the intended end state, not an inventory of resources already deployed. We will build it gradually. Exact Harness execution infrastructure, AWS permissions, instance sizing and access method will be decided and tested during the relevant chapters.

## 1. 🌍 The whole system at a glance

```mermaid
flowchart TD
    DEV["💻 Engineer's laptop<br/>Git · Docker · AWS CLI · Terraform · kubectl · Helm"]
    subgraph GH["GitHub — five repositories"]
      R["🖥️ Rupa<br/>Frontend"]
      K["⚙️ Karya<br/>API"]
      S["🔁 Setu<br/>Pipelines + Helm"]
      A["🏗️ Adhara<br/>Terraform"]
      V["📚 Vidya<br/>Learning path + progress"]
    end
    subgraph H["Harness SaaS"]
      CI["CI — test and build"]
      CD["CD — deploy and verify"]
    end
    subgraph AWS["AWS — one account / eu-west-1"]
      ECR["📦 ECR<br/>rupa + karya images"]
      STATE["🗂️ S3<br/>Terraform state"]
      subgraph VPC["VPC — one subnet"]
        subgraph EC2["EC2 — Linux + EBS"]
          DEL["CD execution / delegate<br/>candidate location"]
          subgraph KUBE["K3s — Kubernetes"]
            RP["Rupa<br/>Nginx"]
            KP["Karya<br/>FastAPI"]
            DB[("PostgreSQL")]
            RP -->|"HTTP /api"| KP
            KP -->|"SQL"| DB
          end
        end
      end
      IAM["🔐 IAM roles"]
    end
    DEV -->|"Git changes"| GH
    DEV -. "Study / record progress" .-> V
    R --> CI
    K --> CI
    S --> CI
    S --> CD
    CI -->|"Publish immutable images"| ECR
    CI -->|"Artifact reference"| CD
    CD -->|"Deployment instructions"| DEL
    DEL -->|"Helm / Kubernetes API"| KUBE
    ECR -->|"Image pulls"| KUBE
    A -->|"Terraform execution"| VPC
    A -->|"Provision"| ECR
    A -->|"Read/write state"| STATE
    IAM -. "Authorised access" .-> ECR
    IAM -. "Authorised access" .-> STATE
    DEV -->|"Authenticated port-forward"| RP
    classDef repo fill:#E8EAFE,stroke:#626BC7,color:#24264A
    classDef pipe fill:#E0F2FE,stroke:#0284C7,color:#164E63
    classDef cloud fill:#FFF0D7,stroke:#C78321,color:#57370B
    classDef runtime fill:#DDF5E8,stroke:#32946A,color:#174B36
    classDef data fill:#F1E5FA,stroke:#9860B3,color:#502A68
    class R,K,S,A,V repo
    class CI,CD,DEL pipe
    class ECR,STATE,IAM cloud
    class RP,KP runtime
    class DB data
```

Arrows mean different things in different parts of this overview. GitHub provides source and configuration; Harness orchestrates delivery; ECR stores images; Kubernetes runs them. Terraform manages the AWS resources, not the application release. The delegate location is provisional; it may need an alternative approved execution environment depending on resource and plan limits.

## 2. 📚 Five repositories, five jobs

```mermaid
flowchart LR
    V["📚 vidya<br/>Course · architecture · progress"]
    R["🖥️ rupa<br/>HTML / CSS / JS<br/>Nginx · Dockerfile · checks"]
    K["⚙️ karya<br/>FastAPI · pytest<br/>SQL migrations · Dockerfile"]
    S["🔁 setu<br/>Harness definitions<br/>Compose · Helm · smoke tests"]
    A["🏗️ adhara<br/>Terraform · bootstrap<br/>K3s install"]
    H["Harness<br/>CI + CD"]
    I["AWS infrastructure"]
    C["Kubernetes releases"]
    V -. "Guides the work" .-> R
    V -.-> K
    V -.-> S
    V -.-> A
    R -->|"Source + build context"| H
    K -->|"Source + build context"| H
    S -->|"Pipeline configuration"| H
    A -->|"Terraform apply"| I
    S -->|"Helm charts via CD"| C
    I -->|"Hosts"| C
    classDef repo fill:#E8EAFE,stroke:#626BC7,color:#24264A
    classDef exec fill:#DDF5E8,stroke:#32946A,color:#174B36
    class V,R,K,S,A repo
    class H,I,C exec
```

| Repo | Example change | What should happen |
|---|---|---|
| rupa | Change the button text | Run frontend CI and release Rupa only |
| karya | Change an API endpoint | Run backend CI and release Karya only |
| adhara | Resize EC2 | Review and apply Terraform; no app rebuild |
| setu | Change a Helm readiness probe | Review deployment config and release the affected service |
| vidya | Complete a lesson | Update progress; no deployment |

The frontend and backend are deliberately separate. You get two build contexts, two images, two ECR repositories and two independent deployment lifecycles without needing two servers.

## 3. ☁️ Inside AWS

See [the full cost breakdown](../../COSTS.md) for the estimated price of every AWS component and the rest of the delivery stack.

```mermaid
flowchart TB
    TF["Terraform CLI / approved execution"]
    USER["Laptop — authorised access"]
    subgraph ACCOUNT["AWS account — Ireland region"]
      IAM["IAM<br/>Human access · execution roles<br/>EC2 instance profile"]
      S3["S3 state bucket<br/>Versioning · encryption · locking"]
      ECR["ECR<br/>Private rupa and karya repositories<br/>Image scanning / lifecycle rules"]
      BUD["AWS Budgets<br/>Cost alerts"]
      subgraph VPC["Virtual Private Cloud"]
        IGW["Internet gateway"]
        subgraph SUB["Public subnet — one availability zone"]
          RT["Route table<br/>Outbound internet route"]
          SG["Security group<br/>Restricted inbound"]
          EC["EC2 instance<br/>Linux · K3s<br/>Size and CPU architecture TBD"]
          EBS[("EBS disk<br/>Root and retained lab data")]
          EC --- EBS
          SG --- EC
          RT --- EC
        end
        IGW --- RT
      end
    end
    TF -->|"Provision resources"| VPC
    TF -->|"Provision registries"| ECR
    TF -->|"Write state"| S3
    S3 -->|"Read state"| TF
    IAM -.-> TF
    IAM -.-> EC
    USER -->|"SSM if feasible or restricted SSH"| EC
    EC -->|"Authenticated pulls"| ECR
    EC -->|"Outbound HTTPS"| IGW
    classDef cloud fill:#FFF0D7,stroke:#C78321,color:#57370B
    classDef sec fill:#F1E5FA,stroke:#9860B3,color:#502A68
    class IAM,SG sec
    class S3,ECR,BUD,IGW,RT,EC,EBS cloud
```

| AWS component | Its job | Where you learn it |
|---|---|---|
| IAM | Identities, temporary credentials, roles and least-privilege permissions | 08–13 |
| VPC | Network boundary for the lab | 08–09 |
| Subnet / route table / internet gateway | Network placement and outbound connectivity | 09 |
| Security group | Restrict inbound and outbound traffic | 09 |
| EC2 | One virtual machine for K3s and possibly the CD delegate | 09–11 |
| EBS | Disk storage; review retention and recovery | 09–10 |
| ECR | Two private repositories for versioned Docker images | 09–12 |
| S3 | Remote Terraform state with encryption, versioning and supported locking | 09 |
| AWS Budgets | Alerts when spending approaches the target; not a hard cap | 08 |
| Systems Manager (optional) | Authenticated administration if prerequisites and permissions allow | 09–10 |

The proposed subnet has internet access without a NAT gateway. An outbound internet route alone is not enough: EC2 needs an appropriate public IP or another approved connectivity path. The app and Kubernetes API are not publicly exposed. ECR, S3 and IAM are AWS services outside the VPC boundary; IAM is global, not a regional workload. Use a single EC2 instance and no EKS, RDS, ALB, NAT gateway or custom domain for the MVP. Target under €25/month with intermittent operation, subject to current prices and actual usage.

## 4. ☸️ Inside Kubernetes

```mermaid
flowchart TD
    B["💻 Browser<br/>localhost:8080"]
    ACCESS["Authenticated kubectl port-forward<br/>or approved tunnel"]
    subgraph NODE["EC2 — K3s single node"]
      API["Kubernetes API<br/>Helm releases · controllers"]
      DNS["CoreDNS<br/>Service discovery"]
      subgraph NS["Namespace: shilpa"]
        RS["ClusterIP: rupa :80"]
        subgraph RD["Rupa Deployment"]
          RP["Pod<br/>Nginx + static UI"]
        end
        KS["ClusterIP: karya :8000"]
        subgraph KD["Karya Deployment"]
          KP["Pod<br/>FastAPI · /health · /ready"]
        end
        PS["ClusterIP: postgres :5432"]
        PG[("PostgreSQL workload<br/>SQL + persisted tasks")]
        SEC["Secret<br/>Database credentials"]
        CFG["Configuration<br/>Non-secret settings"]
        MIG["Migration step<br/>Versioned SQL"]
        PVC["PersistentVolumeClaim"]
        RS --> RP
        RP -->|"Proxy /api/"| KS
        KS --> KP
        KP -->|"SQL queries"| PS
        PS --> PG
        SEC -.-> KP
        SEC -.-> PG
        CFG -.-> RP
        CFG -.-> KP
        MIG --> PS
        PG --> PVC
      end
      PV["PersistentVolume / local storage"]
      PVC --> PV
      DNS -. "Resolve service names" .-> RP
      DNS -.-> KP
      API -. "Reconcile workloads" .-> RD
      API -.-> KD
    end
    DISK[("EBS-backed node disk")]
    PV --> DISK
    B --> ACCESS --> RS
    classDef app fill:#DDF5E8,stroke:#32946A,color:#174B36
    classDef data fill:#F1E5FA,stroke:#9860B3,color:#502A68
    classDef network fill:#E0F2FE,stroke:#0284C7,color:#164E63
    class RP,KP app
    class PG,PVC,PV,DISK,SEC data
    class RS,KS,PS,DNS,ACCESS,API network
```

The browser calls Rupa. Nginx forwards relative /api requests to Karya using Kubernetes DNS. Karya reads and writes PostgreSQL. All three are private ClusterIP services. The ports shown are the proposed defaults, to be verified against the actual code and charts.

Each app has its own Helm release, image tag, resource requests, probes as appropriate and rollout history. PostgreSQL has its own release and persistent volume. Database data should survive application redeployments; a node-local volume does not automatically survive EC2 destruction. Backups and disk retention must be reviewed separately.

## 5. 🔁 From pull request to running application

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as GitHub
    participant CI as Harness CI
    participant Reg as AWS ECR
    participant CD as Harness CD
    participant K as Kubernetes and Helm
    Dev->>Git: Open pull request
    Git->>CI: PR trigger
    CI->>CI: Checkout, lint and run tests
    CI-->>Git: Report pass or fail
    alt Checks pass and PR is approved
        Dev->>Git: Merge into main
        Git->>CI: Main trigger
        CI->>CI: Test, build and scan
        CI->>Reg: Push commit-tagged image
        Reg-->>CI: Image digest
        CI->>CD: Exact artifact reference
        CD->>K: Helm upgrade affected release
        K->>Reg: Pull approved image
        K-->>CD: Rollout and readiness result
        CD->>K: Private smoke test
        alt Verification fails
            CD->>K: Restore previous release
            K-->>CD: Verify recovery
        else Verification passes
            CD-->>Git: Record release status where configured
        end
    else Checks fail
        CI-->>Dev: Fix the failure (no release)
    end
```

Rupa and Karya follow the same pattern independently. PR jobs should not publish images or receive deployment credentials. Main builds produce an immutable version, and CD deploys that exact artifact rather than rebuilding it. Configure triggers, approvals, scanning, reports and rollback using the Harness features available to the account; the diagram is the target behaviour, not a ready-made pipeline. Database migrations need separate care: Helm rollback does not roll back database data.

## 6. 🏗️ Two different lifecycles

```mermaid
flowchart TD
    subgraph INF["Infrastructure — Adhara"]
      A["Terraform change"] --> B["Format + validate"]
      B --> C["Plan"]
      C --> D{"Review cost and permissions"}
      D -->|"Approve"| E["Apply AWS changes"]
      D -->|"Revise"| A
      E --> F["Verify infrastructure"]
      F --> G["Remote state in S3"]
    end
    subgraph APP["Application delivery — Setu"]
      H["Application change"] --> I["CI tests + image build"]
      I --> J["ECR artifact"]
      J --> L["Helm deploy"]
      L --> M{"Healthy?"}
      M -->|"Yes"| N["Release complete"]
      M -->|"No"| O["Rollback + investigate"]
    end
    F -. "Runtime available" .-> L
    classDef infra fill:#FFF0D7,stroke:#C78321,color:#57370B
    classDef app fill:#DDF5E8,stroke:#32946A,color:#174B36
    class A,B,C,D,E,F,G infra
    class H,I,J,L,M,N,O app
```

Initially, Terraform is run from an approved laptop or execution environment with manual review. Automating the infrastructure pipeline is a possible follow-up; it is not required for the first application release. Terraform state and credentials must never be committed to GitHub.

## 7. 🔐 How access and credentials fit together

```mermaid
flowchart LR
    U["Engineer<br/>Personal accounts + MFA"]
    G["GitHub<br/>Repository permissions"]
    H["Harness<br/>Connectors + secret references"]
    RUN["CI execution environment<br/>Approved temporary AWS identity"]
    D["CD delegate<br/>Scoped cluster credentials"]
    I["AWS IAM<br/>Least privilege"]
    R["ECR"]
    T["Terraform execution"]
    S["S3 state"]
    E["EC2 instance role"]
    K["Kubernetes API + RBAC"]
    P["Application pods"]
    SEC["Kubernetes Secret<br/>Database credentials"]
    U --> G
    U --> H
    U --> T
    H --> RUN
    H --> D
    RUN --> I
    T --> I
    I --> R
    I --> S
    E -->|"Registry pull permission"| R
    D --> K
    U -->|"Authorised administration"| K
    K --> P
    SEC --> P
    classDef secure fill:#F1E5FA,stroke:#9860B3,color:#502A68
    class I,SEC,K,H secure
```

The exact short-lived AWS authentication and ECR credential renewal mechanism must be implemented and tested, not assumed. Keep secrets in approved secret stores or securely injected Kubernetes Secrets, never source code, Helm values in Git or public logs. Scope permissions separately for infrastructure, image publication, image pulling and cluster deployments.

## 8. 🎯 What you'll have learned by the end

```mermaid
flowchart LR
    A["00–03<br/>Git + app fundamentals"] --> B["04–05<br/>Docker + Compose"]
    B --> C["06–07<br/>Kubernetes + Helm"]
    C --> D["08–10<br/>AWS + Terraform"]
    D --> E["11–13<br/>Harness CI/CD"]
    E --> F["14–15<br/>Troubleshooting + final demo"]
    classDef stage fill:#E0F2FE,stroke:#0284C7,color:#164E63
    class A,B,C,D,E,F stage
```

By chapter 15 you should be able to explain each arrow in these diagrams, trace a release to its source commit, diagnose a failed build or deployment, roll back an application and safely clean up the cloud lab. You don't need to understand every box today. That's what the course is for.

[Architecture reference](../../ARCHITECTURE.md) · [Back to course](../README.md) · [Start chapter 00 →](../00-the-launchpad/README.md)
