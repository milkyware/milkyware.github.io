---
title: Federated Credentials for Passwordless App Service Authentication
tags:
  - Azure
  - Entra ID
  - App Service
  - Managed Identity
  - Federated Credentials
  - Terraform
  - Multi-tenant
  - Passwordless
  - Security
---

Earlier this year I moved a web app off client secrets for its access to a series of Microsoft Entra tenants. Each tenant had an app registration with the Microsoft Graph application permissions the app needed and a client secret. The secrets were stored in Key Vault, the app built a `TokenCredential` per tenant from them, and a weekly Azure Pipeline checked expiry, renewed each secret, updated the vault and triggered the App Service to refresh its Key Vault references.

The replacement is a single multi-tenant app registration that the App Service's managed identity federates into, so no secret is stored or rotated. In this post I'll provision that with Terraform and verify the exchange from inside the App Service, in the home tenant and in a second tenant that has consented. The sample is the Terraform plus a script that runs the same exchange in the container.

## How the Trust Works

App Service exposes a managed identity token endpoint through `IDENTITY_ENDPOINT` and a rotating `IDENTITY_HEADER`. Requesting a token for `api://AzureADTokenExchange` returns a signed token whose subject is the identity's principal ID, issued by its home tenant.

A **federated identity credential** on the app registration declares that issuer, subject and audience as trusted. When the app posts that token as a `client_assertion` with `grant_type=client_credentials`, Entra ID matches the issuer and subject against the credential and issues an app-only token for the resource named in `scope`. The full contract is in Microsoft's **[configure an application to trust a managed identity](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity)** guide.

The subject must be the managed identity's object (principal) ID, not its client ID, and the issuer must be `https://login.microsoftonline.com/<tenant-id>/v2.0` for the tenant hosting the identity.

## Prerequisites

You need Terraform 1.5 or later, the Azure CLI, a subscription you can deploy into, and permission to create app registrations. Because `User.Read.All` is a Microsoft Graph app role, granting admin consent also takes the **Privileged Role Administrator** role or an equivalent custom role. For a second tenant, the administrator who approves consent needs the same role.

The configuration constrains `azuread` to 3.x and `azurerm` to 5.x; the runs shown here used `azuread` 3.10.0 and `azurerm` 5.16.0. Snippets here are excerpts: the provider blocks, variables, remaining data sources, resource group, service plan and outputs are in the sample repository.

## Building the Terraform

The registration is multi-tenant, and its Graph permission is configured against the published `MicrosoftGraph` resource. Creating the service principal and assigning the app role in the home tenant grants admin consent there; the `azuread` provider cannot do that in another tenant.

```terraform
data "azuread_application_published_app_ids" "well_known" {}

data "azuread_service_principal" "msgraph" {
  client_id = data.azuread_application_published_app_ids.well_known.result["MicrosoftGraph"]
}

resource "azuread_application_registration" "app" {
  display_name     = "app-${var.prefix}"
  sign_in_audience = "AzureADMultipleOrgs"
}

resource "azuread_service_principal" "app" {
  client_id = azuread_application_registration.app.client_id
}

resource "azuread_application_api_access" "graph" {
  application_id = azuread_application_registration.app.id
  api_client_id  = data.azuread_application_published_app_ids.well_known.result["MicrosoftGraph"]
  role_ids       = [data.azuread_service_principal.msgraph.app_role_ids["User.Read.All"]]
}

resource "azuread_app_role_assignment" "graph_home" {
  app_role_id         = data.azuread_service_principal.msgraph.app_role_ids["User.Read.All"]
  principal_object_id = azuread_service_principal.app.object_id
  resource_object_id  = data.azuread_service_principal.msgraph.object_id
}
```

![image1](/images/app-service-federated-credentials/image1.png)

Next comes the managed identity and the credential that trusts it:

```terraform
resource "azurerm_user_assigned_identity" "app" {
  name                = "id-${var.prefix}-${random_string.suffix.result}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
}

resource "azuread_application_federated_identity_credential" "uami" {
  application_id = azuread_application_registration.app.id
  display_name   = "app-service-uami"
  description    = "Trust the App Service user-assigned managed identity"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://login.microsoftonline.com/${data.azurerm_client_config.current.tenant_id}/v2.0"
  subject        = azurerm_user_assigned_identity.app.principal_id
}
```

**N.B.** `subject` takes the identity's `principal_id`. Its `client_id` is a different value and is only used when the app requests the managed identity token.

![image2](/images/app-service-federated-credentials/image2.png)

The App Service carries the identity and the three settings the verification script reads:

