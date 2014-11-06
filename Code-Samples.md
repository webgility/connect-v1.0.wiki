Sample code for integration with Webgility Connect API is available in GitHub.

## .Net
### For implementation of User Registration workflow


```php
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

## Java
### For implementation of User Registration workflow

### For implementation of GET [API Name]

## PHP
### For implementation of API Client

### For implementation of GET Token

### For implementation of GET [API Name]