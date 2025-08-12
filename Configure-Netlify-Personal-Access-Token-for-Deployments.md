Netlify Personal Access Tokens are using in autoamted deployments through GitHub Actions.

**Click** on the **account profile picture** (bottom left), click on **user settings**.  
![user settings navigation](https://github.com/user-attachments/assets/2ba9fba5-0be9-4aff-87e9-91a44004fbea)

Select **Applications** and click on **new access token**.  
![user application settings](https://github.com/user-attachments/assets/a20a6eee-5a67-4f6d-b368-58d2a13e568e)

Fill the details and generate the token, these should be periodically rotated and even though one has access to the entire account, it is best to have one token per environment for traceability and increased security.  
![generate personal access token](https://github.com/user-attachments/assets/3eac42e0-40eb-4cd6-a1b6-9f5a71ebeed3)

Copy the resulting token, this will be configured later on in GitHub.  
![generated access token](https://github.com/user-attachments/assets/448b7d4e-2d24-4b2b-a646-098388b99415)