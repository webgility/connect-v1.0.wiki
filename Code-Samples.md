Sample code for integration with Webgility Connect API is available in GitHub.

## C# 
**For implementation of User Registration workflow**

```c#

{
  string result = String.Empty;
  //API end point is base url for eg: https://api.connect.webgility.com/v1/
  //AppUsers is name of API
  //client_id is consumer key for application
  //client_secret is consumer secret for application
  var apiendpoint = ApiEndpoint + "AppUsers?client_id=" + Url.Encode(clientId) + "&client_secret=" + Url.Encode(clientSecret) + "&userEmail=" + Url.Encode(UserEmail);
             
  //Creating httpClient and send request to API
  using (HttpClient httpClient = new HttpClient())
   {
    //getting API Response
    var apiResponse = httpClient.PostAsync(apiendpoint,null).Result;
 
    httpClient.DefaultRequestHeaders.Accept.Add(  new MediaTypeWithQualityHeaderValue("application/json"));
    //check if API Response is true
    if (apiResponse.IsSuccessStatusCode)
      {
       result = apiResponse.Content.ReadAsStringAsync().Result;                                                                                    	
       //converting response to class object
       var response = JsonConvert.DeserializeObject<UserResponseDTO> (result);
       if (!string.IsNullOrEmpty(response.User.AccesToken))
         {
          //store accessToken to future use
          Session["accessToken"] = response.User.AccesToken;
          ViewBag.msg = response.User.message;
          }
       else {
          ViewBag.msg = response.User.message;
          return View("Index");
          }
       return View("Account");
 
      }
   else
      {
       if (apiResponse.StatusCode == System.Net.HttpStatusCode.NotFound)
          {
           return Json("API not" + "found");
           }
           return Json(apiResponse.ToString());
            }
          }
        }
```

**For implementation of GET [API Name]**

```c#
{
// Get API Response
public JsonResult GetData(string apiname)
          {
              string  token = Session["accessToken"].ToString();
              string result = String.Empty;
              var apiendpoint = ApiEndpoint + apiname;

              ServicePointManager.ServerCertificateValidationCallback = delegate(object s, X509Certificate certificate, X509Chain chain, SslPolicyErrors sslPolicyErrors)
                { 
return true; 
};

              using (HttpClient httpClient = new HttpClient())
              {
  // Provide Access token as "Authorization Bearer" in request header
                httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
                var apiResponse = httpClient.GetAsync(apiendpoint).Result;

               if (apiResponse.IsSuccessStatusCode)
                {
                  result = apiResponse.Content.ReadAsStringAsync().Result;
return Json(result, JsonRequestBehavior.AllowGet);
                }
                else
                {
                  if (apiResponse.StatusCode == System.Net.HttpStatusCode.NotFound)
                      {
                      return Json("No " + apiname + " found");
                      }
return Json(apiResponse.ToString());
                }
            }
        }
 }
```

## Java
**For implementation of User Registration workflow**

