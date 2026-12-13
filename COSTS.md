# 💶 What will Shilpa cost?

Price reference date: 13 December 2026. This is a planning estimate, not a quotation or a record of actual spending.

The goal is to keep the learning lab below €25/month by stopping compute when it isn't needed. Running it continuously will cost more. We are not provisioning anything as part of this estimate.

## Assumptions

- One AWS account, Ireland region (eu-west-1), Linux on-demand EC2, one availability zone.
- Candidate server: t4g.medium (2 vCPU, 4 GiB ARM64). This is a costing choice, not a final sizing decision. Validate all images and the Harness delegate on ARM64 and check memory requirements before provisioning.
- 730 hours for a continuously running month; 160 hours for a practice month (roughly 8 hours on 20 days).
- 30 GB gp3 EBS total, including the OS, containers and approximately 5 GB planned database usage on the same disk. No separate database disk in the baseline.
- One automatically assigned public IPv4 address while running, released when stopped; no retained Elastic IP.
- 5 GB combined ECR image storage, 1 GB or less of versioned S3 state and light requests.
- Local Docker/Kind practice, one environment, small traffic, basic ECR scanning, no paid monitoring, no extra CI runner or delegate server.
- Illustrative conversion USD 1 = EUR 0.92; not a live exchange rate. Prices exclude VAT, with an illustrative 23% Irish VAT scenario below. Actual tax and billing currency depend on account details. No introductory credits or discounts assumed.

## Monthly cost breakdown

| Component | Unit price / assumption (USD) | 730h (USD) | 160h (USD) |
|---|---|---:|---:|
| EC2 t4g.medium | $0.0368/hour | 26.864 | 5.888 |
| EBS gp3 | 30 GB × $0.088/GB-month | 2.64 | 2.64 |
| Public IPv4 | $0.005/hour | 3.65 | 0.80 |
| ECR private image storage | 5 GB × $0.10/GB-month | 0.50 | 0.50 |
| S3 state and requests | 1 GB × $0.023 plus small request allowance | 0.05 | 0.05 |
| Other baseline services and tools | See inventory below | 0 | 0 |
| **Total USD before tax** | | **33.704** | **9.878** |
| **Total EUR before tax** | USD × 0.92 | **31.01** | **9.09** |
| **Total EUR with illustrative 23% VAT** | USD × 0.92 × 1.23 | **38.14** | **11.18** |

Rounded individual EUR figures may differ from totals by a cent. The 160-hour estimate is not a forecast of the learner's actual usage.

## Every service in our architecture

| Service / component | Baseline charge | Why / caveat |
|---|---|---|
| EC2 Linux | Included above | One shared server for Kubernetes, apps and database; candidate for the CD delegate |
| EBS gp3 | Included above | Provisioned disk is billed even when EC2 is stopped; included baseline IOPS/throughput only |
| PostgreSQL | $0 extra | Open-source database inside K3s; uses the already-budgeted CPU, RAM and EBS disk |
| K3s / Kubernetes | $0 extra | Self-managed control plane, pods, deployments, services, CoreDNS, Secrets, ConfigMaps, RBAC, probes, namespace, PVC/PV and controllers share EC2 |
| VPC | $0 extra | Standard VPC, subnet, route table, internet gateway, security group and ordinary network interfaces have no separate hourly charge in this design |
| Public IPv4 | Included above | In-use and retained idle public IPv4 are billable; automatically assigned address assumed released on stop |
| ECR | Included above | Two private repositories, immutable tags, lifecycle policies; storage billed by GB, same-region pulls to EC2 assumed free |
| ECR basic scanning | $0 extra assumed | Do not enable paid enhanced scanning via Inspector without reviewing price |
| S3 | Included above | State, versions, requests and native S3 lock file; use SSE-S3 rather than a customer-managed KMS key for baseline |
| IAM | $0 extra | Roles, policies, instance profile, MFA, temporary credentials and standard Identity Center usage; optional external identity services not included |
| AWS Budgets | $0 extra | Ordinary budget alerts; do not assume budget is a hard spending cap |
| Systems Manager / Session Manager (optional) | $0 extra assumed | Standard EC2 session access; extra logging, storage, advanced features or endpoints may cost money |
| Data transfer | $0 assumed | Low traffic within same region; stay within AWS's account-wide 100 GB monthly internet egress allowance; excess and cross-region traffic may be charged |
| GitHub | $0 assumed | Free repositories, PRs and basic workflow; paid repository features or other metered services not required |
| Harness CI and CD | $0 conditional | Stay within account's Free plan; check build resource class, deployment events, connectors and available features |
| Harness delegate | $0 incremental conditional | Runs on the budgeted node if feasible or an existing approved environment; separate compute adds cost |
| Terraform CLI / Helm / AWS CLI / kubectl | $0 extra | Local tools; no paid Terraform Cloud/HCP workspace assumed |
| Docker Engine / Compose / Kind | $0 extra cloud cost | Run locally; check Docker Desktop licensing and employer permissions separately |
| Python / FastAPI / pytest / Nginx / HTML / CSS / JS / Linux | $0 extra | Open-source or standard local tools, no paid application licences assumed |
| ChatGPT browser mentor | Separate | Existing/free access assumed; any optional subscription is a personal learning expense, not AWS hosting |
| GitHub connector / local editor | $0 incremental assumed | Availability and licensing depend on the learner's account; no paid AI editor required |

No EKS, RDS, NAT gateway, load balancer (ALB/NLB), public app endpoint, Route 53/custom domain, managed monitoring, paid secret store, separate environments or GitOps service is required. Future features such as Jenkins, EKS/RDS, ingress, security scanning and monitoring are not deployed or priced into the MVP. Jenkins itself is open source but a separate host would be extra.

## Harness: confirm the free allowance before building

The public Harness pricing page currently describes a Free plan with 1,000 monthly subscription units and separate meters for repositories built, build minutes, deployment events and optional capabilities. Two repositories built would use 120 units under the published 60-units-per-repository rate, before build minutes and deployments. An older CI subscription document describes 2,000 monthly cloud credits; do not treat these as additional or interchangeable allowances. Confirm which plan and rate card your actual account uses, which machine class is selected, and whether required CI/CD features are available. Record usage after the first pipelines.

Keep images in ECR, infrastructure in local Terraform, and the database in K3s; don't enable unrelated paid Harness modules. Do not upgrade or enable billable usage without approval. If free hosted execution is unavailable, an approved existing execution environment may be possible, but any additional compute must be priced separately.

## Cost scenarios

| Scenario | USD before tax | Approx. EUR before tax | Approx. EUR incl. illustrative VAT |
|---|---:|---:|---:|
| Stopped entire month, retain storage/state/images | 3.19 | 2.93 | 3.61 |
| 80 hours/month | 6.534 | 6.01 | 7.39 |
| 160 hours/month | 9.878 | 9.09 | 11.18 |
| 240 hours/month | 13.222 | 12.16 | 14.96 |
| 730 hours/month | 33.704 | 31.01 | 38.14 |
| 730h x86 t3.medium instead ($0.0456/h) | 40.128 | 36.92 | 45.41 |
| 730h ARM t4g.large, 8 GiB ($0.0736/h) | 60.568 | 55.72 | 68.54 |

These alternatives retain the same disk, registry and IP assumptions. The t3.medium is an x86 alternative if ARM compatibility fails; the t4g.large is an option if the combined K3s and delegate memory demand is too high. Neither is an approved purchase. Formula: monthly USD = 3.19 + running hours × (instance hourly rate + 0.005), assuming IP is released when stopped. For the 4 GiB baseline, the €25 VAT-inclusive target allows roughly 452 running hours/month before extras (use a smaller practical limit for headroom).

## Charges that could surprise you

