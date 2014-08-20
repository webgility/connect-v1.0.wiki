# Getting Started
Follow these steps to build an integration with accounting using Webgility Connect Platform.

### 1. CREATE A DEVELOPER ACCOUNT

### 2. ADD AN APPLICATION
Provide the App name, App URL and App callback URL. 

Select the APIs you’ll be using in your app. An App key and secret is generated for your application. These are used to identify and authenticate your app against the platform.

Note: If you’re building your app on http://localhost, we suggest creating a virtual host entry (like http://sampleappname.localhost so your App URL is unique.

### 3. BUILD YOUR APP

**a) User Registration: register end users on the platform and get an end user Access Token:**
Use an OAuth client library to initiate the OAuth workflow for user registration. For this step, you will need the App key and secret. This workflow should be initiated in a popup window. The user will create an account on the platform and will authorize your App to act on its behalf. 

Here is sample code to implement the User Registration workflow:

**.Net Code Sample** 
> ``` cpp
> //For oAuth server handshake, these code samples use the DotnetopenAuth client library. You can grab the libary install package from:  http://www.nuget.org/packages/DotNetOpenAuth.OAuth2.Client)

> // Declare static end point URLs
> public readonly static string AUTHZ_ENDPOINT ="https://oAuthServer.webgility.com/OAuth";
> public readonly static string TOKEN_ENDPOINT = "https://oAuthServer.webgility.com/OAuth/Token";

> // Enter your App key and secrt
> private readonly string clientId = "App Key";
> private readonly string clientSecret = "App Secret";

> //Declare WebClient
> private readonly WebServerClient client;

> // Declare oAuth Server
> private static AuthorizationServerDescription authServer = new AuthorizationServerDescription()
>         {
>             TokenEndpoint = new Uri(TOKEN_ENDPOINT),
>             AuthorizationEndpoint = new Uri(AUTHZ_ENDPOINT),
>         };

> // Initiate oAuth process
>  public ActionResult Connect(string userName, string password)
>         {          
>                 client.RequestUserAuthorization(null, new Uri(Url.Action("ConnectCallback", "Home", null, Request.Url.Scheme)));
>            }
>             return View();
>         }
> ```

**PhP Code Sample**
> ``` cpp
> { }
> ```

**b) Implement callback page and get the user’s Access Token:**
At the end of the registration workflow in step (a), the platform will return the user’s Access Token to your callback URL. You must persist this Access Token for all future platform interactions for the user.

Here is sample code to implement the callback page:

**.Net Code Sample**
> ``` cpp
> // Handle callback response and process the Access token
> public ActionResult ConnectCallback()
>         {
>             try
>             {
> 	//Process Access Tokens 	
>                 var authorization = client.ProcessUserAuthorization();
>                 if (authorization != null)
>                 {
>                     string token = authorization.AccessToken;
> 	// Get Access token from the session
>                     Session["accessToken"] = token;
> 	// Add code here to persist the Access token in your App
>                 }
>             }
>             catch
>             {
>                 return View("Index");
>             }
>             return View("Account");
>         }
> ```

**PhP Code Sample**
> ``` cpp
> {}
> ``` 

**c) Connect to Accounting: place this link anywhere in your App to enable the end user to connect to their accounting system:**
https://connect.webgility.com/login/ConnectToaccounting?AccessToken=(user’s Access Token)

When the user clicks this link, the accounting connection workflow should be initiated in a popup window. The user will login to their accounting system, grant access to the platform and configure their sync settings.

After completion of the accounting connection workflow, the platform will return to your callback URL with the message 
AccountingSystem=QBO&Nextstep=Readytosync.

**d) Write your accounting integration code:**
Refer to API documentation and begin writing code to implement the API calls relevant to your application. Use the API Test tool to see capabilities of each end-point.

See sample code for GET Customers:

**.Net Code Sample**
> ``` cpp
> {
> // Get API Response
> public JsonResult GetData(string apiname)
>         	{
>             	string  token = Session["accessToken"].ToString();
>             	string result = String.Empty;
>             	var apiendpoint = ApiEndpoint + apiname;

>             	ServicePointManager.ServerCertificateValidationCallback = delegate(object s, X509Certificate certificate, X509Chain chain, SslPolicyErrors sslPolicyErrors)
>                 { 
> return true; 
> };

>             	using (HttpClient httpClient = new HttpClient())
>             	{
> 	// Provide Access token as "Authorization Bearer" in request header
>                 httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
>                 var apiResponse = httpClient.GetAsync(apiendpoint).Result;
>                 
>                if (apiResponse.IsSuccessStatusCode)
>                 {
>                  	result = apiResponse.Content.ReadAsStringAsync().Result;
> return Json(result, JsonRequestBehavior.AllowGet);
>                 }
>                 else
>                 {
>                  	if (apiResponse.StatusCode == System.Net.HttpStatusCode.NotFound)
>                     	{
>                    	return Json("No " + apiname + " found");
>                     	}
> return Json(apiResponse.ToString());
>                 }
>             }
>         }
>  }
> ```

**PhP Code Sample**
> ``` cpp
> { }
> ```

**e) Config Widget: place this link anywhere in your App to enable the end user to change their accounting sync settings:**
https://connect.webgility.com/login/EditAccountingSyncSetting?AccessToken=(user’s Access Token)

**f) History Widget: place this link anywhere in your App to enable the end user to see a history of syncs performed:**
https://connect.webgility.com/login/AccountingSyncHistory?AccessToken=(user’s Access Token)

### 4. TEST 

### 5. GO LIVE : contact us to move your app to production

Other Useful links: