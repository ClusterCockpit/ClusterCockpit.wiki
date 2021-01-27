ClusterCockpit has two types of REST APIs: prefixed with ```api``` to be used by external entities outside the web frontend, and prefixed with ```web``` for usage from within the web frontend.
The authentication for the ```web``` API is managed by the form based user login PHP session.
For the ```api``` REST API you have to create so called API tokens that are passed in the HTML ```X-AUTH-TOKEN``` header to authenticate.
For security it is critical that you only use https on your web server!

The following steps are required to create a API token:
1. Go to Settings. Click Users below AccessControl. 
2. Create a user by clicking the + icon right of users in the sidebar. Assign the user only the ```ROLE_API``` authorisation. **Note:** You still have to provide a password here.
3. Now click on API keys under Access Control. You see a list of already created API keys. **Note:** You can only create one API token per user! Fo additional tokens you have to create additional ```ROLE_API``` users.
4. Click on the + icon besides API keys. Select a user and click the create button.
5. Now you should see your newly created API key in the list.

In case you want to renew a key just press the Renew button in the API key list.