```java

<% @ page language="java" import="java.util.*" %>
<% @ page language="java" import="org.scribe.builder.*" %>
<% @ page language="java" import="org.scribe.builder.api.*" %>
<% @ page language="java" import="org.scribe.model.*" %>
<% @ page language="java" import="org.scribe.oauth.*" %>
<% @ page language="java" import="java.net.*" %>
<% @ page language="java" import="java.io.*" %>
<%
URL url;
HttpURLConnection connection = null;  

try 
{
//initialize the essential parameter 
     String apiKey = "AMPiCpvp%2bKo6JddBTNv3SgT5qc8OOh%2f1f7GFOOFvRpYTQ8I9%2bo66D1At578DEmwfJ%2f%2bhdSZLr7ue1IY7tmD4sg%3d%3d";
     String apiSecret = "HmXwdIlDwugAVnhXbstq3ql2L643mW2xW43CInZZJgU=";
     String email = "cpsingh+test@webgility.com";

//create the url 
  url = new URL("https://developer.webgility.com/api/v1/AppUsers");

//creating the post data
  String data = "{\"appKey\":\"" + apiKey + "\",\"appSecret\":\"" + apiSecret + "\",\"userEmail\":\"" + email + "\"}";

//opening the url connection by using POST method
  connection = (HttpURLConnection)url.openConnection();
  connection.setRequestMethod("POST");
  connection.setRequestProperty("Accept-Charset", "UTF-8");

//setting the content type to be json
  connection.setRequestProperty("Content-Type","application/json");

//setting the length			
  connection.setRequestProperty("Content-Length", "" + Integer.toString(data.getBytes().length));
  connection.setUseCaches (false);
  connection.setDoInput(true);
  connection.setDoOutput(true);

//posting data on the request
  DataOutputStream wr = new DataOutputStream (connection.getOutputStream ());
  wr.writeBytes (data);
  wr.flush ();

//closing the output stream
  wr.close ();

//getting the response code and message
  int code = connection.getResponseCode();
  String message = connection.getResponseMessage();

//Get Response	
  InputStream is = connection.getInputStream();
  BufferedReader rd = new BufferedReader(new InputStreamReader(is));
  String line;

//creating the response in StringBuffer
  StringBuffer responseStr = new StringBuffer(); 
  while((line = rd.readLine()) != null) 
    {
    responseStr.append(line);
    responseStr.append('\r');
    }
  rd.close();
//writing the response on browser
  out.println(responseStr.toString());
} 

catch (Exception e) 
 {
  e.printStackTrace();
  } 

finally 
 {
   if(connection != null) 
   {
    connection.disconnect(); 
   }
}   
%>
```

**For implementation of GET [API Name]**

```java

<%@ page language="java" import="java.util.*" %>
<%@ page language="java" import="org.scribe.builder.*" %>
<%@ page language="java" import="org.scribe.builder.api.*" %>
<%@ page language="java" import="org.scribe.model.*" %>
<%@ page language="java" import="org.scribe.oauth.*" %>
<%@ page language="java" import="java.net.*" %>
<%@ page language="java" import="java.io.*" %>
<%
URL url;
HttpURLConnection connection = null;  
try 
{
//initialize the essential parameter 
  String Token = "Hp5YU1410272406PzEGHUDUsr";

//create the url 
  url = new URL("https://developer.webgility.com/api/v1/AppUserAccountingConnection");

//opening the url connection using GET method
  connection = (HttpURLConnection)url.openConnection();
  connection.setRequestMethod("GET");
  connection.setRequestProperty("Authorization", "Bearer " + Token);

//getting the response code and message
  int code = connection.getResponseCode();
  String message = connection.getResponseMessage();

//Get Response	
  InputStream is = connection.getInputStream();
  BufferedReader rd = new BufferedReader(new InputStreamReader(is));
  String line;
//creating the response in StringBuffer
   StringBuffer responseStr = new StringBuffer(); 
   while((line = rd.readLine()) != null) 
   {
     responseStr.append(line);
     responseStr.append('\r');
   }
   rd.close();

//writing the response on browser
  out.println(responseStr.toString());
} 

catch (Exception e) 
{
  e.printStackTrace();
 } 
 
finally 
{
   if(connection != null) 
   {
     connection.disconnect(); 
   }
 }
%>
```
## PHP
**For implementation of API Client**

