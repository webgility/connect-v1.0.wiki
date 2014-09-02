Follow these steps to build an integration with accounting using Webgility Connect Platform.

### 1. CREATE A DEVELOPER ACCOUNT

### 2. ADD AN APPLICATION
Provide the App name, App URL and App callback URL. 

Select the APIs you’ll be using in your app. An App key and secret is generated for your application. These are used to identify and authenticate your app against the platform.

_**Note:**_ If you’re building your app on [http://localhost](http://localhost) , we suggest creating a virtual host entry (like [http://sampleappname.localhost](http://sampleappname.localhost) ) so your App URL is unique.

### 3. BUILD YOUR APP

**a) User Registration and get the end-user’s Access Token:** Register end users on Connect platform using POST method of AppUsers API and sending the App Key, App Secret and end-user’s Email ID as request parameters (<a href="https://developer.webgility.com/Content/Images/Partner_Sandbox/workflow1large.png#new_window" target="_blank">Check the workflow here</a>). The end-user’s Access Token would be returned as API response. You must persist this Access Token for all future platform interactions for the user.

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

**b) Connect to Accounting: place this link anywhere in your App to enable the end user to connect to their accounting system:**
https://connect.webgility.com/login/ConnectToaccounting?AccessToken= [User’s Access Token]

When the user clicks this link, the accounting connection workflow should be initiated in a popup window (<a href="https://developer.webgility.com/Content/Images/Partner_Sandbox/workflow1large.png#new_window" target="_blank">Check the workflow here</a>). The user will login to their accounting system, grant access to the platform and configure their sync settings.

After completion of the accounting connection workflow, the platform will return to your callback URL with the message 
`AccountingSystem=QBO&Nextstep=Readytosync`.

**c) Write your accounting integration code:**
Refer to API documentation and begin writing code to implement the API calls relevant to your application. Use the API Test tool to see capabilities of each end-point.

You can use GET method of Init API to know the configuration status of an end-user. See API documentation for details.

See sample code for GET _`[API Name]`_:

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
> ``` php
> <?php
> session_start();
> set_time_limit(0);
> require('oAuth.config.php');
> $config = new WgOAuthconfig();
> $apiname = $_REQUEST['apiname'];
> $url = $config::CONNECT_API_GETDATA_URL.$_REQUEST['apiname'];
> if($_REQUEST['apiname']=='Orders')
> {
> 	echo $server_output = callApi($url,$_REQUEST,'POST');
> }else
> {
> 	echo $server_output = callApi($url,array(),'GET');
> }
> die();

> function callApi($url,$parameters,$type='GET')
> 	{
> 		$ch = curl_init();
> 		$data = http_build_query($parameters);
> 		$wcPac = $_SESSION['access_token'];		
> 		if($type=='GET')
> 		{
> curl_setopt($ch, CURLOPT_URL,$url);
> 			curl_setopt($ch, CURLOPT_HTTPGET, TRUE);
> 		}else
> 		{
> 			curl_setopt($ch, CURLOPT_URL,$url);
> 			curl_setopt($ch, CURLOPT_POST, TRUE);
> 			curl_setopt($ch, CURLOPT_POSTFIELDS,$data );
> 		}
> 		curl_setopt($ch, CURLOPT_HTTPHEADER,  array('content-length:'.strlen($data), 'Authorization:Bearer '.$wcPac));
> 		curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
> 		curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
> 		curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
> 		$server_output = curl_exec ($ch);
> 		
> 		curl_close ($ch);
> 		
> 		if(isset($server_output) && strlen($server_output)>0)
> 		{
> 			return $server_output;
> 			exit();			
> 		}else
> 		{	
> 			return 'Error';
> 		}
> 	}
> ?>
> ```

**d) Config Widget: place this link anywhere in your App to enable the end user to change their accounting sync settings:**
https://connect.webgility.com/login/EditAccountingSyncSetting?AccessToken= [User’s Access Token]

**e) History Widget: place this link anywhere in your App to enable the end user to see a history of syncs performed:**
https://connect.webgility.com/login/AccountingSyncHistory?AccessToken= [User’s Access Token]

### 4. TEST 

### 5. GO LIVE : contact us to move your app to production

Other Useful links: