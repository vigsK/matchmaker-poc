<h1 align="center">
  <img src=".github/banner.svg" alt="Query Consistency POC: Do two database engines return the same answers?" width="100%">
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-C2410C?style=for-the-badge" alt="AWS">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Docker-1D63ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/MySQL-356A8A?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
</p>

Verifies that a set of large queries returns **identical results** across two
different relational database systems — the cloud-native replacement for an
on-prem "Excel of queries + a Python script that runs them on Oracle and
Snowflake and diffs the output".

The scenario is **Oracle vs Snowflake**. For a license-free, reproducible,
*serverless + on-demand* POC, the two systems are emulated with two **Amazon
Aurora Serverless v2** clusters:

| Brief        | This POC                        | Role                       |
|--------------|---------------------------------|----------------------------|
| Oracle       | Aurora **PostgreSQL** Serverless v2 | "system A"             |
| Snowflake    | Aurora **MySQL** Serverless v2      | "system B"             |
| Harbor       | Amazon **ECR**                  | private image registry     |
| Python script| Custom image on **ECS Fargate** | prep / compare / aggregate |
| Orchestration| **Step Functions** Distributed Map | one parallel branch/query |

Everything is serverless and on-demand: Aurora Serverless v2 (scales to
`min_acu` when idle), Fargate (no servers), Step Functions, EventBridge
Scheduler, CodeBuild, S3, SNS.

---

## 🧱 Architecture

```mermaid
flowchart LR
    E["EventBridge<br/>daily schedule"]:::a --> P["Prepare queries<br/>Fargate"]:::b --> M["Compare each query in parallel<br/>Step Functions map, Fargate"]:::b
    M <--> PG[("Aurora PostgreSQL<br/>system A")]:::d
    M <--> MY[("Aurora MySQL<br/>system B")]:::d
    M --> G["Aggregate<br/>Fargate"]:::b --> R["Report in S3<br/>and SNS alert"]:::c
    classDef a fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef b fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef c fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef d fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef e fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

<details>
<summary><b>Detailed diagram</b></summary>

```
                           EventBridge Scheduler (daily, cron UTC)
                                        │ StartExecution
                                        ▼
┌─────────────────────────────  AWS Step Functions (STANDARD)  ───────────────────────────┐
│                                                                                          │
│  Initialize ──► PrepareQueries ──►  CompareAllQueries (DISTRIBUTED MAP) ──► Aggregate ──► │
│  (run_id =      (Fargate: prep)     ┌───────────────────────────────────┐   (Fargate:    │
│   exec name)     reads xlsx,        │ ItemReader: s3://…/queries.json    │    aggregate)  │
│                  writes             │ for each query (MaxConcurrency=N):  │    report.json │
│                  queries.json       │   RunComparison (Fargate: compare)  │   + SNS notify │
│                                     │     ├─ run PG  query  ┐             │                │
│                                     │     ├─ run MySQL query ┘ compare     │                │
│                                     │     └─ write results/<qid>.json     │                │
│                                     │ ResultWriter: s3://…/map-output/    │                │
│                                     └───────────────────────────────────┘                │
└──────────────────────────────────────────────────────────────────────────────────────────┘
        │ ecs:runTask.sync                              ▲ GetSecretValue          │ SNS
        ▼                                               │                         ▼
   ECS Fargate (custom image from ECR)  ───────────►  Secrets Manager     SNS topic (results)
        │   ▲                                            (pg / mysql)
        │   │ pull image                                   ▲
        │   │                                              │ host/user/pass
        ▼   │                            ┌─────────────────┴─────────────────┐
  VPC private subnets ──► NAT GW ──► Internet (ECR/STS/SNS)                   │
        │  └─ S3 Gateway Endpoint ──► Amazon S3 (queries, results, reports)   │
        ▼                                                                     │
   Aurora Serverless v2:  PostgreSQL cluster   +   MySQL cluster  ◄───────────┘
        ▲
        │ docker build + push
   CodeBuild ◄── source.zip (Dockerfile + app) in S3   ──►  ECR repository
```

</details>

See **[ARCHITECTURE.md](SAMPLE_POC/ARCHITECTURE.md)** for component-level detail and design
rationale.

---

## 📁 Repository layout

```
src/                     # build context (zipped to S3, built by CodeBuild)
  Dockerfile             # python:3.12-slim + deps
  buildspec.yml          # CodeBuild: build + push to ECR
  requirements.txt
  app/
    main.py              # entrypoint; dispatch on MODE
    queries.py           # 20 query pairs + schema (single source of truth)
    seed.py              # MODE=seed   - deterministic identical data into both DBs
    prep.py              # MODE=prep   - xlsx -> dataframe -> queries.json (S3)
    compare.py           # MODE=compare- run one query on both, compare, write result
    aggregate.py         # MODE=aggregate - collect verdicts -> report.json + SNS
    comparison.py        # order-independent hash + row-diff
    db.py / config.py / s3util.py
infra/                   # Terraform (one resource group per file)
  network.tf security.tf s3.tf secrets.tf rds.tf ecr.tf codebuild.tf
  iam.tf ecs.tf stepfunctions.tf statemachine.asl.json scheduler.tf sns.tf
  variables.tf outputs.tf locals.tf providers.tf versions.tf
  seed/queries.xlsx      # generated sample workbook (uploaded to S3)
scripts/                 # gen_excel.py, build_and_push.sh, seed.sh, run_pipeline.sh, destroy.sh
Makefile                 # one-command orchestration
```

---

## 🚀 Prerequisites

- AWS credentials (this POC uses the `sandbox1` profile by default)
- Terraform >= 1.5, AWS CLI v2, Python 3, `make`
- **No local Docker needed** — the image is built in the cloud by CodeBuild.

---

## 🚀 Deploy (one command)

Run these from the `SAMPLE_POC` folder.

```bash
make deploy            # excel + terraform apply + CodeBuild + seed
make run               # start one Step Functions run and print the report
```

For another account/region:

```bash
make deploy PROFILE=myprofile REGION=eu-west-1
```

### Or step by step

```bash
make excel             # regenerate infra/seed/queries.xlsx from queries.py
make apply             # provision VPC, Aurora x2, ECR, CodeBuild, ECS, SFN, ...
make build             # CodeBuild builds the image and pushes to ECR
make seed              # load identical synthetic data into both Aurora clusters
make run               # execute the consistency workflow, print report.json
```

---

## 🎯 What "consistent" means

For every query the PostgreSQL and MySQL result sets are compared
**order-independently**:

1. each cell is canonicalised (NULLs, decimals rounded to 6 dp, dates, etc.),
2. rows are sorted and SHA-256 fingerprinted,
3. the verdict is `consistent` iff row counts **and** fingerprints match.

On a mismatch the per-query result includes a **row-level diff**
(`only_in_postgres` / `only_in_mysql`, capped at 50 rows) so you can see exactly
where the engines diverge. Results land in S3 and a summary is published to SNS:

```
s3://<bucket>/runs/<run_id>/queries.json      # prep output (Map ItemReader input)
s3://<bucket>/runs/<run_id>/results/<qid>.json # per-query verdict
s3://<bucket>/runs/<run_id>/report.json        # aggregated PASS/FAIL summary
```

---


## 💰 Cost & teardown

> [!WARNING]
> Idle cost is dominated by the single NAT Gateway (~\$0.045/hr) and Aurora at
> `min_acu` (0.5 ACU x2).

To remove everything:

```bash
make destroy
```

S3 (`force_destroy`) and ECR (`force_delete`) are emptied automatically; secrets
use a 0-day recovery window so re-applies don't collide.
