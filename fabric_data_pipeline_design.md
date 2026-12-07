# Enterprise-Ready Fabric Data Pipeline Design

## 1. Introduction

This document describes the design, best practices, and implementation steps for building enterprise-ready data pipelines in Microsoft Fabric. The design follows Microsoft's recommended Medallion architecture (Bronze -> Silver -> Gold) and introduces modular pipelines per subject area, parameterization, granular monitoring, and alerting. The goal is to create a **flexible, scalable, and supportable framework** for data ingestion, transformation, and delivery that can serve multiple teams (Inventory, Sales, Marketing, Finance, etc.) in a consistent manner.

***

## 2. Guiding Principles

* **Separation of Concerns**: Ingestion, transformation, and publishing are decoupled.
* **Metadata-Driven Design**: Pipelines and notebooks are parameterized and driven by manifests/control tables.
* **Reusability**: Shared generic notebooks handle common operations (load, persist, logging).
* **Observability**: Granular logging, monitoring dashboards, and automated alerts.
* **Security & Governance**: All secrets in Key Vault, role-based access control, CI/CD governance.
* **Domain-Driven Modularity**: Each team/module (Inventory, Sales, Marketing, Finance) is logically separated but follows the same architecture.
* **Data-as-Product Mindset**: Treat Gold datasets as governed data products with ownership, SLAs, and contracts.

***

## 3. Architecture Overview

### 3.1 Medallion Layers

* **Bronze Layer**: Raw ingestion (truncate-and-load or incremental) from source systems.
* **Silver Layer**: Cleansed, standardized, conformed data. Business logic applied via reusable transformation templates.
* **Gold Layer**: Curated dimensional and fact models for reporting, semantic models (Power BI), and ML feature store integration.

### 3.2 Module-Based Organization

Each domain/project/team (Inventory, Sales, Finance, etc.) has its own module structure:

```
DomainName/
├── 01-ingest-bronze (pipeline)
├── 02-transform-silver (pipeline)
├── 03-load-gold (pipeline)
└── shared/
    ├── notebooks/
    ├── metadata/watermark table
    └── tests/data quality checks
```

> **Note:** The above hierarchy is a reference structure. The actual hierarchy will follow the same pattern as the existing Synapse implementation.

![Pipeline hierarchy from Synapse](.gitbook/assets/data_pipeline_design_p2_img1.png)

* Shared templates ensure new teams onboard quickly without duplicating logic.
* Workload isolation ensures one team's failures don't affect others.

***

## 4. Bronze Layer Design

### 4.1 Features

* **Two load modes**: full reload (truncate) or incremental (only new/changed rows).
* **Control tables**: a simple database table keeps track of each source table, how to load it, and where to store it.
* **Generic process**: one reusable notebook or pipeline activity can load _any_ table.
* **Schema drift support**: if columns get added or removed in the source, the load continues instead of failing.
* **Alerts**: only fail if a _critical field_ (like the incremental key) disappears. Otherwise, just log a warning.

### 4.2 Implementation Steps

* **Control & Watermark tables**
  * Store metadata (table name, connection info, load type, watermark column).
  * Track schema history (what columns exist, when they appeared/disappeared).
* **Pipeline setup**
  * Use Fabric Data Factory Pipelines.
  * Pipeline fetches the list of tables from the control table.
  * Runs a **ForEach loop** to call one generic notebook for each table.
* **Generic Notebook**
  * Reads source data.
  * Decides whether to reload everything or just new data since the last watermark.
  * Writes data into the Bronze table (Delta).
  * Updates watermark and logs run stats (row counts, schema changes, etc.).
* **Schema Evolution (Bronze rules)**
  * If new columns show up -> add them automatically.
  * If columns disappear -> don't fail, just mark them as inactive in the schema table.
  * Always keep a snapshot of the schema to compare changes run-to-run.
  * If the incremental key column is missing -> fail and send an alert.
* **Operations & Monitoring**
  * Log every run: rows read, rows written, min/max watermark, schema changes.
  * Expose logs and lineage in Fabric monitoring tools or Power BI dashboards.

***

## 5. Silver Layer Design

### 5.1 Features

* **Separation of concerns**:
  * One notebook per table for _transformations_.
  * One shared notebook for _saving_ data consistently.
* **Standardized output**: every table's transformation produces a clean DataFrame in the same structure (common fields like `_batch_id`, `_load_ts`, `event_time`, `source_system`, `op_type`, `op_ts`, `_is_deleted`).
* **Reliable persistence**: data is written to Delta tables with upserts (MERGE), schema enforcement, and partitioning.
* **Data quality built-in**: checks for completeness, uniqueness, ranges, and referential integrity.
* **Operational safety**: staging writes + metadata logs for traceability.

### 5.2 Implementation Steps

* **Control tables** -- Keep a manifest of each Silver table (keys, schema, rules) and a registry to track column changes.
* **Transform per table** -- Each notebook cleans data, standardizes formats, deduplicates, and adds common fields like `_batch_id`, `_load_ts`, and `event_time`.
* **Save to Silver** -- A shared notebook enforces schema, fills missing columns with NULL, and writes with Delta MERGE (handles updates/deletes). Write to staging first, then promote.
* **Schema handling** -- Allow new columns, keep dropped ones as NULL, block breaking type changes, and log schema differences.
* **Change tracking** -- Keep CDC fields (`op_type`, `op_ts`), support deletes, and apply SCD Type-1/2 for dimensions.
* **Late data & backfills** -- Reprocess recent days (e.g., last 7-14), partition by `event_date`, and handle backfill ranges when needed.
* **Data quality** -- Run checks (keys, counts, nulls, ranges). Fail only on critical errors; quarantine and log non-critical ones.
* **Performance** -- Partition wisely, compact small files, and run optimize jobs. Schedule heavy loads off-peak.
* **Ops & lineage** -- Log run details (row counts, schema hash, DQ score), enable Fabric lineage, and register in the Catalog.
* **Security** -- Mask PII in views, restrict direct table access, and use Managed Identity/Key Vault.
* **Testing & release** -- Test transformations and merges with sample data; promote from dev -> test -> prod with manifests.
* **Consumption (handoff to Gold)** -- Publish stable Silver Views (with clean keys, consistent types, SCD2 dimensions, and FK-clean facts). Ensure time joins, metrics, and freshness/DQ signals are ready for Gold dashboards and models.

