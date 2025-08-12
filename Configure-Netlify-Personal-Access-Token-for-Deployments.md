Netlify Personal Access Tokens are using in autoamted deployments through GitHub Actions.

1. **Click** on the **account profile picture** (bottom left), click on **user settings**.  
![navigate to user settings](Configure-Netlify-Personal-Access-Token-for-Deployments/navigate-to-user-settings.png)

2. Select **Applications** and click on **new access token**.  
![navigate to applications authentication](Configure-Netlify-Personal-Access-Token-for-Deployments/navigate-to-applications-authentication.png)

3. Fill the details and generate the token, these should be periodically rotated and even though one has access to the entire account, it is best to have one token per environment for traceability and increased security.  
![create personal access token form](Configure-Netlify-Personal-Access-Token-for-Deployments/create-personal-access-token-form.png)

4. Copy the resulting token, this will be configured later on in GitHub.  
![create personal access token](Configure-Netlify-Personal-Access-Token-for-Deployments/create-personal-access-token.png)

Once the token has been generate it can only be copied while the result view is shown, afterwards it is permanently hidden.