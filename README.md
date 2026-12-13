# Teradata → Databricks Lakehouse Migration

End-to-end migration of enterprise data from an on-prem **Teradata** warehouse to **Databricks**, using the Medallion architecture (Bronze → Silver → Gold). PII is masked during Bronze-to-Silver, data-quality checks gate every layer, and curated Gold tables power a **Power BI** dashboard.

## Architecture

```mermaid
flowchart LR
    A[("Teradata<br/>On-Prem")] -->|"Extract (JDBC)"| B["Bronze<br/>Raw Delta"]
    B -->|"PII Masking<br/>+ Cleansing"| C["Silver<br/>Masked & Validated"]
    C -->|"Aggregation<br/>+ Business Logic"| D["Gold<br/>Curated Marts"]
    D --> E["Power BI<br/>Dashboard"]

    Q1{{"DQ Checks"}} -.-> B
    Q2{{"DQ Checks"}} -.-> C
    Q3{{"DQ Checks"}} -.-> D
```

## Pipeline Flow

```mermaid
sequenceDiagram
    participant T as Teradata
    participant B as Bronze
    participant S as Silver
    participant G as Gold
    participant P as Power BI
    T->>B: Ingest raw tables
    B->>S: Mask PII (hash / tokenize)
    S->>S: Validate nulls, duplicates, schema
    S->>G: Build aggregates
    G->>G: Reconcile row counts vs source
    G->>P: Serve via Databricks SQL
```

## Key Features

- **Ingest:** Raw Teradata extracts land in immutable Bronze Delta tables
- **Protect:** PII columns hashed or tokenized before reaching Silver
- **Validate:** Null, duplicate, schema, and row-count reconciliation checks
- **Serve:** Gold marts feed interactive Power BI reports

## Tech Stack

Teradata · Databricks · PySpark · Delta Lake · Databricks Workflows · Power BI

## Quick Start

1. Configure Teradata and Databricks credentials via secret scope
2. Run the Bronze → Silver → Gold notebooks or workflow
3. Connect Power BI to the Gold SQL warehouse

## Power BI Dashboard
<img width="1070" height="554" alt="image" src="https://github.com/user-attachments/assets/06dc40ce-04ac-4a03-93d8-2372610d0134" />


