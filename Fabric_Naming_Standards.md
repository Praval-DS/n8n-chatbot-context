# Microsoft Fabric Naming Standards

## Table of Contents <a href="#table-of-contents" id="table-of-contents"></a>

1. [Introduction](#introduction)
   - [Quick Answers](#quick-answers)
2. [General Naming Guidelines](#general-naming-guidelines)
3. [Asset Type Abbreviations](#asset-type-abbreviations)
4. [Workspace Naming](#workspace-naming)
   - [Naming Rules](#naming-rules)
   - [Examples of Correct Workspace Names](#examples-of-correct-workspace-names)
5. [Lakehouse Naming](#lakehouse-naming)
6. [Lakehouse Objects (Tables, Columns, Files, Folders)](#lakehouse-objects)
   - [6.1 Bronze Schema (Raw Standardized Delta)](#bronze-schema)
   - [6.2 Silver Schema (Cleansed and Conformed Delta)](#silver-schema)
   - [6.3 Gold Schema (Curated Business Layer)](#gold-schema)
   - [6.4 Audit Schema (Governance and Quality Logs)](#audit-schema)
   - [6.5 Archive Schema (Historical / Retention Layer)](#archive-schema)
   - [6.6 Landing (Files Section - Native Format)](#landing)
   - [6.7 Shortcuts](#shortcuts)
   - [6.8 Full Layer Purpose Summary](#full-layer-purpose-summary)
7. [Pipelines](#pipelines)
8. [Notebooks](#notebooks)
9. [Semantic Models](#semantic-models)
10. [Mirrored Databases](#mirrored-databases)
11. [Agents (Semantic Kernel / Copilot)](#agents)
12. [Fabric Naming Standards - Quick Reference](#quick-reference)
13. [Additional Guidelines](#additional-guidelines)

## 1. Introduction <a href="#introduction" id="introduction"></a>

This document defines the revised naming standards and best practices for assets created in Microsoft Fabric. Consistent naming improves clarity, discoverability, and governance across workspaces, lakehouses, pipelines, notebooks, dataflows, mirrored databases, semantic models, agents, and Lakehouse objects.

## Quick Answers <a href="#quick-answers" id="quick-answers"></a>

- Use environment identifiers in workspace names only, unless a cross-environment export requires an exception.
- Use `LH_{DOMAIN}` or `LH_{DOMAIN}_{DATA_PRODUCT_OR_PURPOSE}` for Lakehouse names.
- Use `WH_{DOMAIN}` or `WH_{DOMAIN}_{DATA_PRODUCT_OR_PURPOSE}` for Warehouse names.
- Use `{source}_{table}` for Bronze tables, for example `sfdc_accounts` or `sap_order_header`.
- Use `snake_case` for Lakehouse tables, columns, files, and folders.

## 2. General Naming Guidelines <a href="#general-naming-guidelines" id="general-naming-guidelines"></a>

- Use the prescribed naming convention for each asset type.
- Choose names that clearly describe purpose, domain, or function.
- Use only letters, numbers, underscores, and hyphens. Do not use spaces, dots, or other special characters.
- Use underscores (`_`) as separators.
- Include environment identifiers only in workspace names unless a cross-environment export requires otherwise.
- Include asset type abbreviations where the standard requires them.

## 3. Asset Type Abbreviations <a href="#asset-type-abbreviations" id="asset-type-abbreviations"></a>

| Abbreviation | Asset Type |
| --- | --- |
| `LH` | Lakehouse |
| `NB` | Notebook |
| `PL` | Pipeline |
| `DF` | Dataflow |
| `SM` | Semantic Model |
| `MDB` | Database (Mirrored DB) |
| `AG` | Agent (Semantic Kernel / Copilot agent) |

## 4. Workspace Naming <a href="#workspace-naming" id="workspace-naming"></a>

### Naming Rules <a href="#naming-rules" id="naming-rules"></a>

- **Workspace base name:** Use the workspace base name consistently across all environments. Format the full workspace name in camelCase across word boundaries by lowercasing the initial token and capitalizing subsequent tokens. Preserve intentional internal capitalization and approved acronyms in approved tokens.
- **Development:** Append `Dev` to the workspace base name with no spaces.
- **UAT:** Append `UAT` to the workspace base name with no spaces.
- **Production:** Use only the workspace base name. Do not append `Prod` or `Production`.
- **Naming consistency:** Preserve approved capitalization and acronyms while applying camelCase to workspace-name word boundaries; preserve documented suffix casing.
- **Individual developer workspaces:** Use the pattern `ind{FirstInitial}{LastName}Dev` with no spaces. The prefix `ind` must be lowercase to match the workspace camelCase rule. Capitalize the developer's first initial and the first letter of the last name, then append `Dev`.

### Examples of Correct Workspace Names <a href="#examples-of-correct-workspace-names" id="examples-of-correct-workspace-names"></a>

| Environment | Workspace Base Name | Correct Workspace Name |
|---|---|---|
| Dev | GTM | `gtmDev` |
| UAT | GTM | `gtmUAT` |
| Prod | GTM | `gtm` |
| Dev | DQ | `dqDev` |
| UAT | DQ | `dqUAT` |
| Prod | DQ | `dq` |
| Dev | Source Data | `sourceDataDev` |
| UAT | Source Data | `sourceDataUAT` |
| Prod | Source Data | `sourceData` |
| Dev | DC Ops CH | `dcOpsCHDev` |
| UAT | DC Ops CH | `dcOpsCHUAT` |
| Prod | DC Ops CH | `dcOpsCH` |
| Dev | Ind JBenton | `indJBentonDev` |
| Dev | Ind KClarke | `indKClarkeDev` |
| Dev | Ind LMurphy | `indLMurphyDev` |

**Important:** Environment suffixes are required only for Dev and UAT workspaces. Production workspaces must use the base name without an environment suffix.

**Note:** Individual developer workspaces are development-only and therefore always end in `Dev`.

## 5. Lakehouse Naming <a href="#lakehouse-naming" id="lakehouse-naming"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `LH_{DOMAIN}` or `LH_{DOMAIN}_{DATA_PRODUCT_OR_PURPOSE}`
- Examples: `LH_CDO`, `LH_FINANCE_AP`, `LH_LEASEACTIVITY`

## 5.1 Warehouse Naming <a href="#warehouse-naming" id="warehouse-naming"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `WH_{DOMAIN}` or `WH_{DOMAIN}_{DATA_PRODUCT_OR_PURPOSE}`
- Examples: `WH_CDO`, `WH_FINANCE_AP`, `WH_LEASEACTIVITY`

## 6. Lakehouse Objects (Tables, Columns, Files, Folders) <a href="#lakehouse-objects" id="lakehouse-objects"></a>

The Lakehouse should use five schemas in the `Tables` area - Bronze, Silver, Gold, Audit, and Archive - while following `snake_case` and medallion architecture best practices.

### 6.1 Bronze Schema (Raw Standardized Delta) <a href="#bronze-schema" id="bronze-schema"></a>

Purpose: source-aligned Delta tables with minimal transformation and consistent structure.

- Stores every source row, including historical and incremental data.
- Applies no business rules beyond lightweight standardization.
- Preserves traceability back to source systems.
- Supports reprocessing if business logic changes.
- Acts as the source-aligned truth for downstream analytics.

#### Allowed transformations

- Convert column names to `snake_case`.
- Normalize data types.
- Flatten semi-structured data such as JSON.
- Add ingestion metadata such as `ingestion_dt` and `source_filename`.

#### Naming standards

- Tables: `{source}_{table}`
  - Examples: `sfdc_accounts`, `sap_order_header`
- Columns: `snake_case`, including inherited source keys.

### 6.2 Silver Schema (Cleansed and Conformed Delta) <a href="#silver-schema" id="silver-schema"></a>

Purpose: turn raw data into trusted and standardized entities that multiple systems can use consistently.

- Removes duplicates.
- Applies type conversions and formatting standards.
- Conforms data such as dates, product codes, and currencies.
- Captures current and historical states where required.
- Prepares clean entities for Gold facts and dimensions.

#### When to create TFM tables

- Always create them when transformations are required before Gold.
- Skip them only when the path from Bronze to Gold is trivial, such as `dim_calendar`.

#### Naming standards

- Tables: `{table}`
  - Examples: `customer`, `order_header`
- Columns: `snake_case`; must include `etl_created_dt` and `etl_updated_dt`.
- Natural keys: `{entity}_nk`
  - Examples: `customer_nk`, `order_nk`

### 6.3 Gold Schema (Curated Business Layer) <a href="#gold-schema" id="gold-schema"></a>

Purpose: provide business-ready tables for analytics, BI, and reporting.

- Uses star-schema-style facts and dimensions.
- Applies business logic and KPI definitions.
- Supports flattened tables with the `flat_` prefix for direct reporting.
- Optimizes for usability and performance in Power BI, Excel, and AI use cases.

#### Naming standards

- Dimensions: `dim_{entity}`
  - Example: `dim_customer`
- Facts: `fact_{entity}`
  - Example: `fact_sales_order`
- Flattened tables: `flat_{entity}`
  - Example: `flat_oa_reported`
- Columns: `snake_case`; must include `etl_created_dt` and `etl_updated_dt`.
- Natural keys: `{entity}_nk`
- Surrogate keys: `{entity}_sk`
- Foreign keys: `{referenced_entity}_sk`

### 6.4 Audit Schema (Governance and Quality Logs) <a href="#audit-schema" id="audit-schema"></a>

Purpose: capture process, operational, and data quality metadata for governance and observability.

- Stores pipeline run logs, job status, errors, and row-level checks.
- Can also store watermark tables.
- Explains why a load failed, how long it ran, and which rows were rejected.
- Supports compliance, lineage, and SLA monitoring.

#### Naming standards

- Tables: `{subject}_{entity}`
  - Examples: `pipeline_customer_load`, `data_quality_order_header`
- Required columns:
  - `audit_id`
  - `entity_name`
  - `process_name`
  - `run_id`
  - `status`
  - `error_message` (nullable)
  - `created_dt`
  - `updated_dt`
- Keys:
  - `audit_id` as the surrogate primary key
  - `run_id` for ETL linkage

### 6.5 Archive Schema (Historical / Retention Layer) <a href="#archive-schema" id="archive-schema"></a>

Purpose: retain inactive or purged data for compliance, history, and cost optimization.

- Stores historical data after it leaves active Silver or Gold.
- Supports regulatory and long-term trend use cases.
- Includes archive tables that mirror Silver and Gold structures.
- Adds `archived_dt` for partitioning and retention tracking.

#### Naming standards

- Tables: `{table}`
  - Examples: `customer`, `sales_order`
- Columns: `snake_case` with the same structure as the active Silver or Gold table plus `archived_dt`.
- Keys: preserve source natural and surrogate keys and add `archived_dt`.

### 6.6 Landing (Files Section - Native Format) <a href="#landing" id="landing"></a>

Purpose: store raw source files exactly as received in their original format.

- Stores files such as CSV, JSON, Parquet, Avro, and XML.
- Does not rename or transform the source payload.
- Acts as a replay buffer if pipelines need to be rerun.
- Preserves compliance and auditability through the original snapshot.

#### Naming standards

- Path: `/Files/landing/{source}/{object}/{date}/`
- File naming: `{source}_{object}.{ext}` or `{source}_{object}_{yyyyMMddHHmmss}.{ext}`

### 6.7 Shortcuts <a href="#shortcuts" id="shortcuts"></a>

Shortcut names should follow one of these patterns:

- `sc_<src>_<entity>`
- `sc_<entity>`

### 6.8 Full Layer Purpose Summary <a href="#full-layer-purpose-summary" id="full-layer-purpose-summary"></a>

| Layer | Purpose | Contents | Usage |
| --- | --- | --- | --- |
| Landing (Files) | Raw native data, untouched | CSV, JSON, Parquet, Avro, XML | Traceability, replay, compliance |
| Bronze | Standardized raw data in Delta | All historical and incremental source data | Staging for downstream processing |
| Silver | Transformed and conformed data | Cleaned and unified entities | Enterprise semantic consistency |
| Gold | Business consumption layer | Fact and dimension models | BI, AI/ML, reporting |
| Audit | Operational and data quality logs | Run logs, row counts, errors | Monitoring, lineage, compliance |
| Archive | Historical and inactive data | Old copies with `archived_dt` | Retention, cost optimization, compliance |

## 7. Pipelines <a href="#pipelines" id="pipelines"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `PL_{DOMAIN}_{SCOPE}_{ACTION}_{FREQ(optional)}`
- Examples:
  - `PL_SALES_ERP_INGEST_DAILY`
  - `PL_FINANCE_GL_TRANSFORM_MONTHLY`
  - `PL_CDO_FLOW_ORCH`

Common pipeline types:

- Ingestion: `PL_{DOMAIN}_{SOURCE}_INGEST`
- Transformation: `PL_{DOMAIN}_{SCOPE}_TRANSFORM`
- Orchestration: `PL_{DOMAIN}_{FLOW}_ORCH`

## 8. Notebooks <a href="#notebooks" id="notebooks"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `NB_{LAYER}_{DOMAIN/TABLE}_{ACTION/PURPOSE}`
- Examples:
  - `NB_BRONZE_HR_WORKER_INGEST`
  - `NB_SILVER_FINANCE_TRANSFORM`
  - `NB_ANALYTICS_EDA`

## 9. Semantic Models <a href="#semantic-models" id="semantic-models"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `SM_{DOMAIN}_{PURPOSE}`
- Examples:
  - `SM_SALES_ANALYTICS`
  - `SM_SALES_FORECASTING`
  - `SM_SALES_KPIREPORTING`

## 10. Mirrored Databases <a href="#mirrored-databases" id="mirrored-databases"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `MDB_{SOURCE}_{PURPOSE}`
- Example: `MDB_NEXUS_USER_FEEDBACK_HISTORY`

## 11. Agents (Semantic Kernel / Copilot) <a href="#agents" id="agents"></a>

- Style: `SCREAMING_SNAKE_CASE`
- Pattern: `AG_{DOMAIN}_{FUNCTION}_{PURPOSE}`
- Examples:
  - `AG_SALES_NEXTBESTACTION`
  - `AG_GOVERNANCE_DATAQUALITY`
  - `AG_SUPPORT_FAQBOT`

## 12. Fabric Naming Standards - Quick Reference <a href="#quick-reference" id="quick-reference"></a>

A condensed reference sheet for common Fabric asset naming patterns.

| Asset Type | Pattern / Style | Example |
| --- | --- | --- |
| Workspace | Standard: `workspaceBaseName` + `Dev`/`UAT` or base name only for Prod; Individual developer: `ind{FirstInitial}{LastName}Dev` | `sourceDataDev`, `indJBentonDev` |
| Lakehouse | `LH_{DOMAIN}` (`SCREAMING_SNAKE_CASE`) | `LH_FINANCE` |
| Warehouse | `WH_{DOMAIN}` (`SCREAMING_SNAKE_CASE`) | `WH_FINANCE` |
| Lakehouse Tables | `raw_` / `tfm_` / `dim_` / `fact_` + `snake_case` | `fact_sales_orders` |
| Lakehouse Columns | `snake_case` | `customer_sk`, `order_nk` |
| Lakehouse Files/Folders | `snake_case` | `raw_sales_orders/`, `customer_dim_20240801.parquet` |
| Pipeline | `PL_{DOMAIN}_{SCOPE}_{ACTION}_{FREQ(optional)}` (`SCREAMING_SNAKE_CASE`) | `PL_SALES_ERP_INGEST_DAILY` |
| Notebook | `NB_{LAYER}_{DOMAIN/TABLE}_{ACTION/PURPOSE}` (`SCREAMING_SNAKE_CASE`) | `NB_BRONZE_HR_WORKER_INGEST` |
| Semantic Model | `SM_{DOMAIN}_{PURPOSE}` (`SCREAMING_SNAKE_CASE`) | `SM_SALES_FORECASTING` |
| Mirrored Database | `MDB_{SOURCE}_{PURPOSE}` (`SCREAMING_SNAKE_CASE`) | `MDB_NEXUS_USER_FEEDBACK_HISTORY` |
| Agent | `AG_{DOMAIN}_{FUNCTION}_{PURPOSE}` (`SCREAMING_SNAKE_CASE`) | `AG_GOVERNANCE_DATAQUALITY` |

Additional reminders from the quick reference:

- Use `SCREAMING_SNAKE_CASE` for top-level assets such as workspaces, lakehouses, pipelines, notebooks, and agents.
- Use `snake_case` for Lakehouse tables, columns, files, and folders.
- Use environment suffixes only where explicitly required.
- Pipelines may optionally include frequency markers such as `DAILY` or `MONTHLY`.

## 13. Additional Guidelines <a href="#additional-guidelines" id="additional-guidelines"></a>

- Versioning: use Git integration instead of adding suffixes such as `_v1` for iterative development.
- Length limits: keep names under 200 characters.
- Reserved words: avoid vague names such as `test`, `final`, or `new`.