***

## 6. Gold Layer Design

### 6.1 Features

* Per-table transformation notebooks for facts and dimensions.
* Shared publish logic (schema enforcement, partitioning, optimize).
* Conformed dimensions with surrogate keys and history tracking.
* Facts at correct grain, foreign keys resolved to dimensions.
* Direct integration with **Power BI semantic models**.
* Data quality checks for grain, key integrity, and contract validation.
* Security, governance, and lineage enabled.

### 6.2 Implementation Steps

1. **Control & manifest** -- Maintain a manifest of Gold tables (facts/dimensions) with keys, grain, dependencies, and refresh rules.
2. **Per-table notebooks** -- Create one notebook per fact or dimension. Handle joins, surrogate key generation, conformance, and grain enforcement.
3. **Shared publish notebook (publish\_to\_gold.ipynb)** -- Apply schema enforcement, partitioning, and optimization. Save curated outputs to `/gold/` in Delta format. Log run metadata for traceability.
4. **Gold pipeline orchestration** -- Run per-table notebooks (sequentially or in parallel as needed). Call publish notebook for persistence. Trigger Power BI dataset refresh once all loads complete.
5. **Data quality & contracts** -- Validate that facts match declared grain. Ensure foreign keys link correctly to dimensions. Fail loads on contract-breaking issues; log warnings for non-critical issues.
6. **Performance & lineage** -- Partition large facts by `event_date`; compact files regularly. Enable Fabric lineage to connect Power BI models back to Silver.
7. **Security & governance** -- Expose only curated Gold tables/views to Power BI and ML. Mask or exclude sensitive fields. Register Gold tables in Catalog with business definitions and ownership.

***

## 7. Parameterization Strategy

* **Pipeline Parameters**: `module`, `environment`, `tables_list`, `run_mode` (full|incremental), `batch_id`, `date_to_process`.
* **Notebook Parameters**: Passed dynamically from pipelines.
* **Metadata Control**: Central manifests drive behavior, ensuring consistency across teams.

***

## 8. Logging, Monitoring, and Alerts

### 8.1 Logging Framework

* Centralized `control.logs` table with schema:
  * `timestamp`, `module`, `pipeline`, `table`, `batch_id`, `step`, `severity`, `message`, `record_count`, `error_code`
* Capture run-level and data-quality metrics.

### 8.2 Data Quality Checks

* Post-load checks: record counts, null checks, uniqueness checks.
* Failures logged with `severity=ERROR`.

### 8.3 Alerts

* Pipeline diagnostics -> Log Analytics.
* Event Grid subscriptions -> Logic Apps.
* Alerts via Email, Teams, or PagerDuty.
* Severity thresholds to prevent noise (WARN+, summary reports).

### 8.4 Dashboards

* Power BI monitoring dashboard sourcing from Log Analytics or control tables.
* Metrics: success rate, duration, error trends, data quality score.

**Future-Proofing**: Extend to lineage tracking with Microsoft Purview/Fabric-native lineage.

***

## 9. Idempotency & Concurrency

* Idempotent upserts with MERGE.
* Control table maintains `batch_id` and run status.
* Concurrency settings prevent overlapping runs per domain.

***

## 10. Testing & Quality Gates

* **Unit Tests**: Notebooks validated with small test datasets.
* **Integration Tests**: Validate pipeline orchestration.
* **Contract Tests**: Schema/data contracts enforced post-Silver.
* **Promotion Gates**: Prod deployment blocked on failed tests.

***

## 11. Action Items

1. **Foundation Setup**: Control tables, Log Analytics, Event Grid + Logic Apps.
2. **Bronze Layer**: Generic loader notebook + pipeline.
3. **Silver Layer**: Transform notebooks + persistence logic.
4. **Gold Layer**: Publish notebooks + Power BI refresh.
5. **Monitoring**: Dashboards, alerts, lineage integration.
6. **Governance Expansion**: Data contracts, domain ownership model, data-as-product adoption.

***

## 12. Checklist

* [ ] Domain manifests created
* [ ] Control tables (logs, watermarks) established
* [ ] Generic Bronze loader notebook built
* [ ] Silver transform + save notebooks implemented
* [ ] Gold publish notebooks implemented
* [ ] Data quality tests + contracts defined
* [ ] Log Analytics + Logic App alerts configured
* [ ] Monitoring + SLA dashboards live
* [ ] Key Vault + RBAC integration enabled
* [ ] Data lineage and governance policies applied

***

## Polyglot Data Support

> **Note:** Requires coordination with the Praval Team working with the DCIM team to finalize.

* Include handling for streaming data (Event Hub, Kafka, IoT sources) alongside batch.
* Support semi-structured/unstructured formats (JSON, Parquet, Avro, Images, PDFs) with schema evolution strategies.