| Potential extra | Cost treatment |
|---|---|
| Retained Elastic IP | $0.005/hour even when idle; up to $3.65/month per address |
| Extra EBS disk | $0.088/GB-month; 5 GB separate disk adds $0.44/month |
| EBS snapshots / database backups | Not in baseline; budget for actual retained snapshot GB and S3 backup storage/requests; verify regional snapshot rate before enabling |
| Burstable EC2 CPU credits | Unlimited mode can bill surplus credits; monitor usage or use Standard mode with its throttling trade-off |
| More ECR images | $0.10/GB-month; use lifecycle rules that retain enough known-good releases for rollback |
| More S3 versions / requests | Small for this lab, but billed; review version retention without jeopardising state recovery |
| Outbound data transfer | Beyond account-wide free allowance, Ireland internet egress commonly starts at $0.09/GB; verify applicable tier |
| CloudWatch / CloudTrail / SSM logging | Additional log ingestion, storage, custom metrics and optional trail/data events may be billable; no paid setup assumed |
| Inspector enhanced scanning / KMS customer keys / Secrets Manager | Optional paid features, excluded; check their rate cards before enabling |
| Extra delegate/runner compute | Add the full instance, disk and IP cost or hosted build charges; no separate server budgeted |
| Docker Hub pull limits / paid tooling | No paid subscription assumed; verify account limits and any required licensing |
| Harness overages or paid plan | Not estimated without the actual plan/rate card; avoid enabling paid usage |
| Taxes and currency changes | Final invoice can vary; the EUR and VAT examples are illustrative |

Allow a contingency of around €5/month for light backups and unexpected usage when planning intermittent practice; this is a reserve, not a measured charge or guarantee. If the delegate needs an extra server or a paid plan is required, recalculate before proceeding.

## Keeping the bill low

1. Set actual and forecast AWS Budget alerts (e.g. €10, €20 and €25 or their billing-currency equivalents) before provisioning. Verify notification delivery. Alerts do not stop resources automatically.
2. Run local exercises first. Start EC2 when needed and stop it through the approved console/CLI after practice; the app and any on-node delegate will be offline while stopped.
3. Check that the public address is automatically assigned and released on stop. Update the approved access path when it changes; never open Kubernetes or the app broadly.
4. Keep ECR images and S3 state versions under sensible retention policies. Protect state and retain working rollback artifacts.
5. Check Billing / Cost Explorer and Harness usage regularly. Review extra logs, CPU credits, disk sizes and scan settings.
6. Before teardown, back up wanted database data, review the Terraform destroy plan and verify leftover EBS volumes, snapshots, IPs, registries and state. Stopping is not the same as deleting; never delete the state backend prematurely.

## Pricing references

Checked 13 December 2026. Regional rates and plan limits can change; use the AWS Pricing Calculator before actual provisioning.

- [AWS Pricing Calculator](https://calculator.aws/)
- [EC2 on-demand pricing, CPU credits and transfer](https://aws.amazon.com/ec2/pricing/on-demand/) and [Ireland instance rate comparison](https://ec2-prices.designobo.com/finder?region=eu-west-1)
- [EBS pricing](https://aws.amazon.com/ebs/pricing/) and [Ireland regional gp3 rate](https://aws-pricing.com/eu-west-1.html)
- [VPC and public IPv4 pricing](https://aws.amazon.com/vpc/pricing/)
- [ECR pricing](https://aws.amazon.com/ecr/pricing/) and [basic scanning documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-basic.html)
- [S3 pricing](https://aws.amazon.com/s3/pricing/) and [Ireland S3 rate comparison](https://costfluent.com/tools/storage/aws/eu-west-1)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [Systems Manager pricing](https://aws.amazon.com/systems-manager/pricing/)
- [Inspector pricing](https://aws.amazon.com/inspector/pricing/)
- [Harness pricing and free units](https://www.harness.io/pricing?module=cd)
- [Harness CI cloud calculator](https://www.harness.io/products/continuous-integration/credits-calculator)
- [GitHub pricing](https://github.com/pricing)

[Back to course](learning-path/README.md) · [Architecture](ARCHITECTURE.md) · [Chapter 08 — Cloud camp](learning-path/08-cloud-camp/README.md)
