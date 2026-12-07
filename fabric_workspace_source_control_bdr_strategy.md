# Microsoft Fabric Workspace Backup and Disaster Recovery (BDR) Implementation Guide

## Document Purpose

This document defines the Backup, Disaster Recovery (BDR) strategy and Source Control for the Microsoft Fabric workspace.

It provides guidance on:

1. Managing and version controlling workspace artifacts such as notebooks, pipelines, reports, and semantic models using Azure DevOps Git integration.
2. Protecting and recovering Lakehouse data using mechanisms such as soft delete, Delta time travel, and table snapshots.
3. Restoring workspace artifacts and data in case of accidental deletion, corruption, or system failures.
4. Supporting CI/CD processes and controlled promotion of changes across development, UAT, and production environments.

This document serves as a reference for implementing and maintaining consistent source control, data protection, and recovery procedures for the Microsoft Fabric environment.

***

## 1. Code & Metadata Layer (Reports, Notebooks, Pipelines, Models)

Microsoft Fabric artifacts such as notebooks, pipelines, reports, and semantic models represent **code and configuration**, not runtime data. These artifacts must be version-controlled to ensure recoverability.

The recommended method for backing up these artifacts is **Git Integration with Azure DevOps**.

Git integration provides:

* Version history
* Rollback capability
* Change tracking
* Collaboration workflows
* CI/CD deployment automation

Git acts as the **primary backup location for workspace artifacts**.

### Step 1.1: Enable Git Integration

**Objective:** Connect the Fabric workspace to an Azure DevOps repository so that all artifacts are automatically versioned.

