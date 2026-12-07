---
title: DLR Platform Data & AI Architecture Strategy
organization: Digital Realty (DLR)
document_type: Enterprise Analytics Architecture
architecture_pattern: >-
  Business source systems -> master/correct -> Bronze -> Silver -> Gold ->
  governed consumption
---

# DLR Platform Data & AI Architecture Strategy

## DLR Platform Data & AI Architecture Strategy

### 1. Purpose and Architecture Intent

DLR's Platform Data & AI Architecture defines how operational data is converted into **trusted, governed, reusable enterprise data** for analytics, applications, integrations, and AI.

The architecture follows one core principle:

> **Preserve first -> standardize second -> establish business truth third -> consume through governed interfaces.**

Operational systems remain authoritative for day-to-day transactions, while the data platform creates a controlled path from source data to enterprise business meaning.

The architecture is organized around **business responsibilities and data contracts**, not a specific implementation technology. Storage, compute, orchestration, or runtime technologies may change without changing the business architecture.

#### End-to-end flow

```
Business Source Systems
        |
        +--> Semarchy MDM
        |      - mastered Customer and Location identity
        |
        +--> DEA Adjustments
        |      - governed business corrections
        |
        +--> selected direct ingestion
        |
        v
Bronze
        - complete source data
        - raw / as received
        - replayable and traceable
        |
        v
Silver
        - standardized
        - combined
        - enriched
        - quality checked
        |
        v
Gold
        - trusted business data
        - reusable domain data products
        - enterprise single source of truth
        |
        +--> Power BI semantic models, reports, dashboards
        +--> API Data Services
        +--> Data Integration Services
        +--> DXM -> Tradewinds / customer-facing publishing
        +--> Natural Language Query / Fabric Copilot / AI agents
```

Each stage increases the level of trust and business meaning while preserving traceability to the original source.

***

### 2. Core Architecture Responsibilities

| Component                       | Business role                                                                       | Key rule                                                             |
| ------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Business Source Systems**     | Run operational processes and create source data                                    | Do not turn operational systems into enterprise analytics platforms  |
| **Semarchy MDM**                | Resolve Customer and Location into governed enterprise identities                   | Master-data resolution is an enterprise responsibility               |
| **DEA Adjustments**             | Capture approved business corrections and adjustments                               | Corrections must be visible, traceable, reviewable, and reproducible |
| **Bronze**                      | Preserve complete source data as received                                           | Raw, complete, traceable, replayable                                 |
| **Silver**                      | Standardize, combine, enrich, and validate data                                     | Establish consistent structure and quality before Gold               |
| **Gold**                        | Publish trusted business data and reusable domain products                          | Represent business meaning, not source-system structure              |
| **Power BI Semantic Models**    | Define governed measures, relationships, business language, and analytical security | Reuse certified semantics instead of recreating metrics              |
| **APIs / Integration Services** | Deliver governed data to applications and downstream platforms                      | Use stable contracts rather than direct source/database coupling     |
| **AI / Natural Language**       | Provide conversational access over governed data                                    | AI must not create a parallel enterprise truth                       |

#### Source landscape

The platform receives data from major DLR business capabilities including Customer and Sales, Quotes and Orders, Finance, Property and Leasing, People and Access, Space and Capacity, Power and Facilities, IT Service Management, Customer Feedback, and governed manual/file inputs.

Representative systems include Salesforce, Oracle CPQ, SAP, Yardi, Oracle HCM, AD User, Carma, FNT, iTRACS, Inventory Service, DCIM, Ignition, SNOW, Google Analytics, Qualtrics, DEA, and files.

***

### 3. Bronze, Silver, and Gold Data Contracts

#### Bronze - Preserve source truth

Bronze is the first governed landing layer for source data.

It should:

* capture source data with minimal transformation,
* preserve source-level fidelity and history,
* maintain ingestion metadata and lineage,
* support replay, reconciliation, troubleshooting, and audit.

Only technical changes needed to persist data belong here, such as ingestion timestamps, source identifiers, file metadata, partitioning, or technical parsing.

**Bronze must not contain final business KPIs, report-specific logic, hidden corrections, or consumer-specific transformations.**

#### Silver - Standardize and validate

Silver prepares data for reliable business processing.

It should:

* standardize schemas, keys, types, timestamps, and naming,
* normalize source-specific structures,
* combine related data across sources,
* apply reusable enrichment,
* perform data-quality validation,
* produce conformed datasets for Gold.

Typical controls include schema validation, required fields, referential integrity, duplicate detection, accepted values, freshness, date validation, and cross-source reconciliation.

**Silver creates consistency and quality; it is not the final business semantic layer.**

#### Gold - Publish trusted business truth

Gold represents the enterprise business view.

It should:

* apply agreed business definitions,
* centralize reusable cross-source business rules,
* publish subject-oriented data products,
* maintain conformed business entities and relationships,
* provide authoritative analytical facts and dimensions,
* support analytics, APIs, integrations, and AI from the same trusted foundation.

Key Gold domains shown in the architecture include:

**Customer, Property, Occupancy Analysis, Lease Activity, Inventory, Power Consumption, Financial, Job Costing, Opportunity, User, Product, and Accounts Receivable.**

Each critical Gold data product should have an accountable owner, documented business definitions, source lineage, measurable quality expectations, freshness expectations, known downstream consumers, and controlled change management.

***

### 4. Governed Consumption and AI Strategy

Gold is deliberately separated from individual consumption channels so that multiple consumers can reuse the same trusted definitions.

#### Power BI

Power BI semantic models sit above Gold and provide:

* reusable business entities and relationships,
* certified measures and KPIs,
* analytical security,
* consistent metric interpretation,
* a governed foundation for reports, dashboards, Q\&A, Copilot, and natural-language analytics.

Where a certified semantic measure exists, it should be preferred over recalculating the metric from raw data or recreating the formula inside a report or AI agent.

#### API Data Services

APIs provide secure machine-to-machine access to governed enterprise data.

They should expose stable schemas with controlled authorization, versioning, observability, and lifecycle management rather than requiring applications to connect directly to databases.

#### Data Integration Services

Shared integration services provide scheduled or change-driven outbound delivery to downstream systems such as EPM, FNT, MPP, Concur, and Digital University.

Delivery should use common standards for retries, monitoring, failure handling, lineage, schema contracts, and SLAs instead of unmanaged point-to-point pipelines.

#### Natural Language Query and AI

AI is a **consumption and reasoning layer over governed enterprise data**, not an alternative data architecture.

Preferred access order:

```
Certified Semantic Model
        >
Trusted Gold Data Product
        >
Governed API
        >
Silver only for explicitly governed engineering use
        >
Bronze only for audit, replay, investigation, or controlled engineering
```

A DLR AI assistant or agent should:

1. identify the relevant business domain,
2. select an approved semantic model, Gold data product, or API,
3. verify user authorization,
4. retrieve deterministic business data,
5. apply deterministic calculations where possible,
6. use the LLM for interpretation, planning, summarization, or explanation,
7. preserve provenance,
8. fail safely when the correct governed source cannot be identified.

AI should inherit existing business definitions for Customer, Property, Occupancy, Lease Activity, Financial measures, Accounts Receivable, Inventory, and other governed domains rather than inventing new definitions.

***

### 5. Governance and Architecture Invariants

Governance applies across ingestion, transformation, Gold data products, semantic models, APIs, integrations, and AI.

The platform should enforce:

* **Ownership:** every critical data product has an accountable owner.
* **Data quality:** invalid, incomplete, duplicated, stale, or inconsistent data is detected before trusted publication.
* **Lineage:** important metrics and records can be traced back through transformations to source.
* **Access control:** least-privilege access is preserved across all consumption channels.
* **Data contracts:** schema and semantic changes are managed intentionally.
* **Observability:** failures, freshness issues, quality degradation, and downstream impact can be detected and traced.
* **Auditability:** Semarchy mastering and DEA adjustments remain transparent and reviewable.

#### Stable architecture rules

**MUST**

* Bronze must preserve complete source-level data and lineage.
* Business corrections must use a governed and auditable path.
* Silver must standardize and validate data before trusted Gold publication.
* Gold must represent reusable business meaning.
* Power BI semantic models must derive trusted semantics from Gold.
* AI experiences must preserve enterprise authorization.
* AI must consume governed semantic models, Gold products, or APIs rather than independently integrating with operational systems by default.

**MUST NOT**

* Bronze must not become the final semantic layer.
* Reports must not independently redefine governed enterprise metrics.
* AI agents must not bypass established access controls.
* Manual corrections must not be hidden in spreadsheets or reports.
* Consumer applications should not directly depend on operational databases when a governed platform contract exists.

***

### 6. Platform Strategy in One Statement

DLR's Platform Data & AI strategy is a governed trust pipeline:

> **Operational systems remain authoritative for transactions; Semarchy and controlled adjustments improve enterprise consistency; Bronze preserves source truth; Silver standardizes and validates; Gold publishes reusable business truth; semantic models define governed analytical meaning; and analytics, APIs, integrations, copilots, and AI agents consume those governed outputs through controlled interfaces.**

The strategic outcome is a platform where **Gold data products and certified semantic models become the reusable enterprise foundation**, allowing analytics and AI to operate on the same trusted business definitions without creating duplicate logic or a parallel version of truth.
