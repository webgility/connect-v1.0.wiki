Whenever any error occurs in response to an API call, the response contains details of [HTTP error code](https://github.com/webgility/connect-v1.0/wiki/HTTP-Status-Codes) as well as Internal error code. 

**Error Format**
---------------------
In case any error occurs in API call, the API response would be in below format:

<br\>HTTP 1.1/ {HTTP error code}
<br\>{"status" : "{HTTP error code}", "message":"{Error message}","code": {Internal error code}, "more info": "{URL to Documentation of Internal Error Code}"

For e.g. If there is a validation error and 'Customer Id' could not be found then the API response would be as follows:
<br\>HTTP 1.1/ 401
<br\>{"status" : "401", "message":"CustomerId not found","code": 10013, "more 
info": "https://github.com/webgility/connect-v1.0/wiki/error-codes#10010"}

The details of all the possible Internal Error Codes is as given below.

#### 10010
**Message** <br/> No Account found.
<br/><br/> **Possible causes** 
<br/> test cause
<br/><br/> **Possible solutions**
<br/> If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10011
**Message** <br/> AccountId not found.


## 10012
**Message** <br/> No Customer found.


## 10013
**Message** <br/> CustomerId not found.


## 10014
**Message** <br/> Invalid request. Please check request data and try again.


## 10015
**Message** <br/> Posting more than one customer is not yet supported.

## 10016
**Message** <br/> CustomerId field can not be empty.

## 10017
**Message** <br/> Invalid CustomerId.

## 10018
**Message** <br/> FirstName or LastName field can not be empty. 

## 10019
**Message** <br/> CompanyName field can not be empty.

## 10020
**Message** <br/> No Invoice found.

## 10021
**Message** <br/> InvoiceId not found.

## 10022
**Message** <br/> No Item found.

## 10023
**Message** <br/> ItemId not found.

## 10024
**Message** <br/> No ManualJournal found.

## 10025
**Message** <br/> ManualJournalId not found.

## 10026
**Message** <br/> Posting more than one ManualJournal is not yet supported.

## 10027
**Message** <br/> ManualJournalId can not be empty.

## 10028
**Message** <br/> Description can not be empty.

## 10029
**Message** <br/> JournalDate can not be empty.

## 10030
**Message** <br/> Invalid date format. Supported date format is 'yyyy-MM-ddTHH:mm:ssZ'.

## 10031
**Message** <br/> JournalLines can not be empty.

## 10032
**Message** <br/> Atleast two JournalLines are required.

## 10033
**Message** <br/> Invalid ManualJournalId. ManualJournalId should be a valid number for QuickBooks Online.

## 10034
**Message** <br/> Invalid ManualJournalId. ManualJournalId should always be 36 charater long for Xero.

## 10035
**Message** <br/> Invalid Journal LineAmountTypes. This must be either 'EXCLUSIVE', 'INCLUSIVE' or 'NOTAX'.

## 10036
**Message** <br/> LineAmount can not be empty.

## 10037
**Message** <br/> AccountCode can not be empty.

## 10038
**Message** <br/> Invalid request. Amount on debits not equal to credits. Please balance your debits and credits.

## 10039
**Message** <br/> Updating more than one customer is not yet supported.

## 10040
**Message** <br/> No Sales Transaction found.

## 10041
**Message** <br/> No Vendor found.

## 10042
**Message** <br/> VendorId not found.

## 10043
**Message** <br/> OrderId field cannot be empty.

## 10044
**Message** <br/> OrderDate field invalid or empty. Valid date format YYYY-MM-DD.

## 10045
**Message** <br/> TotalAmount field cannot be empty.

## 10046
**Message** <br/> Details for Customer is mandatory.

## 10047
**Message** <br/> Details for OrderItems is mandatory.

## 10048
**Message** <br/> Customer{FirstName} cannot be empty.

## 10049
**Message** <br/> Customer{LastName} cannot be empty.

## 10050
**Message** <br/> OrderItems{SKU} cannot be empty.

## 10051
**Message** <br/> OrderItems{Name} cannot be empty.

## 10052
**Message** <br/> OrderItems{UnitPrice} cannot be empty.

## 10053
**Message** <br/> OrderItems{Quantity} cannot be empty.

## 10054
**Message** <br/> OrderItems{Taxable} cannot be empty.

## 10055
**Message** <br/> Invalid Query format.

## 10056
**Message** <br/> Querying by {0} field is not supported.

## 10057
**Message** <br/> Sorting by {0} field is not supported.

## 10058
**Message** <br/> Limit value {0} is not supported. Limit value allowed between 1 to 100.

## 10059
**Message** <br/> You must enable shipping in your QuickBooks Online Company Preferences to post shipping charges.

## 10060
**Message** <br/> The email address field in this order is blank, where as you have selected 'YES' for 'To be emailed' in QuickBooks Sync Settings. To post this order change the setting to 'NO'.

## 10062
**Message** <br/>Your Xero Sync Settings are not properly configured. Re-connect to your Xero organization and configure the Xero Sync settings again.

## 10063
**Message** <br/> Your QuickBooks Sync Settings are not properly configured. Re-connect to your QuickBooks company file and configure the QB Sync settings again.

## 10064
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.

## 10065
**Message** <br/> You have reached the maximum limit for creating Approved Invoices in your Xero account. Please upgrade your Xero pricing plan.

## 10066
**Message** <br/> The access token has not been authorized or has been revoked by the user. Re-connect to your Xero organization and then try again.

## 10067
**Message** <br/> The transaction date cannot be before the period lock date. Please go to your Xero Organization settings and change the period lock date. For more details, refer http://help.xero.com/#Settings_LockDate

## 10068
**Message** <br/> Item not found in Xero Organization. Refresh Xero Sync Settings and try again to post the order.

## 10069
**Message** <br/> This Invoice # is already created in Xero. To post this order, you can change the option under 'Invoice # in Xero should be assigned by' to Xero sync settings.

## 10070
**Message** <br/> An error occurred in Xero as character limit for one or more order fields exceeded. Update the order data on store and then click Refresh button in Errors tab to sync again or contact Webgility Support team at developersupport@webgility.com.

## 10071
**Message** <br/> Unable to process. Please try again or contact Support: developersupport@webgility.com or (877) 753-5373

## 10072
**Message** <br/> {0} Please contact Support: developersupport@webgility.com or (877) 753-5373

## 10073
**Message** <br/> A customer already exists in Accounting system with same CustomerName. Please use a different CustomerName

## 10074
**Message** <br/> Customer not found for CustomerId

## 10075
**Message** <br/> Your Xero Organization seems to be disconnected. Re-connect your Xero Organization and then try again.
 
## 10076
**Message** <br/> Order already posted to {0}.

## 10077
**Message** <br/> Error while creating new customer: QB Sync failed. The order can not be posted to QuickBooks as the Customer billing name is sent empty. You can either edit the Customer billing name in store or change your QB Sync settings for creating new customers.

## 10078
**Message** <br/> Error while creating new contact: Xero Sync failed. The order can not be posted to Xero as the Customer billing name is sent empty. You can either edit the Customer billing name in store or change your Xero Sync settings for creating new contacts.

## 10079
**Message** <br/> Unable to create item because of invalid char (:)

## 10080
**Message** <br/> Order rejected because item(s) {0} was not found in QuickBooks.

## 10081
**Message** <br/> Value of {0} field is invalid.

## 10990
**Message** <br/> Message is displayed same as received from Accounting System.

## 20061
**Message** <br/> Unable to find your Connect Cloud account. Please contact Support: developersupport@webgility.com or (877) 753-5373