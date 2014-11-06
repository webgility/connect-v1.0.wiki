Sample code for integration with Webgility Connect API is available in GitHub.

## .Net
### For implementation of User Registration workflow


```.net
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

### For implementation of GET [API Name]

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

## Java
### For implementation of User Registration workflow

### For implementation of GET [API Name]

## PHP
### For implementation of API Client

### For implementation of GET Token

### For implementation of GET [API Name]

<?php
session_start();
set_time_limit(0);
require('oAuth.config.php');
$config = new WgOAuthconfig();
$apiname = $_REQUEST['apiname'];
$url = $config::CONNECT_API_GETDATA_URL.$_REQUEST['apiname'];
if($_REQUEST['apiname']=='Orders')
{
  echo $server_output = callApi($url,$_REQUEST,'POST');
}else
{
  echo $server_output = callApi($url,array(),'GET');
}
die();

function callApi($url,$parameters,$type='GET')
  {
      $ch = curl_init();
      $data = http_build_query($parameters);
      $wcPac = $_SESSION['access_token'];     
      if($type=='GET')
      {
curl_setopt($ch, CURLOPT_URL,$url);
          curl_setopt($ch, CURLOPT_HTTPGET, TRUE);
      }else
      {
          curl_setopt($ch, CURLOPT_URL,$url);
          curl_setopt($ch, CURLOPT_POST, TRUE);
          curl_setopt($ch, CURLOPT_POSTFIELDS,$data );
      }
      curl_setopt($ch, CURLOPT_HTTPHEADER,  array('content-length:'.strlen($data), 'Authorization:Bearer '.$wcPac));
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
?>