```php
<?php
class Client
{
	public function callApi($url,$data='',$type='GET',$access_token)
	{
		$ch = curl_init();
		if($type=='GET')
		{
			curl_setopt($ch, CURLOPT_URL,trim($url));
			curl_setopt($ch, CURLOPT_HTTPGET, TRUE);
		}else
		{
			curl_setopt($ch, CURLOPT_URL,trim($url));
			curl_setopt($ch, CURLOPT_POST, TRUE);
			curl_setopt($ch, CURLOPT_POSTFIELDS,$data );
		}
		curl_setopt($ch, CURLOPT_HTTPHEADER,  array(
													'content-length:'.strlen($data),
													'content-type: application/json',													
													'Authorization:Bearer '.$access_token	
													));
		curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
		curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
		
		curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
		
		$server_output = curl_exec ($ch);
		curl_close ($ch);
		
		if(isset($server_output) && strlen($server_output)>0)
		{
			return $server_output;
			exit();			
		}else
		{
				
			return 'Error';
		}
	}
	
	public function callApiuser($url,$data,$type='GET')
	{

		$ch = curl_init();
		
		$postData = '';
		
		$postData = json_encode($data);
		
		//echo $url.'?'.$postData;
		//die();
		curl_setopt($ch, CURLOPT_URL,trim($url).'?'.$postData);
		curl_setopt($ch, CURLOPT_POST, TRUE);
		curl_setopt($ch, CURLOPT_POSTFIELDS,$postData );
			
		
		curl_setopt($ch, CURLOPT_HTTPHEADER,  array(
													'content-length:'.strlen($postData),
													'content-type: application/json'													
														
													));
													
		curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
		curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
		
		curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
		$server_output = curl_exec ($ch);
		curl_close ($ch);
		
		if(isset($server_output) && strlen($server_output)>0)
		{
			return $server_output;
			exit();			
		}else
		{
				
			return 'Error';
		}
	}
}
```

**For implementation of GET Token**

```php

<?php 

	#Include the API client
	require_once('Client.php');
	
	#It’s the Consumer Key. Will be obtained from developer center.
	$appKey = 'xl8dQuGuOiZVlg5TsCJUXFM%2bD0xbaTj%2fOrP3mXNQBXgDPOMItUto2p%2bdJ1SxKgfv8ZzCwuOwW57oO%2b4hzhypXg%3d%3d';
	
	#It’s the app Secret. Will be obtained from developer center.
	$appSecret = 'GYW5Cs2TSqAmz1+2834QhVI1rdI/zobM3IL6ptD2xKo=';
	
	#Create object of API client.
	$client = new Client();
	
	
	#Prepare the post data to send in request.
	$postData = '';
	$data['appKey'] = $appKey;
	$data['appSecret'] = $appSecret;
	
	#Email to get token.
	$data['userEmail'] = 'example@example.com';
	
	#Make a request on API server to get token.
	$server_output = $client->callApiuser('https://api.connect.webgility.com/v1/AppUsers',$data,'POST');
	
	#Printi the out put.  
	echo $server_output;

?>
```


**For implementation of GET [API Name]**

```php

<?php 
	
	#Include the API client
	require_once('Client.php');
	
	#It’s the ACCESS TOKEN obtained from AppUsers METHOD.
	$access_token = 'feE411411373026PblVa6yhj4';
	
	#Create object of API client.
	$client = new Client();	
	
	#Make a request on API server to get AppUserAccountingConnection.
	echo ' <strong><br>#1 Method : AppUserAccountingConnection</strong> </br>';
	echo $server_output = $client->callApi('https://api.connect.webgility.com/v1/AppUserAccountingConnection','','GET',$access_token);
	
	#Make a request on API server to get Accounts.
	echo ' <strong><br>#2 Method : Accounts </strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/Accounts','','GET',$access_token);
	
	#Make a request on API server to get Customers.
	echo '<strong><br>#3 Method : Customers </strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/Customers','','GET',$access_token);
	
	#Make a request on API server to get Vendors.
	echo ' <strong><br>#4 Method : Vendors </strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/Vendors','','GET',$access_token);
	
	#Make a request on API server to get Invoices.
	echo '<strong><br>#5 Method : Invoices </strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/Invoices','','GET',$access_token);
	
	#Make a request on API server to get ManualJournals.
	echo ' <strong><br>#6 Method : ManualJournals</strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/ManualJournals','','GET',$access_token);
	
	#Make a request on API server to get Items.
	echo ' <strong><br>#7 Method : Items </strong>';
	echo $server_output = $client->callApi('https://developer.webgility.com/api/v1/Items','','GET',$access_token);
	
?>
```