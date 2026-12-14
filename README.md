### Hi, I'm Nurman Ridho 👋

**Software Engineer — Backend, Data Platform & Cloud Infrastructure**
📍 Indonesia (GMT+7 — Full Timezone Overlap with SG / MY / AU & Async Global) • 🌐 Open to Remote Roles (SGD / MYR / AUD / USD / EUR)

---

### ⚡ Production Track Record (4.5+ Years)

- **Proven Cross-Border Remote Operator:** Architecting & running production backend services (**Golang, PHP, SQL**), relational cloud databases (**AWS RDS, S3**), and automated **GitHub Actions** CI/CD across **4 live multi-tenant SaaS platforms** for a **Malaysian tech company** (**99.5%+ uptime**, **-60% deployment lead time**), alongside nationwide containerized CI/CD infrastructure for **Suzuki Indonesia**.
- **FinTech & High-Concurrency Event Systems:** Engineered production **Golang (Gin)** microservices, **Redis Pub/Sub** asynchronous financial event streams, and full-stack observability (**Prometheus, Grafana, ELK Stack**) across **Digital Banking & POS** systems.
- **End-to-End Data Platform Engineering:** Bridging raw API & real-time stream ingestion (**Python, Go, PyArrow Snappy Parquet, S3/MinIO**) with tested analytical warehouses (**Apache Airflow, PostgreSQL, dbt Kimball Star Schema, SCD Type 2 snapshots, incremental marts & automated quality contracts**).

---

### 🛠️ Core Tech Stack

| Pillar | Technologies |
| :--- | :--- |
| **Data Engineering & BI** | Apache Airflow, dbt Core (Kimball Star Schema, SCD Type 2, Incremental Marts, Data Quality Tests), PostgreSQL DW, Apache Parquet (PyArrow Snappy), AWS S3 / MinIO, Metabase |
| **Backend & Event Streaming** | Go (Golang — Gin, Echo, Concurrency), Python (FastAPI, Flask, ETL Scripting), Advanced SQL (CTEs, Window Functions, Query Tuning), Redis Pub/Sub, REST APIs, PHP |
| **Cloud & Platform (IaC)** | Docker, Kubernetes (EKS, k3s), Terraform, Ansible, AWS (RDS, S3, EC2), GitHub Actions & Jenkins CI/CD, Linux, Prometheus, Grafana, ELK |

---

### 🚀 Featured Data & Platform Project

📊 **[Global Remote Job & Cross-Border FX Arbitrage Lakehouse (`de-capstone`)](https://github.com/emhandho/de-capstone)**
End-to-end **Medallion Data Lakehouse & Streaming ELT Platform** solving cross-border compensation opacity and FX spread leakage (`Bank SWIFT ~3.0%` vs. `Wise/Deel ~0.65%` vs. live `Indodax USDT/IDR` order-book liquidity):

- **Bronze Lakehouse & Live Stream:** Python + PyArrow ingestion archiving live remote tech job APIs and official ECB central-bank FX rates into date-partitioned **Snappy Parquet on S3 (MinIO)**, paired with a **Redis Pub/Sub** streamer capturing real-time Indodax `USDT/IDR` order-book bids/asks.
- **Idempotent Orchestration:** Hourly **Apache Airflow** DAG using atomic JSONL file rotation (`os.replace`) and batch PostgreSQL upserts (`ON CONFLICT DO NOTHING / DO UPDATE`) for zero-duplicate replayability.
- **Kimball Warehouse & Quality Suite:** **PostgreSQL 16 + dbt Core** implementing regex salary cleaning, **SCD Type 2 snapshots**, normalized company dimensions, an **incremental net-IDR payout arbitrage fact mart**, and automated PK/FK referential + singular financial-bounds tests, served via **Docker Compose & Metabase BI**.

---

📫 **Reach me:** [LinkedIn](https://linkedin.com/in/emhandho) • [nurmanrdh@gmail.com](mailto:nurmanrdh@gmail.com)
