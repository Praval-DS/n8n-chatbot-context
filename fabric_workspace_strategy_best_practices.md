# Fabric Workspace Strategy & Best Practices

## Core Workspace -- Source Data

The **Source Data workspace** is the central and foundational workspace managed by the **Corporate Data Office (CDO)**. It functions as the enterprise entry point for all data ingestion and initial processing activities. This workspace contains all required ingestion components such as pipelines, notebooks, copy jobs, monitoring, and related artifacts used to collect, validate, transform, standardize, and store data from various source systems.

Its primary purpose is to ensure data quality, governance, security, and consistency before making trusted, structured datasets available for consumption by satellite or feature workspaces across the organization.

### Purpose

The primary objective of the Source Data workspace is to:

- Collect data from various internal and external source systems
- Ensure data quality, consistency, and standardization
- Make trusted data available for downstream consumption

This workspace acts as the single, governed entry point for data entering the organization's data platform.

### Key Components

The Source Data workspace includes, but is not limited to:

- **Data Pipelines** -- For orchestrating and automating data ingestion workflows
- **Notebooks** -- For data transformation, validation, and processing logic
- **Copy Jobs** -- For moving data from source systems into bronze schema
- **Data Integration Artifacts** -- Including connections and monitoring components
- **Logging and Monitoring Mechanisms** -- To ensure reliability and traceability of data processes

### Core Responsibilities

- Ingest data from multiple source systems (databases, APIs, files, cloud storage, etc.)
- Perform initial data validation and cleansing
- Maintain data lineage and governance controls
- Provide curated and ready-to-use datasets for satellite or feature workspaces

In summary, the Source Data workspace is the **central data ingestion and preparation layer** of the data platform, ensuring that all downstream workspaces receive reliable, governed, and high-quality data.

---

## Lakehouse -- LH_Source_Data

The **LH_Source_Data Lakehouse**, located in the Source Data workspace, is the centralized repository that stores curated and validated datasets prepared for downstream use. It provides a governed data source that satellite or feature workspaces can access in **read-only mode** to ensure data integrity and consistency across the platform.

### Purpose

The purpose of the LH_Source_Data Lakehouse is to provide a **single, trusted location for enterprise datasets** so that multiple workspaces can access the same standardized data without duplication or independent data ingestion.

### Details

- Contains datasets that have completed ingestion, validation, and standardization processes.
- Satellite workspaces access the data by creating **shortcuts** to required Lakehouse objects.
- Access is provided through **controlled permissions**, typically using security groups.
- All data management and structural changes are handled within the **Source Data workspace** under CDO governance.

This model supports consistent data usage, simplified access management, and centralized governance across all workspaces.

---

## Creation of a New Satellite Workspace

To request the creation of a new satellite workspace, an email must be sent to **IT-TEAM-DBA** (CdoPlatformSupport@digitalrealty.com) outlining the business justification, intended purpose, and expected usage of the workspace. The request should provide enough information for the team to review and provision the workspace according to organizational standards.

### Purpose

The purpose of this process is to ensure that new workspaces are created in a controlled and governed manner, aligning with enterprise data architecture, security policies, and resource management practices.

### Request Requirements

- Clearly describe the business need or project objective.
- Specify the purpose of the workspace (analytics, reporting, data modeling, etc.).
- Identify the teams or users who require access and determine the appropriate level of access for each (e.g., read/viewer access or edit access).
- Include any relevant data dependencies or integrations if applicable.

Once reviewed and approved, CdoPlatformSupport@digitalrealty.com will provision the workspace and configure the necessary access and settings.

---

## Accessing LH_Source_Data from Satellite Workspaces

Satellite or feature workspaces access data from the LH_Source_Data Lakehouse by creating shortcuts to the required tables or objects in the master Lakehouse. These shortcuts allow workspaces to reference the centralized datasets directly without copying or storing duplicate data.

### Purpose

The purpose of using shortcuts is to enable efficient and governed data sharing across workspaces while ensuring that all consumers use the same centralized and up-to-date datasets.

### Key Points

- Shortcuts act as references to tables or objects stored in the LH_Source_Data Lakehouse.
- Data remains stored in the master Lakehouse; no physical duplication occurs.
- Satellite workspaces can use referenced data for analytics, reporting, and modeling.
- This approach ensures consistent data usage and centralized governance across the platform.

---

## Granting Access to the Master Lakehouse for a New Satellite Workspace

Access to the LH_Source_Data Lakehouse is managed using Microsoft Entra ID security groups. This ensures that permissions are applied consistently and can be managed at scale.

### Purpose

The purpose of this model is to ensure that only authorized users and workspaces can access the curated data sets stored in the master Lakehouse.

### Access Provisioning Process

For each satellite workspace, a dedicated security group is created to represent the workspace users.

All relevant users of the satellite workspace must be added to this group. Once configured, the security group is granted read-only access to the LH_Source_Data Lakehouse.

After access has been granted, users can create shortcuts to the required Lakehouse tables from within their satellite workspace.

This group-based model simplifies permission management and ensures consistent access control across the platform.

---

## Workspace Governance: Roles and Responsibilities

## How to Request Access to a Microsoft Fabric Workspace

Access to Microsoft Fabric workspaces is managed through **Microsoft Entra ID security groups**. Each workspace has a designated owner who is responsible for coordinating, approving, and managing user access.

### 1. Access Request Process

Follow the steps below to request access to a Fabric workspace:

