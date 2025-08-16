## Environment Overview

TODO: separate this into multiple pages, it's getting heavy.

HintKeep is an app deployed in the cloud using two platforms, Netlify for the frontend and DNS configuration, and Azure for the backend and storage.

**Used Services and Features**

* Netlify
  * Account
    * Team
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

![architecture overview](DevOps/architecture-overview.png)

## Setup and Configuration

### Prerequisites

* Azure Account: [Microsoft Azure | Create Your Azure Free Account Or Pay As You Go](https://azure.microsoft.com/pricing/purchase-options/azure-account)
* Netlify Account: [Netlify | Sign up to deploy your project](https://app.netlify.com/signup)
  * A custom domain configured with Netlify DNS: [Netlify | Set up Netlify DNS](https://docs.netlify.com/manage/domains/set-up-netlify-dns/)
* GutHub Account [GitHub | Sign up for GitHub](https://github.com/signup)

### Manual Steps

#### Configure Netlify

* [Configure Netlify Personal Access Token for Deployments](Configure-Netlify-Personal-Access-Token-for-Deployments)
* [Configure Netlify Project](Configure-Netlify-Project)

#### Configure Azure

* [Configure Azure Service Principal for Deployments](Configure-Azure-Service-Principal-for-Deployments)


#### Configure GitHub

* Create & Configure Environments

* Configure all of these in GitHub
  ![GitHub Configuration](https://github.com/user-attachments/assets/598801a9-d73a-4a43-8228-6d3c994619d8)

---
---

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

### Dotnet Build

`dotnet test --configuration Debug`

`dotnet publish --configuration Release`

### Webpack Build

`npm run test`

`npm run build:release` -> `webpack --mode Production`

### Deployment

Bottom-up deployment for zero-downtime. 1st data-layer, 2nd backend and 3rd frontend deployment.

Staged deployment
1. Bicep deployment (create & configure resources)
2. Functions app deployment (publish application)
3. Netlify configuration (ensure environment variables & sync post-process scripts)
4. Netlify deployment (publish application)

#### Azure Deployment

* https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview


#### Netlify Deployment

* https://open-api.netlify.com/
* Ensure environment variable: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#environment-variables
* Ensure post-process script: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#snippets
* [Zip] Deploy site: https://docs.netlify.com/api-and-cli-guides/api-guides/get-started-with-api/#zip-file-method