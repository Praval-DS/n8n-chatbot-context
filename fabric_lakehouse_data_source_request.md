# Fabric Lakehouse -- New Data Source Request Form

## Overview

This form is used to request the onboarding of a new data source (table) into the Fabric Lakehouse. It provides the CDO Platform team with the information they need to evaluate, prioritize, and implement data ingestion from a new source system.

### When to Use This Form

Submit this form when:

- You need a new table from an existing or new source system ingested into the Lakehouse.
- Your team requires data that is not currently available in LH_SOURCE_DATA.
- You are onboarding a new project or workstream that depends on data not yet in the platform.
- You need to change the refresh frequency or scope of an existing ingestion.

### Who Reviews This Form

Completed forms are submitted to the **CDO Platform Support** team (CdoPlatformSupport@digitalrealty.com) and the **IT-TEAM-DBA** group. The review process includes:

1. **CDO Data Engineering** evaluates technical feasibility, source system connectivity, and pipeline effort.
2. **Data Governance** reviews data sensitivity classifications (PII, PCI, PHI) and access requirements.
3. **DBA Team** provisions any required connections, credentials, or service accounts.

### What Happens After Submission

1. The request is logged and triaged (typically within 2 business days).
2. The CDO team may schedule a follow-up meeting to clarify schema details, join relationships, or access patterns.
3. Once approved, the data engineering team builds the ingestion pipeline following the Medallion architecture (Landing -> Bronze -> Silver).
4. The requester is notified when the table is available in LH_SOURCE_DATA and can be accessed via shortcuts from satellite workspaces.
5. For tables containing sensitive data, additional security group provisioning and RLS configuration may be required before access is granted.

---

## Request Form

### Requester Information

| Question | Answer |
|----------|--------|
| Your Name | |
| Requestor Name (if different from above) | |

### Business Context

| Question | Answer |
|----------|--------|
| Business purpose for requesting this table (why is it needed?) | |
| Expected use cases (Power BI Dashboard, ML models, integrations, etc.) | |
| Expected audience (team, cross-org, execs, etc.) | |
| Urgency / timeline (How quickly do you need to see this table in Fabric?) | |

### Table Details

| Question | Answer |
|----------|--------|
| Refresh frequency (one-time, daily, hourly, streaming) | |
| Expected retention (e.g., 3 months, 1 year, indefinite) | |
| Source system(s) (app, database, API, Excel, etc.) | |

### Schema & Metadata

| Question | Answer |
|----------|--------|
| List of required column names | |
| Primary keys / unique identifiers | |
| Relationships to existing tables (what tables does it have a relationship with, and what field(s) does it join on) | |

### Data Sensitivity & Access

| Question | Answer |
|----------|--------|
| Sensitive data (PII, PCI, PHI, etc.) -- yes/no | |
| Who should have access (users / groups) | |

---

## Tips for a Smooth Request

- **Be specific about columns**: listing the exact columns you need (rather than "all columns") helps the team scope the work and avoid ingesting unnecessary sensitive data.
- **Identify join keys early**: if you know this table will join with existing Lakehouse tables, provide the join fields so the team can validate referential integrity during ingestion.
- **Flag urgency clearly**: requests with a stated deadline are prioritized accordingly. Standard requests are typically delivered within 1-2 sprint cycles.
- **Contact**: For questions about this form or the request process, email CdoPlatformSupport@digitalrealty.com.
