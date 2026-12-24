# Hi, I'm Maximiliano Falco 👋

**Data Engineer | DataOps** · Córdoba, Argentina (GMT-3) · Open to remote Data Engineer / DataOps roles

I build data pipelines and make sure they run reliably in production. At Claro Argentina, I turn network telemetry and operational data into trusted datasets that operations and engineering teams rely on every day.

## 🛠️ What I work on

- **ETL/ELT pipelines** with Python, SQL, Apache Airflow, PySpark, dbt and AWS, integrating REST and GraphQL APIs
- **Pipelines that are safe to rerun:** idempotent loads, controlled retries, data quality checks and data contracts
- **Observability:** monitoring and alerting with OpenSearch (ELK), Grafana and Zabbix, plus root cause analysis
- **CI/CD for data:** Git and GitHub Actions, promoting changes from sandbox to production
- **Network automation:** end-to-end use cases with Python and Ansible on the Iquall MAT platform

## ⚙️ Tech stack

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| Orchestration & processing | Apache Airflow, PySpark, dbt, Pandas |
| Cloud | AWS (S3, Glue, Lambda, Step Functions, Athena) |
| Databases | PostgreSQL, SQL Server, MongoDB, Neo4j, OpenSearch / Elasticsearch |
| Observability | OpenSearch (ELK), Grafana, Zabbix |
| DevOps | Git, GitHub Actions, Docker, Ansible |
| Projects | Kafka, Spark Structured Streaming, Delta Lake, Snowflake |

## 🚀 Featured projects

### [Cloud Data Lakehouse on AWS — Medallion & Lambda Architecture](https://github.com/maxifalco18/PI_M4)

End-to-end data lakehouse on AWS where batch and streaming orders meet in one Gold layer:

- **Ingestion:** Airbyte (PostgreSQL, REST API) and Apache Kafka for order events
- **Processing:** PySpark on AWS Glue with deduplication and SCD Type 2 on customers (Delta Lake)
- **Orchestration & CI/CD:** Apache Airflow on Docker, unit tests and deploys with GitHub Actions
- **Governance & serving:** custom data quality framework, KMS / Lake Formation, Amazon Athena

### [DataOps Reliable Pipeline](https://github.com/maxifalco18/dataops-reliable-pipeline)

Runnable reference for the practices that keep a pipeline trustworthy in production:

- **Data contracts** with quarantine for invalid records (no silent drops)
- **Idempotent incremental loads:** upserts on the primary key and a log of processed files, committed atomically
- **Data quality gates** (freshness, nulls, uniqueness, quarantine ratio) that fail the run or alert
- **Observability:** JSON logs, run audit table, Slack-compatible alerts; Airflow DAG, tests and CI

### [Snowflake + dbt Secure Data Sharing](https://github.com/maxifalco18/snowflake-dbt-secure-data-sharing)

Clean-room pattern to share audience overlaps between partners without exposing personal data:

- **Ingestion:** Snowpipe, `COPY INTO`, Streams and Tasks over an S3 stage
- **Modeling:** dbt incremental merge, enforced model contracts, reusable macros for PII hashing
- **Governance:** masking, row access, projection and aggregation policies, exposed through a secure view and share
- **Local checks:** a DuckDB simulation tests re-runs and small-group suppression without a Snowflake account

## 📂 Other projects

- **[proyecto_integrador_M3](https://github.com/maxifalco18/proyecto_integrador_M3)** — Airbnb NYC pipeline: multi-source ingestion into Snowflake, orchestrated with Airflow, with tests and CI
- **[proyecto_integrador_M2](https://github.com/maxifalco18/proyecto_integrador_M2)** — E-commerce data warehouse: Python ingestion into PostgreSQL and a dbt star schema
- **[proyecto_final](https://github.com/maxifalco18/proyecto_final)** — Sales analytics system: Python (OOP, SQLAlchemy) + PostgreSQL, design patterns and advanced SQL

## 📜 Certifications

- Iquall NetOps Automation Professional (INAP)
- Iquall Network Automation Associate (INAA)

## 🌍 Languages

Spanish (native) · English (full professional) · German (elementary)

## 📫 Let's connect

[LinkedIn](https://www.linkedin.com/in/maximilianofalco/) · maxifalco18@gmail.com
