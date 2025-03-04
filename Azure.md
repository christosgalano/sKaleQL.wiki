This guide explains how to configure the Azure resources required for the KQL Template Repository. You'll learn how to register an application, assign permissions, and set up federated credentials for GitHub Actions integration.

## Table of Contents

- [Azure App Registration](#azure-app-registration)
- [Assign Log Analytics Workspace Permissions](#assign-log-analytics-workspace-permissions)
- [Configure Federated Credentials for GitHub](#configure-federated-credentials-for-github)

## Azure App Registration

1. Sign in to the [Azure Portal](https://portal.azure.com/) and navigate to **Azure Active Directory** > **App registrations**.
2. Click **New registration**.
3. Enter a name for your application and click **Register**.

> [!TIP]
> Choose a descriptive name that clearly identifies the purpose of this application.

4. From the overview page, note the **Application (client) ID** and **Directory (tenant) ID** for later use.

![App Registration](/assets/images/azure/app-registration.jpg)

---

## Assign Log Analytics Workspace Permissions

1. Navigate to the **Log Analytics Workspace** you want to use with your GitHub Actions.
2. Click **Access control (IAM)**.
3. Click **Add** > **Add role assignment**.
4. In the **Role** tab, select **Log Analytics Reader** and click **Next**.
5. On the **Members** tab, select **User, group, or service principal**.
6. Click **Select members**, search for the application name created earlier, and click **Select**.
7. Click **Review + assign** to complete the assignment.

![Role Assignment](/assets/images/azure/role-assignment.jpg)

---

## Configure Federated Credentials for GitHub

> [!IMPORTANT]
> Ensure you have already created your GitHub repository using this template before proceeding.

1. Return to your registered application in Azure Active Directory.
2. Under **Manage**, click **Certificates & secrets**.
3. Select the **Federated credentials** tab.
4. Click **Add credential** and select **GitHub Actions deploying Azure resources**.

![Federated Credentials](/assets/images/azure/federated-credentials.jpg)

5. Enter the required information:
   - **Organization**: Your GitHub organization/username
   - **Repository**: The name of your KQL Template Repository
   - **Entity type**: Select **Branch**
   - **GitHub branch name**: Enter `main` (or your default branch)
   - **Name**: Enter a descriptive name for this credential
   - **Description**: Add optional details about this configuration

6. Review your entries and click **Add** to create the federated credential.

![Credential Details](/assets/images/azure/credential-details.jpg)

---

## Next Steps

With your Azure setup complete, you can now [configure GitHub](GitHub.md#setting-secret-values) with the information you obtained.
