# ReviewSense Data

Data engineering, streaming, and analytics pipeline for ReviewSense.

## Project Structure

- `kafka/` — Event streaming producers and consumers
- `spark/` — Batch and streaming data processing jobs
- `airflow/dags/` — Workflow orchestration DAGs
- `dbt/` — Data transformation models (`staging`, `intermediate`, `marts`) and tests
- `schemas/` — Avro/JSON/Protobuf schemas for event contracts
- `trino/queries/` — Federated SQL queries
- `tests/` — Integration and pipeline tests
