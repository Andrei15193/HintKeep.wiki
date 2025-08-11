## Environment Overview

TODO: separate this into multiple pages, it's getting heavy.

HintKeep is an app deployed in the cloud using two platforms, Netlify for the frontend and DNS configuration, and Azure for the backend and storage.

**Used Services and Features**

* Netlify
  * Account
    * Projects (sites)
      * Zip deployments
      * DNS configuration
      * Environment variables
      * Post-processing scripts
* Azure
  * Entra ID
    * Service Principals
  * Environment Resource Group
    * App Service Plan (shared)
      * Functions App
        * System Managed Identity
      * Storage Account
  * Azure Bicep
  * Zip deployments
* GitHub
  * Repository
  * Issues
  * Actions
  * Wiki
  * Projects

![architecture overview](https://github.com/user-attachments/assets/a1eb48b0-ede0-44f0-9122-c7146bbdff75)

## Setup and Configuration

### Prerequisites

* Azure Account: [Microsoft Azure | Create Your Azure Free Account Or Pay As You Go](https://azure.microsoft.com/pricing/purchase-options/azure-account)
* Netlify Account: [Netlify | Sign up to deploy your project](https://app.netlify.com/signup)
  * A custom domain configured with Netlify DNS: [Netlify | Set up Netlify DNS](https://docs.netlify.com/manage/domains/set-up-netlify-dns/)
* GutHub Account [GitHub | Sign up for GitHub](https://github.com/signup)

### Manual Steps

#### Configure Netlify

##### Personal Access Token for Deployments

**Click** on the **account profile picture** (bottom left), click on **user settings**.  
![user settings navigation](https://github.com/user-attachments/assets/2ba9fba5-0be9-4aff-87e9-91a44004fbea)

Select **Applications** and click on **new access token**.  
![user application settings](https://github.com/user-attachments/assets/a20a6eee-5a67-4f6d-b368-58d2a13e568e)

Fill the details and generate the token, these should be periodically rotated and even though one has access to the entire account, it is best to have one token per environment for traceability and increased security.  
![generate personal access token](https://github.com/user-attachments/assets/3eac42e0-40eb-4cd6-a1b6-9f5a71ebeed3)

Copy the resulting token, it will be configured later on in GitHub.  
![generated access token](https://github.com/user-attachments/assets/448b7d4e-2d24-4b2b-a646-098388b99415)

##### Project Configuration (site)

Navigate to the associated team of the Netlify account, click on **Add new project** and then select **deploy manually**, all used features are covered by the free tier.  
![team details](https://github.com/user-attachments/assets/5ebdf64d-4b78-40e2-a205-4b3d0eb771e6)

Select or drag and drop a folder containing an `index.html` file.  
![upload index.html](https://github.com/user-attachments/assets/bb03547b-9086-4110-bb85-3eb6b94a63d3)

Go to **Project configuration** and click on **Change project name**.  
![project configuration](https://github.com/user-attachments/assets/f6a9c4b0-7d02-4913-ae33-8ddc25e15354)

Enter the new name, prefix it with hintkeep to provide a namespace for it. Copy the project ID (site ID), this will be configured in GitHub later on.  
![change project name](https://github.com/user-attachments/assets/46d783fd-94e8-408f-a915-77c9178fedc1)

Navigate to **Domain management**, click on **Add a domain** and select **add a domain you already own**.  
![project domain management](https://github.com/user-attachments/assets/d150e05a-8f59-43f0-b0a5-a53606b11679)

Fill the form, verify and then add the subdomain.  
![verify subdomain](https://github.com/user-attachments/assets/0c91513f-6ac2-4120-9663-ed32bfb4e168)

Under HTTPS click on force HTTPS, a certificate will be acquired and rotated using [Let's Encrypt](https://letsencrypt.org/).  
![force HTTPS](https://github.com/user-attachments/assets/684aa56f-a466-45ba-af0d-ad1435e510e7)

#### Configure Azure

##### Configure Service Principal for Deployments

From the Azure Portal, navigate to Entra ID.  
![azure portal](https://github.com/user-attachments/assets/db59ac25-f037-4052-ac53-a6ed26b7a723)

Under **Manage**, select **App Registrations** and click on **New registration**.  
![add app registration](https://github.com/user-attachments/assets/1202f5a2-a8d3-43c7-bc1e-36c89982a980)

Fill the form, generally, there should be a Service Principal (App Registration) for each environment or group of environments when allowing access at the subscription level for extra security and traceability. Click on **register**.  
![creating app registration](https://github.com/user-attachments/assets/fd75006f-7183-445f-9e90-1fe5d2f885a9)

Once created, under **Manage** navigate to **Certificates & Secrets**, select **Federated credentials** and click on **Add credential**.  
![federated credentials](https://github.com/user-attachments/assets/182440fa-68b0-418c-82c6-d019a39f5139)

GitHub is a recognized 3rd party by Azure (both owned by Microsoft) and is allowed to retrieve access tokens and perform actions on behalf of the App Registration inside Azure limited to the role assignments. The environment deployment flow is configured, multiple credentials can be configured for the same App Registration allowing it to be reused across multiple environments.

Once the form has been filled with all required fields, click **Add**.  
![add federated credential](https://github.com/user-attachments/assets/cad6db1d-92b1-46b7-bea3-09dbc8b5e9a0)

Go to the **Overview** of the App Registration and copy the **Display name**. Copy the Application ID and Tenant ID as well, this will be configured in GitHub as well.  
![copy app registration display name](https://github.com/user-attachments/assets/0e34f475-eda3-4b54-95c8-0c2b66e86610)

Go to **Subscriptions**, select the one where deployments will be made, navigate to **Access Control (IAM)** and click on **Add** then **Add role assignment**.  
![add role assignment](https://github.com/user-attachments/assets/95a6caf4-928d-4a4c-98a0-16b86b51d6f3)

Navigate to **Privileged roles**, then select **Owner** and click **Next**. The service principal needs to be able to both create resources (including resource groups) as well as assign roles to the system assigned managed identity.  
![select owner role](https://github.com/user-attachments/assets/100156f5-6fb0-4ed3-947f-76df334186b9)

Click on **Select members**, then search for the App Registration display name, select it and then click on **Select**.  
![select app registration](https://github.com/user-attachments/assets/8028d9c2-f15f-448f-9431-f908a805f2a8)

The Owner role is a highly privileged role which can perform role assignments to any other object (user, groups, itself), the roles it is allowed to assign should be limited to the ones that are required by the managed identity. Click on **Select roles and principals**.  
![restrict role assignments to the service principal](https://github.com/user-attachments/assets/8ad5c747-bfcc-45ee-b18d-42769452c1fa)

Under **Constrain roles** click on **Configure**, filter the roles by "storage data contributor" and select the ones related to the Storage Account, any other roles that the managed identity requires should be selected as well.  
![select constrained roles](https://github.com/user-attachments/assets/2db691b3-a910-4107-bc8c-20cb25906ea3)

Once configured, click on the **Save** buttons. The service principal will not be able to assign other roles than the specified ones.  
![confirm constrained roles](https://github.com/user-attachments/assets/158fc2d5-8b8c-4c93-8243-24f29e3e9daa)

Click on **Review + assign**. With that the Azure manual configuration is complete, everything else is handled through Azure Bicep (ARM) deployments.  
![review and assign role assignment](https://github.com/user-attachments/assets/30e46229-87bc-4e5e-ac18-6c88d08eb45e)




---
---

* Setup Personal Access Token to deploy sites
* Setup project, these maps to an account and the project slug maps to the account ID
* Setup individual sites for each environment + DNS configuration, also get the site ID (guid) for environment config (vars & post process scripts)
  * https://open-api.netlify.com/
  * Ensure environment variable: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#environment-variables
  * Ensure post-process script: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#snippets
  * [Zip] Deploy site: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#zip-file-method

TODO: Add screen captures.

#### Configuring Azure Service Principal

* Configure a Service Principal for deploying from GitHub Actions using Federated Credentials with environment setting  
  TODO: add screen captures

  * https://github.com/Azure/login?tab=readme-ov-file#login-with-openid-connect-oidc-recommended
  * https://learn.microsoft.com/en-gb/entra/workload-id/workload-identity-federation-create-trust?pivots=identity-wif-apps-methods-azp#github-actions
  * Go to Entra ID
    * Go to App Registrations
    * Add an App Registration
    * Under Certificates & Secrets go to Federated Credentials
    * Add a credential for each GitHub Environment (the App Registration/Service Principal can be reused across environments)
    * Selected the desired subscription
    * Go to Access Control (IAM)
    * Add an Owner Role Assignment for the above mentioned App Registration + limit role assignment to service principal and specific storage roles

  * Configure a Netlify Project (app) with related DNS configuration  
    TODO: add screen captures

  * Add a .bicepparam file for the environment providing all of the required parameters  
    TODO: add code snippets as to how this can be done, or screen captures

  * Configure all of these in GitHub
    ![GitHub Configuration](https://github.com/user-attachments/assets/598801a9-d73a-4a43-8228-6d3c994619d8)


### Automated Steps

* Provisioning and updating Azure Resources using Bicep templates
* Update Netlify app environment variables
* Ensuring post-processing scripts are added
  ![Netlify Post-Process Scripts](https://github.com/user-attachments/assets/4be0e767-af7b-48aa-b368-2baa8e564ec2)

  These would be provided as separate files under `.infrastructure/Netlify`, the file name itself will be the script name in Netlify

  Environment variables are added using the rest API, probably only the HintKeep API URL

## Diagrams

TODO: detail deployment flows development and release with zero-downtime deployments using deployment slots and branch deployments.

![HintKeep Development Environment Deployment Flow](https://github.com/user-attachments/assets/8d2f6d56-fd5c-411e-9068-86103d708d59)