Follow these steps to build an integration with accounting using Webgility Connect Platform.

### 1. CREATE A DEVELOPER ACCOUNT

### 2. ADD AN APPLICATION
* Go to My Apps > Add Application section and provide your App name and App URL.

* Select the APIs for which you’ll be using POST and/or PUT method in your Application. This would only be used to display appropriate Sync Settings options to your end-users while using the Application, and would not restrict you from using any of the APIs or methods.

* An App key and secret is generated for your application. These are used to identify and authenticate your app against the platform.

_**Note:**_ If you’re building your app on [http://localhost](http://localhost) , we suggest creating a virtual host entry (like [http://sampleappname.localhost](http://sampleappname.localhost)) so your App URL is unique.

### 3. BUILD YOUR APP

**a) User Registration and get the end-user’s Access Token:** 
<br\>Register end users on Connect platform using POST method of [[AppUsers API]] and sending the App Key, App Secret and end-user’s Email ID as request parameters ([Check the workflow here](https://github.com/webgility/connect-v1.0/wiki/Connect-Workflows)). The end-user’s Access Token would be returned as API response. You must persist this Access Token for all future platform interactions for the user.

[Click here](https://github.com/webgility/connect-v1.0/wiki/code-samples) for sample code to implement the User Registration workflow.


**b) Connect to Accounting:**
<br\>Place this link anywhere in your App to enable the end user to connect to their accounting system: https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

When the user clicks this link, the accounting connection workflow should be initiated in a popup window ([Check the workflow here](https://github.com/webgility/connect-v1.0/wiki/Connect-Workflows)). The user will login to their accounting system, grant access to the platform and configure their sync settings.

After completion of the accounting connection workflow, the platform will return to your callback URL with the message AccountingSystem=QBO&NextStep=ReadyToSync.

**c) Write your accounting integration code:**
<br\>Refer to [[API documentation]] and begin writing code to implement the API calls relevant to your application. Use the [API Test tool](https://developer.webgility.com/Tools) to see capabilities of each end-point.

You can use GET method of Init API to know the configuration status of an end-user. See API documentation for details.

[Click here](https://github.com/webgility/connect-v1.0/wiki/code-samples) to see the sample code for GET _`[API Name]`_.

You can use GET method of [[AppUserAccountingConnection API]] to know the configuration status of an end-user. [Click here](https://github.com/webgility/connect-v1.0/wiki/code-samples) for sample code of GET _`[API Name]`_.

**d) Config Widget:**
<br\>Place this link anywhere in your App to enable the end user to change their accounting sync settings: https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

**e) History Widget:**
<br\>Place this link anywhere in your App to enable the end user to see a history of syncs performed: https://connect.webgility.com/order/AccountingSyncHistory?AccessToken= [User’s Access Token]

### 4. TEST 

### 5. GO LIVE 
Go to My Apps > Application details page and click on ‘launch app’ button. You are now all set to go!