**Azure DevOps Link:** [https://dev.azure.com/CorporateDataOffice/](https://dev.azure.com/CorporateDataOffice/)

**Steps:**

1. Navigate to the Microsoft Fabric Workspace.
2. Open **Workspace Settings**.
3. Select **Git Integration**.

![Workspace settings showing Git integration panel](.gitbook/assets/workspace_source_control_bdr_p2_img1.jpeg)

#### Repository Configuration

| Parameter    | Description                                                        |
| ------------ | ------------------------------------------------------------------ |
| Organization | Azure DevOps organization name -- CorporateDataOffice              |
| Project      | Azure DevOps project containing the repository -- fabric-satellite |
| Repository   | Git repository used for Fabric source control -- fabric-satellite  |
| Folder       | Root folder in the repository where artifacts will be stored       |
| Branch       | Branch to sync with (usually **dev**)                              |

![Git integration configuration screen](.gitbook/assets/workspace_source_control_bdr_p3_img2.jpeg)

* If the folder does not exist, Fabric will **automatically create it**.
* Ensure that both the project name and the repository name is **fabric-satellite**.

#### Artifact Folder Mapping

You must define folder mappings for Fabric artifact types. These mappings determine how artifacts are organized inside the Git repository.

Example structure:

```
fabric-repo
|
├── Folder (e.g., DQ)
    ├── notebooks
    ├── pipelines
    ├── lakehouses
    ├── semantic-models
    ├── reports
    ├── dataflows
    └── environment
```

* This structure enables **version comparison, rollback, and automation of deployment pipelines**.
* The repository will be structured as shown above, with each project folder (e.g., DQ) containing subfolders for the respective Fabric artifacts.

### Step 1.2: Commit All Artifacts to Git

**Objective:** Ensure that all changes to workspace artifacts are tracked and recoverable.

Fabric does **not automatically commit changes**, so engineers must commit regularly.

**Steps to Commit Changes:**

1. Open the Fabric workspace.
2. Navigate to **Source Control Panel**.
3. Review the list of **Modified Artifacts**.
4. Select artifacts to commit.
5.  Provide a **descriptive commit message**.

    Examples:

    * `Added incremental load logic to sales pipeline`
    * `Updated semantic model relationships`
    * `Fixed dataflow transformation issue`
6. Click **Commit and Push**.

Artifacts will be saved to Azure DevOps.

### Step 1.3: Restore a Previous Version from Git

**Objective:** Recover an earlier version of an artifact from Git history.

**Recovery Scenario Examples:**

* Notebook accidentally overwritten
* Pipeline logic broken by recent change
* Report deleted or modified incorrectly
* Semantic model schema corrupted

**Steps to Restore:**

1. Open the **Azure DevOps Git Repository**.
2. Navigate to the relevant artifact folder.
3. Open **Commit History**.
4. Identify the version to restore.
5. Perform one of the following actions:

| Action          | Purpose                |
| --------------- | ---------------------- |
| Checkout Commit | View earlier version   |
| Revert Commit   | Undo a specific change |
| Create Branch   | Restore version safely |

#### Artifact-Specific Recovery Options

| Artifact        | Additional Recovery Option           |
| --------------- | ------------------------------------ |
| Notebooks       | Notebook Version History             |
| Semantic Models | Version History (Premium Workspaces) |
| Reports         | Restore previous PBIR version        |
| Pipelines       | Git rollback                         |

#### Pull Restored Version into Fabric

After reverting in Git:

1. Go to **Fabric Workspace**.
2. Open **Source Control**.
3. Select **Updates Available**.
4. Click **Pull**.

The restored artifact will appear in the workspace.

***

## 2. Data Layer (Lakehouse)

### Overview

**Git does NOT back up data.**

All Lakehouse data resides in **OneLake (ADLS Gen2)**.

Data protection is implemented using:

1. Soft Delete
2. Delta Table Time Travel
3. Data Snapshots
4. BCDR Geo Replication

### Step 2.1: Enable Soft Delete on OneLake / ADLS Gen2

**Objective:** Protect against accidental deletion of files.

Soft delete allows recovery of deleted files during a defined retention window.

**Configuration Steps:**

1. Open **Azure Portal**.
2. Navigate to the **Storage Account** used by OneLake.
3. Select **Data Protection**.

Enable:

* Soft Delete for Blobs
* Soft Delete for Containers

**Recommended Retention Settings:**

| Setting               | Recommended Value |
| --------------------- | ----------------- |
| Blob Soft Delete      | 30 days           |
| Container Soft Delete | 30 days           |

### Step 2.2: Restore Deleted Files

If files are accidentally deleted from the Lakehouse:

1. Open **Azure Storage Explorer**.
2. Navigate to the container.
3. Enable **Show Deleted Blobs**.
4. Locate the deleted file.
5. Click **Undelete**.

Files will be restored to the original location.

### Step 2.3: Use Delta Table Time Travel for Table Recovery

Delta Lake tables maintain a **transaction log**, allowing access to historical versions. This enables restoration of table data at any previous version.

**Restore Using Version Number:**

```sql
SELECT * FROM Employee_Table VERSION AS OF 5;
```

**Restore Using Timestamp:**

```sql
SELECT * FROM Employee_Table TIMESTAMP AS OF '2025-12-01T10:00:00Z';
```

**Recreate Table from Previous Version:**

```sql
CREATE OR REPLACE TABLE Employee_Table_restored
AS
SELECT * FROM Employee_Table VERSION AS OF 5;
```

This approach is ideal for:

* Accidental deletes
* Data corruption
* Bad ETL loads

### Step 2.4: Use Data Factory Copy Activity for Table Snapshots

Snapshots provide additional backup capability.

**Steps:**

1. Open **Data Factory Pipeline**.
2. Add **Copy Activity**.
3. Select **Lakehouse Table** as source.
4. Configure **Version Property**.
5. Copy data to backup location.

Example backup structure:

```
lakehouse-backups
|
├── sales_table_snapshot_2026_03_01
├── sales_table_snapshot_2026_03_07
└── sales_table_snapshot_2026_03_14
```

Snapshots allow **point-in-time restoration**.

***

## 3. Disaster Recovery and Workspace Restoration

### Overview

Disaster Recovery scenarios include:

* Regional outage
* Workspace deletion
* Capacity failure
* Critical data corruption

Recovery relies on:

* BCDR replication
* Git repository
* OneLake backups

### Step 3.1: Enable OneLake BCDR

Fabric supports **geo-replication** for OneLake storage.

BCDR ensures that:

* Data is replicated to a **paired Azure region**
* Failover can occur if the primary region becomes unavailable

This must be enabled at the **Fabric Capacity level**.

### Step 3.2: Region Failover Procedure

In case of regional failure:

**Step 1 -- Create New Capacity:** Provision Fabric capacity in the paired Azure region.

**Step 2 -- Create New Workspace:** Create a replacement workspace in the new region.

**Step 3 -- Restore Data:** Copy OneLake data from replicated storage using Spark, Azure Data Factory, or Azure Storage tools.

**Step 4 -- Restore Artifacts:** Reconnect the workspace to the **Azure DevOps Git repository**. Pull the latest branch.

Artifacts restored include:

* Notebooks
* Pipelines
* Semantic Models
* Reports
* Dataflows

### Step 3.3: Restore Deleted Workspace

Fabric retains deleted workspaces temporarily.

**Steps:**

1. Go to **Fabric Admin Portal**.
2. Navigate to **Workspaces**.
3. Filter **Deleted Workspaces**.
4. Select workspace.
5. Click **Restore**.

Provide:

* New workspace name
* Workspace administrator

**Workspace Retention:**

| Setting             | Default |
| ------------------- | ------- |
| Workspace retention | 7 days  |
| Maximum retention   | 90 days |

***

## 4. Alternative Disaster Recovery Approach

Git integration provides **rapid artifact restoration**.

In a full workspace loss scenario:

1. Create a new Fabric workspace.
2. Connect Git repository.
3. Pull artifacts.

All supported objects will be recreated.

**Artifacts Restored from Git:**

* Notebooks
* Pipelines
* Lakehouse metadata
* Semantic models
* Dataflows Gen2
* Reports
* Environment configuration files

**Items NOT Restored from Git:**

| Item                   | Reason                 |
| ---------------------- | ---------------------- |
| Lakehouse tables       | Data stored in OneLake |
| Delta files            | Runtime storage        |
| Credentials            | Security protection    |
| Secrets                | Stored in Key Vault    |
| Authentication details | Must be reconfigured   |

***

## 5. Best Practices

### Source Control

* Commit all artifacts frequently
* Use descriptive commit messages
* Enforce pull request reviews

### Data Protection

* Enable soft delete
* Monitor Delta table versions
* Maintain backup snapshots for critical tables

### Disaster Recovery Readiness

* Maintain DR documentation
* Periodically test recovery procedures
* Validate Git restore operations
* Test table time travel recovery

### Governance

Maintain a documented inventory of:

* Critical tables
* Lakehouse storage locations
* Workspace administrators
* Git repositories

***

## Process to Request Access to Azure DevOps Git

To request access to the Git repository used for Fabric development:

**Step 1:** Create a **Non-Standard Request** using the link below:

[ServiceNow Request](https://interxion.service-now.com/esc?id=sc_cat_item\&sys_id=da060612db7bf700fd586c16ca961900)

**Step 2:** Assign the request to: **BISUPPORTDBA**

**Step 3:** Provide the following information:

* Azure DevOps **Project Name**
* **Repository Name**
* Type of access required

| Access Type | Purpose         |
| ----------- | --------------- |
| Read        | View repository |
| Contribute  | Commit changes  |
| Manage      | Admin access    |

**Step 4:** If access should mirror another user, provide that user's email address.

**Step 5:** Once the request is created, send the ticket details to: **IT-TEAM-DBA**

***

## Fabric CI/CD Architecture

### 1. Git Repository Structure

```
root/
|
├── Source Data (Dev)/                # Fabric workspace (Git-synced artifacts)
|   ├── Notebooks/
|   |   └── MyNotebook.Notebook/
|   ├── Pipelines/
|   |   └── DataPipeline.DataPipeline/
|   ├── Lakehouses/
|   |   └── BronzeLH.Lakehouse/
|   ├── Environments/
|   |   └── Dev.Environment/
|   └── Eventhouses/
|       └── StreamingEH.Eventhouse/
|
└── fabric-cicd/                     # CI/CD + scripts only
    ├── .gitignore
    ├── README.md
    |
    ├── pipelines/
    |   ├── azure-pipelines-ci.yml
    |   └── azure-pipelines-cd.yml
    |
    ├── scripts/
    |   ├── Deploy-FabricArtifacts.ps1
    |   └── Get-WorkspaceArtifactIds.ps1
    |
    └── config/
        └── environment-config.json
```

![CI/CD architecture diagram](.gitbook/assets/workspace_source_control_bdr_p13_img3.png)

### 2. Development Workflow Strategy

#### Centralized Development Model

A **single centralized development workspace** is used.

This approach prevents:

* Excess Fabric capacity consumption
* Workspace sprawl
* Inconsistent deployments

#### Development Process

1. Developers build artifacts in the **Development Workspace**.
2. Changes are synced to **dev branch**.
3. Developers raise a **Pull Request (PR)**.
4. PR is reviewed by senior engineers.
5. Approved changes are merged to **main branch**.

#### Branch Strategy

| Branch | Purpose               |
| ------ | --------------------- |
| dev    | Active development    |
| main   | Production-ready code |

#### Deployment Flow

```
Development Workspace
    |
    v
Dev Branch
    |
    v
Pull Request
    |
    v
Main Branch
    |
    v
UAT Deployment
    |
    v
Production Deployment
```

Deployment to UAT and Production occurs only after **approval gates**.

***

This document defines the **official Backup and Disaster Recovery framework for Microsoft Fabric workspaces**.

It should be reviewed periodically and updated whenever:

* New Fabric capabilities are introduced
* Storage policies change
* CI/CD architecture evolves

All teams operating Microsoft Fabric environments must follow these guidelines to ensure **data integrity, operational continuity, and rapid disaster recovery**.
