Follow these steps to build an integration with accounting using Webgility Connect Platform.

### 1. CREATE A DEVELOPER ACCOUNT

### 2. ADD AN APPLICATION
Provide the App name and App URL. 

Select the APIs you’ll be using in your app. An App key and secret is generated for your application. These are used to identify and authenticate your app against the platform.

_**Note:**_ If you’re building your app on [http://localhost](http://localhost) , we suggest creating a virtual host entry (like [http://sampleappname.localhost](http://sampleappname.localhost) ) so your App URL is unique.

### 3. BUILD YOUR APP

**a) User Registration and get the end-user’s Access Token:** Register end users on Connect platform using POST method of AppUsers API and sending the App Key, App Secret and end-user’s Email ID as request parameters (<a href="https://developer.webgility.com/Content/Images/Partner_Sandbox/workflow1large.png#new_window" target="_blank">Check the workflow here</a>). The end-user’s Access Token would be returned as API response. You must persist this Access Token for all future platform interactions for the user.

[Click here](https://github.com/webgility/connect-v1.0/wiki/code-samples) to see the sample code for implementing the User Registration workflow.


**b) Connect to Accounting: place this link anywhere in your App to enable the end user to connect to their accounting system:**
https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

When the user clicks this link, the accounting connection workflow should be initiated in a popup window (<a href="https://developer.webgility.com/Content/Images/Partner_Sandbox/workflow1large.png#new_window" target="_blank">Check the workflow here</a>). The user will login to their accounting system, grant access to the platform and configure their sync settings.

After completion of the accounting connection workflow, the platform will return to your callback URL with the message 
`AccountingSystem=QBO&Nextstep=Readytosync`.


**c) Write your accounting integration code:**
Refer to API documentation and begin writing code to implement the API calls relevant to your application. Use the API Test tool to see capabilities of each end-point.

You can use GET method of Init API to know the configuration status of an end-user. See API documentation for details.

[Click here](https://github.com/webgility/connect-v1.0/wiki/code-samples) to see the sample code for GET _`[API Name]`_.


**d) Config Widget: place this link anywhere in your App to enable the end user to change their accounting sync settings:**
https://connect.webgility.com/order/EditAccountingSyncSettings?AccessToken= [User’s Access Token]


**e) History Widget: place this link anywhere in your App to enable the end user to see a history of syncs performed:**
https://connect.webgility.com/order/AccountingSyncHistory?AccessToken= [User’s Access Token]


### 4. TEST 

### 5. GO LIVE : contact us to move your app to production