1. **Contact the Workspace Owner:** Share the workspace name, users' business email addresses, business justification, and the required access level.
2. **Determine the Appropriate Access Level:** The workspace owner reviews the request and identifies the appropriate security group based on the user's responsibilities and access requirements.
3. **Submit a ServiceNow Request:** The workspace owner raises a ServiceNow ticket requesting that the specified users be added to the appropriate Microsoft Entra security group. Use the existing security group associated with the workspace.

### 2. Access Levels and Security Groups

Each workspace has three associated Microsoft Entra security groups corresponding to the available workspace roles.

**Example – Workspace Name: Data Products**

| Access Level | Microsoft Entra Security Group |
|---|---|
| Member | az-sg-fabric ws - Data Products - Member |
| Contributor | az-sg-fabric ws - Data Products - Contributor |
| Viewer | az-sg-fabric ws - Data Products - Viewer |

The workspace owner should assign users to the **lowest access level that meets their business requirements**.

**Important:** Users must be added to the appropriate Microsoft Entra security group rather than being assigned directly to the Fabric workspace. The same owner-led ServiceNow process must be followed for access changes or removals.

### 3. Information Required in the ServiceNow Ticket

The workspace owner should include the following details when submitting the access request:

- Fabric workspace name.
- User's full name and business email address.
- Required access level (Viewer, Contributor, or Member).
- Corresponding Microsoft Entra security group name.
- Business justification for the access request.
- Any additional data access requirements, including Lakehouse, Warehouse, SQL endpoint, or shortcut access, where applicable.

### 4. Accessing the Workspace After Approval

Once the ServiceNow request has been fulfilled and the user has been added to the appropriate security group:

1. Sign in to Microsoft Fabric using your organizational account.
2. Navigate to the requested workspace and verify that you can access it.
3. If you are already signed in and cannot see the workspace, sign out of Microsoft Fabric and sign back in to refresh your access.
4. If the workspace is accessible but specific data items, tables, or views remain inaccessible, contact the workspace owner. Include the item or table name and the exact error message to help troubleshoot the issue.

### 5. Important Notes and Considerations

- **Workspace ownership:** The Workspace Agent initially adds the designated workspace owner to the Member security group and assigns them ownership of all three security groups (Member, Contributor, and Viewer).
- **Additional user access:** All subsequent user access requests must be initiated by the designated workspace owner through ServiceNow.
- **Least-privilege access:** The workspace owner should select the minimum access level necessary for the user's responsibilities.
- **Existing workspaces:** Older workspaces may follow different security group naming conventions. Always confirm the exact Entra security group name with the workspace owner before submitting a ServiceNow request.
- **Workspace-specific access:** Access to one Fabric workspace does not automatically provide access to other workspaces or all underlying data sources.
- **Additional data permissions:** Workspace access and data-level permissions are separate considerations. Any additional requirements for Lakehouse tables, Warehouse objects, SQL endpoints, or shortcut-based data access should be explicitly included in the request and coordinated with the relevant data owner.

---

## 5. Connections Management Strategy in Fabric

Connections to external data sources in Microsoft Fabric are created using a dedicated Active Directory (AD) Service Account with Multi-Factor Authentication (MFA) disabled. A Pro license should be assigned to this AD service account to enable its use in Microsoft Fabric. After a connection is created, it must be shared with the appropriate workspace security groups through the Manage Connections and Gateways interface. This approach ensures that connections remain stable, centrally managed, and accessible to authorized workspace members without depending on individual user credentials.

These shared connections are typically used in Pipelines, Copy Jobs, Dataflows, and other Fabric data integration components. However, these connections cannot be directly used within Notebooks, and alternative authentication or connection methods must be used when accessing external data sources from notebooks.

### Purpose

The purpose of this strategy is to ensure consistent and reliable connection management across Fabric workspaces. By using a service account and sharing connections through security groups, the platform avoids disruptions caused by personal account changes and ensures that all authorized users can access the connection when developing or running Fabric workloads.

### Connection Sharing Process

1. In Microsoft Fabric, click on the **Settings** (Gear) icon.
2. Under the **Resources and Extensions** section, select **Manage connections and gateways**.
3. In the redirected page, locate the connection that was created.
4. Click the three dots (More options) next to the connection.
5. Select **Manage users**.

### Adding Users and Roles

1. In the **Search by name or email** field, enter the name or email address of the user you want to add.
2. Once the user appears in the **Shared with** section, select the person you want to grant access to.
3. In the **Access level** section, choose the appropriate permission based on the level of control you want to provide.

### Access Levels

- **User** -- Allows the user to access and use the data source in their reports or artifacts but does not allow them to share it with others.
- **User with resharing** -- Allows the user to use the data source and share the connection with other users if needed.
- **Owner** -- Provides full control over the data source, including using it, managing configurations, updating credentials, and controlling user access.

After selecting the appropriate access level, click **Share** to grant access.

### Example -- Data Quality (DQ) Workspace

For the DQ workspace, the connection should be shared with the following security groups:

- **Fabric WS - DQ - Member**
- **Fabric WS - DQ - Contributor**

Sharing the connection with these groups ensures that all authorized workspace members can access and use the connection without requiring individual configuration. This approach maintains consistent access control and simplifies connection management across the platform.

### Service Account Creation

To create the required Active Directory Service Account, a request must be submitted through the Service Desk.

**Request link:** [AD Account Request - Employee Center](https://interxion.service-now.com)

Once created, request a Pro license assignment for this account so it can be used to configure shared connections and maintain stable authentication across Fabric services.
