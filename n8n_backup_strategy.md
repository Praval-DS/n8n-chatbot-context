# n8n\_backup\_strategy

## Backup & Recovery Strategy for n8n Development & Production

## 1. Purpose

The purpose of this document is to outline the backup and recovery strategy for n8n, ensuring that critical workflows, configurations, and credentials are protected against failures, human errors, or security incidents.

This document ensures:

* **Business users** understand why backups are critical.
* **Admins** know how to perform and verify backups.
* **Developers** know how workflows/configs are preserved.
* **Support teams** have a clear recovery plan.

## 2. Scope

**In Scope:** Backup and recovery of databases, encryption keys, workflow configurations, custom code, and infrastructure components for both development and production n8n environments.

**Out of Scope:** External system backups (e.g., third-party APIs, external data stores not managed by n8n).

## 3. Audience

* **Executives / High-level Users:** Understand risks, SLAs, and business impact.
* **Admins:** Implement and monitor backup jobs, restore on failure.
* **Developers:** Track workflow versioning and custom node preservation.
* **Citizen Users:** Be aware that their workflows are protected and recoverable.

## 4. Summary

n8n is a workflow automation platform that powers integrations across systems. It stores workflows, credentials, users, logs, and configurations in PostgreSQL and Kubernetes volumes.

Without proper backups:

* Workflows could be lost.
* Credentials would be unrecoverable without the encryption key.
* Business automation could stop, leading to downtime and data loss.

This strategy ensures that we can recover quickly from failures, with defined RPO (data loss tolerance) and RTO (downtime tolerance) for both dev and production environments.

## 5. Backup Strategy Overview

### Workflow Backups & Recovery

While we maintain daily backups of the Postgres database and version control system for disaster recovery, users are strongly recommended to create personal backups of their workflows for additional security and portability.

#### Why Backup Your Workflows?

1. Protection against accidental deletion or modification
2. Easy migration between n8n instances
3. Version control for your own workflow iterations
4. Quick recovery from workflow corruption
5. Ability to share workflows with team members

#### Backup & Restore Workflows

**Export Single Workflow (JSON)**

1. Open your workflow in the n8n editor
2. Click the workflow menu (three dots in the top-right corner)
3. Select "Download" from the dropdown menu
4. Choose your export format:
   * **JSON** (recommended) - Contains complete workflow structure
5. Save the file to your local computer with version numbers or dates for better organization.

**Restoring a Single Workflow**

1. Go to Workflows page in n8n
2. Click "Import from File" or "+" to create new workflow
3. Select "Import from File" option
4. Browse and select your saved JSON file
5. Click "Import"
6. Review imported workflow and test functionality
7. Save the workflow once confirmed working

See “n8n backup strategy.docx” for n8n Enterprise backup and disaster recovery strategy.

### Postgres Database Backup & Recovery

Key Components to Protect: _**(admin will take care of this)**_

* **Database (PostgreSQL):** Workflows, credentials, logs, users.
* **Encryption Key (N8N\_ENCRYPTION\_KEY):** Required to decrypt credentials.
* **Code & Config:** Helm charts, manifests, custom nodes.
* **Persistent Volume Claims (PVCs):** Local cache, binary data files.

High-Level Backup Approach:

**Dev:** pg\_dump + Blob storage backups, PVC snapshots, GitOps versioning.\
**Prod:** Azure-managed backups (daily + WAL for PITR), plus logical dumps for portability, PVC snapshots, GitOps versioning

## 6. Roles & Responsibilities

| Component                               | What It Stores                                                                               | Who Owns Backup                         | How It’s Protected                                                                         | Notes                                                                                        |
| --------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| **Azure PostgreSQL (PaaS)**             | Workflows, execution logs, user accounts, credential metadata (encrypted)                    | <p>Prod: Azure<br>Dev: Support Team</p> | Automated daily full backups, WAL for PITR (up to 35 days), optional geo-redundant backups | No custom backup jobs needed unless you want logical dumps (`pg_dump`) for archiving/audit   |
| **AKS PVC (/home/node/.n8n)**           | Local workflow data, cached credentials, binary file storage (if not using external Blob/S3) | Support team                            | AKS Persistent Volume Snapshots, or Velero backups to Blob                                 | Back up at least daily if you store binary data in n8n                                       |
| **N8N\_ENCRYPTION\_KEY (and API keys)** | Encryption key for secrets, external system credentials                                      | Support team                            | Store in Azure Key Vault with soft-delete + purge protection; back up vault to storage     | **Critical** — without this, DB secrets can’t be decrypted                                   |
| **Kubernetes Manifests / Helm values**  | Deployment config (services, ingress, scaling policies, env vars)                            | Support team                            | Git repo (GitOps / Terraform / Bicep), versioned & backed up                               | This is your "blueprint" for rebuilding the cluster                                          |
| **App Gateway & Networking Config**     | WAF rules, TLS bindings, routing                                                             | Azure + Support team                    | Infra as Code (Bicep/Terraform) + Azure Policy backups                                     | Keep definitions in Git to quickly recreate infra                                            |
| **Monitoring / Logs**                   | Audit logs, execution logs, metrics                                                          | Azure                                   | Azure Monitor / Log Analytics with retention policies                                      | Export critical logs to storage account for long-term compliance, alerts for backup failures |
| **Code Version Control**                | Workflows, credential JSON                                                                   | Support team                            | Git repo                                                                                   | Version controlling, ability to rollback to any version                                      |

