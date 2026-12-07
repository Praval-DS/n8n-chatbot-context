# n8n\_quickstart\_guide

## **n8n Quick Start Guide**

This guide is designed to help new users get started with n8n quickly and confidently.\
By the end, you will know how to:

* Request and access n8n environments

For general n8n support, users can email to [**CdoPlatformSupport@digitalrealty.com**](mailto:CdoPlatformSupport@digitalrealty.com)

## Purpose

This guide helps new users quickly get started with the n8n automation platform. It provides step-by-step instructions for requesting access, It ensures that:

* Platform usage remains consistent and auditable across environments.

## Summary

n8n is a workflow automation platform that allows users to integrate systems, automate repetitive tasks, and manage workflows efficiently. This guide provides step-by-step instructions for new users to get started, backups, and version control integration.

Following this guide ensures that users can confidently create workflows, maintain them securely, and leverage n8n features effectively, minimizing downtime and errors.

## Getting Started with n8n

### 1.1 Requesting n8n Access

To request access to n8n, create a **Non-Standard Request** in ServiceNow using the link:\
https://interxion.service-now.com/esc?id=sc\_cat\_item\&sys\_id=da060612db7bf700fd586c16ca961900

Fill in the request form as follows:

#### Required Fields

* **Caller** : Your name will be auto-populated.
* **Location** : Select your location (e.g., `IN-HYD01`).
* **Assignment Group** : `L1 Service Desk`
* **Short Description** : Request for n8n access
* **Description** : Requesting access to n8n. Please add me to the AD/Entra group **N8N-DEV-SSO-Users**.

#### Additional Information

Provide a brief justification for access. Example:\
I require n8n access to build and manage workflow automation for \<project/use case>.

#### Approval Process

* Once the request is submitted, you will receive a confirmation email. After approval, access will be automatically provisioned via Azure AD (Entra ID) by adding you to the group: **N8N-DEV-SSO-Users**
* Please monitor your ServiceNow request. Once the request stage is marked as **Completed**, you will be able to log in to n8n.

#### Accessing n8n

You can log in to n8n using the following link: [n8n-dev](https://n8n-dev.digitalrealty.com/)

* Click **Continue with SSO** to log in ![accessing-n8n](https://cdostorageacct.blob.core.windows.net/n8n-chatbot/n8n_images/LoginScreen.png)
* Username and password login is disabled for security compliance

### 1.2 Requesting App Registration for OAuth2 (Client ID & Secret)

To use OAuth2 authentication in n8n, you will need an **App Registration** (if you don’t already have one).

#### Request Process

* Create a ServiceNow request using the link below: [app registration request](https://interxion.service-now.com/esc?id=sc_cat_item\&sys_id=da060612db7bf700fd586c16ca961900)
* Ensure the ticket is assigned to **L3 Systems Administration** (Very Important)
* Monitor the ticket regularly for updates, as it will be assigned to an System engineer
* Follow up with the assigned engineer via email if there are delays or additional clarifications needed

#### Required Information

Provide the following details in your request:

* **App Name**\
  A name relevant to your application or workflow
* **Purpose**\
  Brief justification for why the app registration is needed
* **OAuth Redirect URL**\
  https://n8n-dev.digitalrealty.com/rest/oauth2-credential/callback\
  Request them to add this URL to the app registration
* **API Permissions**\
  Mention the required API permissions (these are typically listed in the n8n credential configuration screen)

#### Expected Output

Once the request is completed, the assigned engineer will provide:

* **Tenant ID**
* **Client ID**
* **Client Secret**\
  Use these details to configure your OAuth2 credentials in n8n.

**Important:** When configuring the OAuth2 credential in n8n, replace **`common`** in any OAuth2 URL (Authorization URL, Access Token URL) with your **Tenant ID**. If the engineer did not provide a Tenant ID, follow up and request it — it is required for OAuth2 to work correctly.

### 1.3 Accessing n8n

* **Development (Dev):** For building and testing workflows.
* **Production (Prod):** Managed by platform admins for approved workflows only.

#### **Dev Environment**

You can log in to n8n at this link: https://n8n-dev.digitalrealty.com/

To Login, click “Continue with SSO”. Username & password login is disabled for security compliance.

![accessing-n8n](https://cdostorageacct.blob.core.windows.net/n8n-chatbot/n8n_images/LoginScreen.png)

If you have not already requested access, create a ServiceNow ticket requesting to be added to the AD/Entra group N8N-DEV-SSO-Users with a brief justification as to why you need access.

If your SSO login fails and you’ve confirmed that you’ve been added to AD/Entra group **N8N-DEV-SSO-Users**, then contact **CdoPlatformSupport@digitalrealty.com** or tag the Platform Admin (Ashutosh Anand) in your ServiceNow ticket for assistance.

#### **Production Environment**

Access to the Production environment cannot be granted by default.

If there is an exceptional business requirement, please send an email to [**CdoPlatformSupport@digitalrealty.com**](mailto:CdoPlatformSupport@digitalrealty.com) with proper justification for review and approval.

Please note that the n8n Production instance is intended solely for deployment and monitoring purposes. To ensure stability and prevent unintended changes, no user development or workflow modifications should be performed in the Production environment.

All development, testing, and configuration activities must be carried out in the n8n Development instance. Once workflows are finalized and approved, they will be deployed to Production through the designated process.

To maintain this structure, user access to the Production instance will be restricted. Only the admin and deployment team will have the necessary permissions for monitoring and deployment.

Users must always develop and validate workflows in **Dev** before requesting deployment to **Prod** to ensure consistency, version control, and stability.

### 1.4 n8n Roles

There are three account types:

* **Owner:** Full administrative access
* **Admin:** Can manage credentials, Git operations, and global settings
* **Member:** Can create and edit workflows assigned to them

![Roles\&Permissions](https://cdostorageacct.blob.core.windows.net/n8n-chatbot/n8n_images/Permissions.png)

Refer to the [official n8n RBAC documentation](https://docs.n8n.io/user-management/rbac/role-types/) for detailed permissions.

## References Documents

* Workflow creation guide - [workflow-creation-guide](n8n_workflow_guide.md)
* Credential management - [n8n-credential-guide](n8n_credential_guide.md)
* Complete n8n infrastructure setup - [n8n-infrastructure-setup](n8n_infrastructure_setup.md)
* Postgres backup & recovery - [n8n-backup-strategy](n8n_backup_strategy.md)
* N8n architecture overview - [n8n architecture understanding](n8n_architecture_understanding.md)
* N8n Git version control - [n8n-version-control](n8n_versioncontrol.md)
