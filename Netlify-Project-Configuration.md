Each HintKeep environment has a Netlify Project (site) of its own. Branch deploys require a repository to be linked which includes automated builds and deployments. This makes deployments more complicated and have less control over the flow over when and what is deployed.

1. Navigate to the associated team of the Netlify account, click on **Add new project** and then select **deploy manually**, all used features are covered by the free tier.  
![team details](Netlify-Project-Configuration/team-details.png)

2. Select or drag and drop a folder containing an `index.html` file.  
![upload index.html](Netlify-Project-Configuration/upload-index-html.png)

3. Go to **Project configuration** and click on **Change project name**.  
![project configuration](Netlify-Project-Configuration/project-configuration.png)

4. Enter the new name, prefix it with hintkeep to provide a namespace for it. Copy the project ID (site ID), this will be configured in GitHub later on.  
![change project name](Netlify-Project-Configuration/change-project-name.png)

5. Navigate to **Domain management**, click on **Add a domain** and select **add a domain you already own**.  
![project domain management](Netlify-Project-Configuration/project-domain-management.png)

6. Fill the form, verify and then add the subdomain.  
![add project custom domain](Netlify-Project-Configuration/add-project-custom-domain.png)

7. Under HTTPS click on force HTTPS, a certificate will be acquired and rotated using [Let's Encrypt](https://letsencrypt.org/).  
![force HTTPS](Netlify-Project-Configuration/force-https.png)

This is all the required manual configuration on Netlify, everything else such as environment variables and post-process scripts is handled through the deployment pipeline automatically.