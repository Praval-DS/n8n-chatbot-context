# How to Create a Credential in n8n

## Step 1: Open n8n
Log in to your n8n instance.

## Step 2: Go to the Credentials Page
Go to Overview page in n8n and select Credentials tab and then on the top right 
select Create credential

## Step 3: Select the Type of Credential
Add new credential dialog box with search option and list will appear.
Type the name of the application or service you want to connect to, for example:
- HTTP Request
- PostgreSQL
- Microsoft Graph
- Google Drive
- Slack, etc.

Click on the credential type you want.

## Step 4: Fill in the Required Details
You will now see a form depending on the type of service.

Fill the fields such as:

- Name of credential (example: Prod-API, MyDB-Test, Slack-Bot)
- Authentication method (API key, OAuth2, Username+Password, etc.)
- Base URL, Host, Database name (if needed)
- API key, token, client secret, password, etc.

## Step 5: Requesting App Registration for OAuth2 (Client ID & Secret)

To use OAuth2 authentication in n8n, you will need an **App Registration** (if you don’t already have one).
### Request Process
- Create a ServiceNow request using the link below: [app registration request](https://interxion.service-now.com/esc?id=sc_cat_item&sys_id=da060612db7bf700fd586c16ca961900)  
- Ensure the ticket is assigned to **L3 Systems Administration** (Very Important) 
- Monitor the ticket regularly for updates, as it will be assigned to an System engineer
- Follow up with the assigned engineer via email if there are delays or additional clarifications needed  

### Required Information
Provide the following details in your request:
- **App Name**  
  A name relevant to your application or workflow  
- **Purpose**  
  Brief justification for why the app registration is needed  
- **OAuth Redirect URL**  
  https://n8n-dev.digitalrealty.com/rest/oauth2-credential/callback  
  Request them to add this URL to the app registration  
- **API Permissions**  
  Mention the required API permissions (these are typically listed in the n8n credential configuration screen)

### Expected Output
Once the request is completed, the assigned engineer will provide:
- **Tenant ID**
- **Client ID**  
- **Client Secret**  
Use these details to configure your OAuth2 credentials in n8n.

**Important:** When configuring the OAuth2 credential in n8n, replace **`common`** in any OAuth2 URL (Authorization URL, Access Token URL) with your **Tenant ID**. If the engineer did not provide a Tenant ID, follow up and request it — it is required for OAuth2 to work correctly.

## Step 6: Configure Credential in n8n

After receiving the **Tenant ID, Client ID, and Client Secret**, follow the below steps:

1. Go to **Credentials** in n8n.
2. Click **Create Credential**.
3. Select **Microsoft Outlook OAuth2 API** (or the required credential type).

Now paste the details exactly as follows:

- **Client ID** → Paste the *Client ID* provided by L3 team.
- **Client Secret** → Paste the *Client Secret* provided by L3 team.
- **Tenant ID** → Paste the *Tenant ID* provided by L3 team.
- **Auth URL** →  
  `https://login.microsoftonline.com/common/oauth2/v2.0/authorize`  

- **Access Token URL** →  
  `https://login.microsoftonline.com/common/oauth2/v2.0/token`

  Replace the word common with actual <Tenant-ID>

  (for example: `https://graph.microsoft.com/.default` or specific scopes as mentioned in your requirement).

Ensure the **OAuth Redirect URL** shown in n8n matches exactly with the one added during app registration.
---
## Step 8: Connect and Authorize

1. Click **Connect my Account**.
2. Sign in using your organization account.
3. Accept the requested permissions.
4. Once authentication is successful, the credential status will show as **Connected**.

Click **Save**.

The OAuth2 credential is now configured and ready to use in your workflow.

# Referencing Secrets from Azure Key Vault in n8n
We use **Azure Key Vault** for secure credential storage and management within n8n.

## Access & Responsibility
Secrets from Azure Key Vault are **not directly accessible to all users**.

- Only **instance owners and administrators** can configure and reference secrets in n8n  
- If you need to use a secret from Azure Key Vault, you must **reach out to the DBA team** for:
  - Adding the secret to Key Vault  
  - Credential configuration in n8n  

## How Secrets Are Referenced
Authorized users (admins/instance owners) can reference secrets in node expressions using:
users can select **Expression** and write an expression **{{$secrets.azureKeyVault[‘secret-name’]}}** to use secret value from azure key vault.

Replace `'secret-name'` with the actual name of the secret.

**Examples:**
- CLIENT-ID  
- CLIENT-SECRET  
- TENANT-ID  
  ![ReferencingAzureKeyVaultSecrets](https://cdostorageacct.blob.core.windows.net/n8n-chatbot/n8n_images/ReferencingAzureKeyVaultSecrets.png)

## Important Limitations in n8n

Azure Key Vault can only be used to **parameterize credentials**, not arbitrary sensitive inputs inside workflow nodes.

This means you **cannot** use Key Vault secrets directly for values such as:
- API keys or URLs entered in HTTP nodes  
- Teams ID or Channel ID in Teams nodes  

This is a known limitation in n8n:  
https://docs.n8n.io/external-secrets/

## Security Guidelines

- Do **not** include any **PII** or sensitive data unless absolutely necessary  
- Always use approved credential management practices  
- Avoid hardcoding secrets in workflows  
