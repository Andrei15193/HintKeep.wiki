## Environment Overview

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