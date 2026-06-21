# Docker for Data Engineers

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://docker.com)
[![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)](https://airflow.apache.org)
[![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)](https://kafka.apache.org)
[![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)](https://spark.apache.org)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)](https://getdbt.com)

## Overview

Docker Compose stacks for spinning up a full local data engineering environment. Each stack is self-contained and production-inspired — the same patterns used in actual dev/test environments before deploying to Azure or AWS.

---

## Stacks

| Folder | What it runs | Use case |
|--------|-------------|----------|
| `airflow/` | Airflow 2.8 + PostgreSQL + Redis | Local DAG development and testing |
| `kafka-spark/` | Kafka + Zookeeper + Spark + Schema Registry | Streaming pipeline development |
| `postgres-dbt/` | PostgreSQL + dbt + pgAdmin | Local dbt development without cloud costs |
| `monitoring/` | Prometheus + Grafana + cAdvisor | Monitor your data stack containers |

---

## Quick Start

```bash
# Airflow local dev
cd airflow && docker compose up -d
# → http://localhost:8080 (admin/admin)

# Kafka + Spark streaming
cd kafka-spark && docker compose up -d
# Kafka UI → http://localhost:8090
# Spark UI → http://localhost:4040

# dbt + Postgres
cd postgres-dbt && docker compose up -d
# pgAdmin → http://localhost:5050
```
