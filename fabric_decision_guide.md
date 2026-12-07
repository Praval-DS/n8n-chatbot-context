# When to Use What in Microsoft Fabric

This guide helps you pick the right Fabric component for the job. Each section has a quick definition, when to use it, and when NOT to use it.

## Single Lookup Table

| Need / Situation | Recommended | Avoid | Critical caveat |
|---|---|---|---|
| Orchestrate multi-step workflow | Pipeline | Notebook/Dataflow for orchestration | Pipeline coordinates steps; do not use it for heavy transformations |
| Custom or complex transformation | Notebook | Pipeline/Dataflow for complex logic | Best for joins, nested JSON, ML, and large-scale processing |
| Simple low-code prep for semantic model | Dataflow Gen2 | Notebook for trivial changes | Use only for semantic model/reporting prep, NOT for general ingestion |
| Store raw, semi-structured, or large-volume data | Lakehouse | Warehouse for raw data | Better for cheap scalable storage and engineering workloads |
| Business reporting and high-performance SQL | Warehouse | Lakehouse for enterprise BI serving | Prefer Warehouse for clean structured reporting data |
| Share data without duplication | Shortcut | Copy when duplication is unnecessary | Good when teams need the same source data in near real time |
| Isolated copy for control or performance | Copy | Shortcut when source is slow/unreliable | Use when you need independence from source behavior |
| Simple querying and reporting with SQL | SQL Endpoint | Spark for basic reads | Best for SELECT-style analytics and dashboard use |
| ETL, large processing, advanced engineering logic | Spark | SQL Endpoint for heavy transforms | Use for scale, advanced logic, streaming, and engineering workloads |
| Near real-time replication from supported source | Mirroring | Ingestion when near real time is required | Avoid if major transformations are needed during load |
| Batch or scheduled load with transformation | Ingestion | Mirroring for batch-oriented needs | Better when latency is acceptable and transform logic is required |

## Fast Mapping

| Intent | Choice |
|---|---|
| Orchestrate workflow | Pipeline |
| Write custom transform logic | Notebook |
| Low-code semantic-model prep | Dataflow Gen2 |
| Store raw data | Lakehouse |
| BI reporting | Warehouse |
| Avoid duplication | Shortcut |
| Improve control/performance | Copy |
| Query data | SQL Endpoint |
| Process large data | Spark |
| Real-time sync | Mirroring |
| Batch load | Ingestion |

---

## Component Details

### 1. Pipeline vs Notebook vs Dataflow Gen2

**Pipeline** — A workflow orchestration tool that coordinates data movement and execution of tasks (e.g., copy data, run notebook, trigger alerts) in a defined sequence.

**Notebook** — An interactive PySpark coding environment for data processing, transformation, and analytics logic.

**Dataflow Gen2** — A low-code data transformation tool based on Power Query. Use it strictly for semantic model preparation, not for general ingestion.

**When NOT to use:**
- Do not use Pipeline for data transformations — it orchestrates steps, it does not process data.
- Do not use Notebook for trivial tasks like renaming columns — unnecessary complexity.
- Do not use Dataflow Gen2 to ingest data from source systems — it is not designed for large-scale ingestion.
- Do not use Dataflow Gen2 for general transformations — only for semantic model prep.
- For complex joins or large data, always prefer Notebook over Dataflow Gen2.

### 2. Lakehouse vs Warehouse

**Lakehouse** — Data architecture combining data lake and warehouse, storing data in open formats (Delta) while supporting analytics and big data processing.

**Warehouse** — A structured, optimized database designed for fast SQL queries, reporting, and BI.

**When NOT to use:**
- Do not use Warehouse for raw data — it costs more and is less flexible.
- Do not use Lakehouse directly for enterprise dashboards — slower report performance.
- For enterprise reporting, prefer Warehouse for better performance and reliability.

### 3. Shortcut vs Copy

**Shortcut** — A virtual reference to data stored elsewhere; no physical duplication.

**Copy** — A physical duplication of data into another storage location.

**When NOT to use:**
- Do not use Shortcut if source latency is high or source system is unreliable.
- Do not copy data unnecessarily — increases cost and maintenance burden.

### 4. SQL Endpoint vs Spark

**SQL Endpoint** — A SQL-based query interface for running T-SQL queries on Lakehouse data.

**Spark** — A distributed processing engine for large-scale transformations, analytics, and ML.

**When NOT to use:**
- Do not use SQL Endpoint for heavy transformations — it is for querying, not processing.
- Do not use Spark for simple SELECT queries — overkill and slower to start.

### 5. Mirroring vs Ingestion

**Mirroring** — Near real-time replication where data from a source system is continuously synced.

**Ingestion** — Importing data in batches or on a schedule, with optional transformations during load.

**When NOT to use:**
- Do not use Mirroring if heavy transformations are needed during load.
- Do not use batch Ingestion for real-time dashboards that need up-to-the-minute data.