## 7. Backup Strategy Detail (notes for Admin and Support Team)

### Dev Environment (AKS-hosted PostgreSQL + n8n)&#x20;

1. **Database Backup**&#x20;

* Use pg\_dump or pgBackRest for logical backups (data and metadata)&#x20;
* Store backups in Azure Blob Storage/VM (via azcopy or rclone)&#x20;
* Automate with Kubernetes CronJob/Windows task scheduler&#x20;

2. **Database Restore**&#x20;

* Use pg\_restore with dump files&#x20;

3. **Encryption Key Backup**&#x20;

* Store N8N\_ENCRYPTION\_KEY in Azure Key Vault&#x20;
* Keep a secure copy (need to think on where to store other than Azure Key Vault)&#x20;

4. **Code & Config Backup**&#x20;

* GitOps: workflows JSON exports, Helm charts, YAML manifests&#x20;
* Backup custom nodes/config from AKS volumes&#x20;

5. **Persistent Volume Claim Backup (stores user cache and data files that are used in workflows)–** This needs to be daily backup to a storage account&#x20;

**Recovery Goal:** Redeploy n8n, restore DB, set N8N\_ENCRYPTION\_KEY. _**Admin to test this entire setup and make sure this approach works**_ \
&#x20;

### Production Environment (Standalone PostgreSQL + n8n)&#x20;

1.  **Database Backup** - As we use Azure SQL database for Postgresql, Azure already provides:&#x20;

    **Automatic backups**&#x20;

    Full daily backups, **Retention**: Configurable (7–35 days). **–&#x20;**_**Admin Team will check this**_

    Add **daily/weekly pg\_dump exports to Blob Storage** for portability (e.g., restore just one DB/table, or keep longer retention). \
    &#x20;
2. **Encryption Key**&#x20;

* Store in Azure Key Vault with rotation policy&#x20;
* Keep offline secure copy&#x20;

3. **Code & Config Backup**&#x20;

* Git-based workflow export and version control&#x20;
* Backup n8n config + custom nodes&#x20;

Rest all backups are same as dev backup strategy.&#x20;

**Recovery Goal:** Restore from PITR or dumps, redeploy manifests, reapply encryption key. _**Admin to test this entire setup and make sure this approach works**_&#x20;

## 8. Governance & Compliance

* **Data Security:** All sensitive keys stored in Key Vault with purge protection.
* **Auditability:** Backups logged in monitoring systems.
* **Retention Policies:** Dev = daily backups, Prod = 7–35 days + optional long-term.
* **Compliance:** Aligns with org security and Azure SLAs.

## 9. Service SLAs – Uptime, Backup, and Recovery Expectations

### Development Environment (AKS-hosted PostgreSQL + n8n)

* **Uptime:** Best effort, no formal uptime guarantee. Expected to tolerate occasional outages for testing and upgrades.
* **Backups:** Covered in the section\_\_ “\_\_Backup Strategy Detail”
* **Recovery Objectives:**
  * **RPO (Recovery Point Objective):** ≤ 24 hours (based on daily backup cadence).
  * **RTO (Recovery Time Objective):** ≤ 4–8 hours (redeploy AKS workloads, restore DB, reapply manifests).

### Production Environment (Azure PostgreSQL + n8n)

* **Uptime:** Target availability aligned with Azure PostgreSQL SLA (≥ 99.99%). n8n application uptime targeted at ≥ 99.5% with Kubernetes HA deployment.
* **Backups:** Covered in the section\_\_ “\_\_Backup Strategy Detail”
* **Recovery Objectives:**
  * **RPO:** ≤ 24 hours (based on Azure Managed Daily backup).
  * **RTO:** ≤ 4–8 hours (restore DB, redeploy n8n, reapply manifests/configs).

### Response Timelines for Issues in Production

* **Critical Severity (Prod Down / Major Data Loss):** Response within **30 minutes**; mitigation or failover initiated immediately.
* **High Severity (Degraded Service, Backups Failing):** Response within **2 hours**, resolution or workaround within 24 hours.
* **Medium Severity (Minor Issues, Non-critical Data Loss in Dev/Non-Prod):** Response within **2 business days.**
* **Low Severity (Cosmetic/Feature Gaps):** Response within **2–3 business days**.

## 10. Glossary

* **RPO (Recovery Point Objective):** Max acceptable data loss.
* **RTO (Recovery Time Objective):** Max acceptable downtime.
* **PVC (Persistent Volume Claim):** Kubernetes storage for n8n data.