```terraform
resource "azurerm_linux_web_app" "this" {
  name                = "web-${var.prefix}-${random_string.suffix.result}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  service_plan_id     = azurerm_service_plan.this.id

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.app.id]
  }

  site_config {
    application_stack {
      python_version = "3.12"
    }
    app_command_line = "python3 -m http.server 8000"
  }

  app_settings = {
    IDENTITY_CLIENT_ID = azurerm_user_assigned_identity.app.client_id
    APP_CLIENT_ID      = azuread_application_registration.app.client_id
    TARGET_TENANT_ID   = local.target_tenant_id
  }
}
```

The Python stack and HTTP server keep the container running without application code. The script passes `IDENTITY_CLIENT_ID` so the token is issued for the user-assigned identity.

![image3](/images/app-service-federated-credentials/image3.png)

Apply it with `terraform apply`, then open a shell in the App Service:

```bash
az webapp ssh --resource-group "$(terraform output -raw resource_group_name)" \
  --name "$(terraform output -raw app_service_name)"
```

The App Service runs Python 3.12 and the script uses only the standard library, so download and run it:

```bash
curl -fsSL https://raw.githubusercontent.com/milkyware/blog-app-service-federated-identity/main/scripts/verify.py -o verify.py
python3 verify.py
```

## Verifying the Token Exchange

The script first gets a managed identity token for `api://AzureADTokenExchange` from the App Service endpoint and reads the home tenant from its `tid` claim. It then exchanges the identity token at that tenant's token endpoint with the app registration's client ID, prints the token's app roles (labelled `scopes` in the script's output) and lists users with it:

```plaintext
1. Requesting a managed identity token for api://AzureADTokenExchange
   token acquired (2092 characters)
2. Home tenant <home-tenant-id>
   Exchanging it for a Microsoft Graph token
   token acquired (2356 characters)
   scopes: User.Read.All
   Calling Microsoft Graph /users
   returned 8 users
3. Target tenant matches the home tenant; set TARGET_TENANT_ID or pass a tenant ID to test another tenant
```

No client secret exists at any point. A query of the app registration returns `"passwordCredentials": []`, and nothing in the Terraform creates an `azuread_application_password`.

## Consenting a Second Tenant

The registration is multi-tenant, but that alone creates nothing in another tenant. An administrator there must approve the admin consent URL, which creates the service principal and grants the configured permission in that tenant:

```bash
terraform apply -var "target_tenant_id=<second-tenant-id>"
terraform output -raw admin_consent_url
```

The URL has the form `https://login.microsoftonline.com/<second-tenant-id>/adminconsent?client_id=<application-client-id>`. After approval, the application appears under Enterprise applications in the second tenant, and the updated `TARGET_TENANT_ID` setting makes the script repeat the exchange there:

```plaintext
1. Requesting a managed identity token for api://AzureADTokenExchange
   token acquired (2092 characters)
2. Home tenant <home-tenant-id>
   Exchanging it for a Microsoft Graph token
   token acquired (2348 characters)
   scopes: User.Read.All
   Calling Microsoft Graph /users
   returned 8 users
3. Target tenant <target-tenantid>
   Exchanging it for a Microsoft Graph token
   token acquired (2380 characters)
   scopes: User.Read.All
   Calling Microsoft Graph /users
   returned 24 users
```

**IMPORTANT** The home tenant's federated identity credential works in the second tenant only because the service principal exists there. Running the exchange against a tenant without consent fails with `AADSTS7000229: ... is missing service principal in the tenant`. Tokens cannot be issued until each tenant consents; see **[Grant tenant-wide admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent)** for the administrator role requirements.

![image4](/images/app-service-federated-credentials/image4.png)

## Sample Repo

The Terraform and verification script described in this post live in one repository.

[![milkyware/blog-app-service-federated-identity - GitHub](https://gh-card.dev/repos/milkyware/blog-app-service-federated-identity.svg)](https://github.com/milkyware/blog-app-service-federated-identity)

## Wrapping Up

Federated credentials give the App Service's managed identity a way to call Microsoft Graph without a client secret. The Terraform in this post provisions that trust as a set of declarative resources, so the app registration, identity and federated credential can be managed together rather than maintaining a secret lifecycle alongside them.

The verification demonstrated the complete exchange: tokens carrying `User.Read.All` and successful user queries in both the home tenant and a consenting second tenant. It also confirmed that the app registration has no password credentials. That removes the need to store, rotate and refresh application secrets while keeping the API permissions managed by Entra ID.

Admin consent is still required in each tenant before a token can be issued there. Once that is in place, the same registration and the same managed identity can serve every tenant that accepts it, without a separate secret to manage for each one. Thanks for reading — I hope this helps you retire a few secrets of your own.
