# Azure Key Vault -- Fabric Notebook Integration Guide

*How to securely access secrets from Microsoft Fabric notebooks using Azure Key Vault*

---

## 1. Overview

Azure Key Vault is a cloud service for securely storing and accessing secrets -- passwords, connection strings, API keys, and certificates. Instead of hardcoding credentials inside a notebook, your code retrieves them at runtime from Key Vault.

**This matters for Fabric notebooks because:**

- Notebooks are visible to anyone with workspace access -- credentials must never appear in code.
- Secrets stored in Key Vault can be rotated without updating or redeploying notebook code.
- Access is controlled per-identity via Azure RBAC, creating a clear audit trail of who accessed which secret.
- One secret can be shared across multiple notebooks and pipelines without duplication.

---

## 2. How It Works

The connection from a Fabric notebook to Key Vault uses the **Fabric Workspace Managed Identity**. There are no permanent usernames or passwords to configure; the notebook authenticates itself to Azure, and Azure provides the secret based on pre-configured permissions.

**The flow is:**

```
Fabric Notebook -> Managed Identity -> Azure Key Vault -> Secret Value -> Your Code
```

---

## 3. Setup & Required Actions

Setting up a secure connection requires coordination between your development team and the designated infrastructure team. Follow the steps below to request access:

1. **Log a ServiceNow ticket** requesting the Key Vault Secrets User role assignment. Open a ServiceNow ticket at the IT portal.
2. **Provide a justification** for why you need this role -- describe the use case and which notebook or pipeline will consume the secret.
3. **Email the IT DBA team** at IT-TEAM-DBA@digitalrealty.com with your ServiceNow ticket number and the following details:
   - **Secret name** -- the name you want the secret stored under in Key Vault (follow the naming conventions in Section 6)
   - **Secret value** -- the actual credential, password, API key, or connection string to be stored
   - **Key Vault name** -- the name of the Key Vault instance the secret should be added to
4. **The IT DBA team will** create the secret in Key Vault and confirm the secret name and Key Vault URL once complete.
5. If you need additional support during this process, email **CdoPlatformSupport@digitalrealty.com**.

> **Note:** If your Key Vault uses the legacy "Access policies" model instead of RBAC (IAM), the administrator needs to add an access policy granting Get permission on Secrets for the workspace identity.

---

## 4. Sample Use Cases

Azure Key Vault is designed for any scenario where external systems interact with your data platform.

| Use Case | Description | Typical Secret Type |
|----------|-------------|---------------------|
| Graph / NoSQL Database Connectivity | Storing passwords for non-relational databases (e.g., graph databases) that Fabric notebooks query to rebuild or sync data. | Database password |
| SQL / Relational Database Connectivity | Storing connection strings or credentials for external SQL Server, PostgreSQL, or MySQL databases accessed from notebooks. | Connection string / password |
| Third-Party API Integrations | Managing API keys for external SaaS platforms (e.g., CRM, ERP, analytics tools) that notebooks pull data from or push reports to. | API key / bearer token |
| Azure Blob / Data Lake Storage | Holding shared access keys or SAS tokens for external Azure storage accounts not managed within the same Fabric workspace. | Storage access key / SAS token |
| Service Principal Authentication | Storing client secrets for service principals used to authenticate cross-service calls (e.g., Power BI, Azure ML, Purview). | Client secret |
| Dataverse / CRM Connectors | Securing credentials for Dataverse service principals that feed CRM data pipelines from Fabric. | Service principal secret |
| Certificates & OAuth Tokens | Storing PEM certificates or OAuth refresh tokens for services requiring certificate-based auth or long-lived token flows. | Certificate / OAuth token |

---

## 5. Implementation in Fabric Notebooks

### 5.1 Using notebookutils (Recommended)

Microsoft Fabric notebooks include a built-in utility called `notebookutils` that provides a direct method for retrieving Key Vault secrets. This is the simplest and most reliable approach:

```python
# 1. Define your Vault and Secret names
key_vault_name = 'your-keyvault-name'
secret_name    = 'your-secret-name'

# 2. Retrieve the secret using the Workspace Managed Identity
# No tokens or credentials needed in code
secret_value = notebookutils.credentials.getSecret(
    f'https://{key_vault_name}.vault.azure.net',
    secret_name
)

# 3. Use the secret for your connection
# Example: driver = DatabaseDriver(uri=URL, auth=(USER, secret_value))
```

### 5.2 Using the Azure SDK (Alternative)

If `notebookutils` is not available, or if you need more control (e.g., running locally or in a non-Fabric environment), use the Azure Identity and Key Vault SDK:

```python
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient

key_vault_url = 'https://your-keyvault-name.vault.azure.net'

# ManagedIdentityCredential automatically uses the workspace identity
credential = ManagedIdentityCredential()
client = SecretClient(vault_url=key_vault_url, credential=credential)

secret_value = client.get_secret('your-secret-name').value
```

> The Azure SDK packages (`azure-identity`, `azure-keyvault-secrets`) are pre-installed in Fabric notebooks. You do not need to pip install them.

---

## 6. Secret Naming Conventions

Use a consistent naming pattern so secrets are discoverable and unambiguous. Key Vault secret names support **letters, numbers, and hyphens only** -- no underscores or spaces.

> **Example:** `salesforce-api-key` or `synapse-conn-string` -- not `salesforce_api_key` or `synapse conn string`.

> **Note:** When the IT DBA team creates a secret on your behalf, they will confirm the exact secret name to use. Always use the name provided by the IT team -- do not rename or create duplicate secrets independently.

| Secret Name Pattern | What It Stores | Used By |
|---------------------|----------------|---------|
| `<service>-db-password` | External database password | Data engineering notebooks |
| `<service>-conn-string` | Connection string for external data store | Ingestion pipelines |
| `<service>-client-secret` | Service principal client secret | Cross-service auth flows |
| `<account>-storage-key` | Azure Blob / Data Lake access key | File export notebooks |
| `<api>-api-key` | Third-party API key | Integration notebooks |

---

## 7. Troubleshooting Common Issues

| Error / Symptom | Likely Cause & Fix |
|-----------------|-------------------|
| 403 Forbidden / Access Denied | The workspace managed identity has not been granted the Key Vault Secrets User role. An Azure administrator must add the role assignment. |
| ResourceNotFound / Secret not found | The secret name in your code does not exactly match the name in Key Vault. Secret names are case-sensitive. |
| VaultNotFound / DNS resolution failure | The Key Vault URL is incorrect. Verify: `https://{your-keyvault-name}.vault.azure.net` -- the name must match exactly. |
| notebookutils not defined | You are running the notebook outside Fabric (e.g., locally). Use the Azure SDK approach (Section 5.2) for non-Fabric environments. |
| Secret value returns None or empty | The secret exists but has no value, or a previous version is active. Check that the latest version is enabled and has a value in Key Vault. |
