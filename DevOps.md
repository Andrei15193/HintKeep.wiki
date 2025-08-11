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
* GutHub Account [GitHub | Sign up for GitHub](https://github.com/signup)

### Manual Steps

#### Configure Netlify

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