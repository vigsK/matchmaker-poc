# Query Consistency on AWS

When a company moves from one database to another, someone has to prove that every report still returns the same numbers. This project automates that check: it runs the same queries on two database engines in parallel, compares the results and reports any row that differs.

**Result:** 20 of 20 query pairs matched in both recorded end-to-end runs on AWS, over a 50,000-row orders table.

| | |
|---|---|
| **Problem** | Replace a spreadsheet of queries and a manually run script |
| **Built with** | Step Functions, ECS Fargate, RDS, S3, Secrets Manager, EventBridge, SNS, Terraform, Python |
| **Scale of the build** | 56 AWS resources, with one command to create them and one to remove them |
| **Status** | Working proof of concept, run in a sandbox account in June 2026 |

The target scenario is Oracle to Snowflake. To keep it free of licences and easy to reproduce, PostgreSQL and MySQL stand in for them.

## How it works

```mermaid
flowchart LR
    E["EventBridge<br/>daily schedule"]:::a --> P["Prepare<br/>read the query list"]:::b --> M["Compare<br/>one container per query"]:::b
    M <--> PG[("PostgreSQL")]:::d
    M <--> MY[("MySQL")]:::d
    M --> G["Aggregate"]:::b --> R["Report in S3<br/>and SNS alert"]:::c
    classDef a fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef b fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef c fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef d fill:#ffedd5,stroke:#ea580c,color:#7c2d12
```

1. A scheduled Step Functions workflow reads the query pairs from an Excel file.
2. A distributed map starts one Fargate container per query, up to 10 at a time.
3. Each container runs its query on both engines and compares the two results.
4. A final step writes one pass or fail report and sends a notification.

## The hard part: deciding what "the same" means

Two engines can return the same answer in different forms: rows in another order, `310` instead of `310.00`, or dates in another format. A plain comparison would raise false alarms all day.

Each value is first converted to a standard form, with numbers rounded to six decimal places. The rows are then sorted and fingerprinted with SHA-256. If the fingerprints differ, the job works out exactly which rows caused it. Given one changed value, it returns:

```json
{
  "consistent": false,
  "postgres_row_count": 3,
  "mysql_row_count": 3,
  "diff": {
    "row_count_match": true,
    "only_in_postgres": [["Books", "1200.5"]],
    "only_in_mysql": [["Books", "1200.75"]]
  }
}
```

## Design decisions

| Decision | Why |
|---|---|
| A mismatch is a result, not a failure | The job only fails and retries on real errors, such as a lost connection. A mismatch is reported once and never retried. |
| One failed query does not stop the rest | The error is saved and appears in the report beside the other results. |
| At most 10 queries at once | Finishes faster than running one by one, without overloading the databases being checked. |
| One container image with four modes | Seeding, preparing, comparing and reporting share one build, so they cannot drift apart. |
| Identical test data from a fixed seed | Any mismatch must come from the query or the comparison, not the data. |
| Databases in private subnets | They accept connections only from the job containers. Passwords live in Secrets Manager. |

## Limitations

- **Memory:** each comparison loads both results into memory. Millions of rows would need the fingerprint calculated inside the database.
- **Precision:** differences smaller than six decimal places are ignored.
- **Not production settings:** the databases run in one availability zone without storage encryption, because the sandbox restricted both cost and services.
- **Database type:** the Terraform deploys small RDS instances. The sandbox blocked Aurora Serverless v2, the original choice, so some of the design notes below still describe Aurora.

## Run it

You need an AWS account, Terraform 1.5+, AWS CLI v2, Python 3 and `make`. Docker is not needed, because the image is built in AWS.

```bash
cd SAMPLE_POC
make deploy PROFILE=your-profile REGION=us-east-1
make run PROFILE=your-profile REGION=us-east-1       # runs the checks and prints the report
make destroy PROFILE=your-profile REGION=us-east-1   # stops all charges
```

The databases and the NAT gateway cost money for as long as they exist, so destroy the stack when you finish.

## Explore further

| Topic | Where |
|---|---|
| Comparison logic | [`comparison.py`](SAMPLE_POC/src/app/comparison.py) and [its deep dive](SAMPLE_POC/COMPARISON_AND_OUTPUT_DEEPDIVE.md) |
| Workflow definition | [`statemachine.asl.json`](SAMPLE_POC/infra/statemachine.asl.json) and [pipeline deep dive](SAMPLE_POC/PIPELINE_DEEPDIVE.md) |
| The 20 query pairs | [`queries.py`](SAMPLE_POC/src/app/queries.py) |
| Network design | [VPC architecture](SAMPLE_POC/VPC_ARCHITECTURE.md) |
| Design rationale | [Architecture](SAMPLE_POC/ARCHITECTURE.md) |
