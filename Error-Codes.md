Whenever any error occurs in response to an API call, the response contains details of [HTTP error code](https://github.com/webgility/connect-v1.0/wiki/HTTP-Status-Codes) as well as Internal error code. 

**Format**
<br\>In case any error occurs in API call, the API response would be in below format:
<br\>{"code": {Internal error code}, "message":"{Error message}", "moreInfo": "{URL to Documentation of Internal Error Code}"

For e.g. <br\>If there is a validation error and 'Customer Id' could not be found then the API response would be as follows:
<br\>{"code":"10013","message":"CustomerId not found.","moreInfo":"https://developer.webgility.com/documentation/errors/10013"}

The details of all the possible Internal Error Codes is as given below.

## 10010
**Message** <br/> No Account found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Account Id field
<br/><br/> **Possible solutions**
<br/> Check the Account Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10011
**Message** <br/> AccountId not found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Account Id
<br/><br/> **Possible solutions**
<br/> Check the Account Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10012
**Message** <br/> No Customer found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Customer Id or there is no Customer data in your Accounting System
<br/><br/> **Possible solutions**
<br/> Check the Customer Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10013
**Message** <br/> CustomerId not found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Customer Id
<br/><br/> **Possible solutions**
<br/> Check the Customer Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10014
**Message** <br/> Invalid request. Please check request data and try again.
<br/><br/> **Possible causes** 
<br/> You have provided invalid request data 
<br/><br/> **Possible solutions**
<br/> Check the format and values of request data. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10015
**Message** <br/> Posting more than one customer is not yet supported.
<br/><br/> **Possible causes** 
<br/> You have provided more than 1 Customer data while using POST Customers API
<br/><br/> **Possible solutions**
<br/> Limit the data to single customer and post customers one at a time. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10016
**Message** <br/> CustomerId field can not be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank CustomerId
<br/><br/> **Possible solutions**
<br/> Check the CustomerId field and send non-blank value. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10017
**Message** <br/> Invalid CustomerId.
<br/><br/> **Possible causes** 
<br/> <br/> You have provided an invalid Customer Id
<br/><br/> **Possible solutions**
<br/> Check the format and value in Customer Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10018
**Message** <br/> FirstName or LastName field can not be empty. 
<br/><br/> **Possible causes** 
<br/> You have provided blank Customer Name
<br/><br/> **Possible solutions**
<br/> Check the Customer Name field and send non-blank Firstname and/ or LastName. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10019
**Message** <br/> CompanyName field can not be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank CompanyName
<br/><br/> **Possible solutions**
<br/> Check the Company Name field and send non-blank value in it. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10020
**Message** <br/> No Invoice found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Invoice Id or there is no Invoice in your Accounting System
<br/><br/> **Possible solutions**
<br/> Check the Invoice details and the matching criteria. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10021
**Message** <br/> InvoiceId not found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Invoice Id
<br/><br/> **Possible solutions**
<br/> Check the Invoice Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10022
**Message** <br/> No Item found.
<br/><br/> **Possible causes** 
<br/>You have provided an invalid Item or there is no Item in your Accounting System or Offset value may be more than Limit 
<br/><br/> **Possible solutions**
<br/> Check the Item details and the matching criteria. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10023
**Message** <br/> ItemId not found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Item Id
<br/><br/> **Possible solutions**
<br/> Check the Item Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10024
**Message** <br/> No ManualJournal found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Manual Journal or there is no manual journal in your Accounting System
<br/><br/> **Possible solutions**
<br/> Check the Manual Journal details and the matching criteria. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10025
**Message** <br/> ManualJournalId not found.
<br/><br/> **Possible causes** 
<br/>You have provided an invalid Manual Journal Id
<br/><br/> **Possible solutions**
<br/> Check the Manual Journal Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!
<!---
## 10026
**Message** <br/> Posting more than one ManualJournal is not yet supported.

## 10027
**Message** <br/> ManualJournalId can not be empty.

## 10028
**Message** <br/> Description can not be empty.

## 10029
**Message** <br/> JournalDate can not be empty.
--->

## 10030
**Message** <br/> Invalid date format. Supported date format is 'yyyy-MM-ddTHH:mm:ssZ'.
<br/><br/> **Possible causes** 
<br/>You have provided a date field in invalid format
<br/><br/> **Possible solutions**
<br/> Enter all date fields in UTC format 'yyyy-MM-ddTHH:mm:ssZ'. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

<!---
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
--->
## 10039
**Message** <br/> Updating more than one customer is not yet supported.
<br/><br/> **Possible causes** 
<br/> You have provided more than 1 Customer data while using PUT Customers API
<br/><br/> **Possible solutions**
<br/> Limit the data to single customer and update customers one at a time. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10040
**Message** <br/> No Sales Transaction found.
<br/><br/> **Possible causes** 
<br/> You have provided invalid request data or there is no Sales transactions in your Accounting System
<br/><br/> **Possible solutions**
<br/> Check the format and values of request data. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10041
**Message** <br/> No Vendor found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Vendor Id or there is no Vendor data in your Accounting System 
<br/><br/> **Possible solutions**
<br/> Check the Vendor Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10042
**Message** <br/> VendorId not found.
<br/><br/> **Possible causes** 
<br/> You have provided an invalid Vendor Id
<br/><br/> **Possible solutions**
<br/> Check the Vendor Id field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10043
**Message** <br/> OrderId field cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank OrderId 
<br/><br/> **Possible solutions**
<br/> Check the OrderId field and send non-blank value. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10044
**Message** <br/> OrderDate field invalid or empty. Valid date format YYYY-MM-DD.
<br/><br/> **Possible causes** 
<br/> You have provided OrderDate field as blank or in invalid format
<br/><br/> **Possible solutions**
<br/> Check the OrderDate field and enter valid value in format YYYY-MM-DD. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10045
**Message** <br/> TotalAmount field cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank TotalAmount field while posting Order
<br/><br/> **Possible solutions**
<br/> Check the TotalAmount field and send non-blank value in it. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10046
**Message** <br/> Details for Customer is mandatory.
<br/><br/> **Possible causes** 
<br/> You have provided blank Customer details
<br/><br/> **Possible solutions**
<br/> Check the Customer field and send valid non-blank values in it. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10047
**Message** <br/> Details for OrderItems is mandatory.
<br/><br/> **Possible causes** 
<br/> You have provided blank Item details while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Customer field and send valid non-blank values in it. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10048
**Message** <br/> Customer{FirstName} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank FirstName field for Customer
<br/><br/> **Possible solutions**
<br/> Check the Customer data and send valid non-blank value in FirstName. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10049
**Message** <br/> Customer{LastName} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank LastName field for Customer
<br/><br/> **Possible solutions**
<br/> Check the Customer data and send valid non-blank value in LastName. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10050
**Message** <br/> OrderItems{SKU} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank SKU field for an Item while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Item data and send valid non-blank value in SKU field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10051
**Message** <br/> OrderItems{Name} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank Name field for an Item while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Item data and send valid non-blank value in Name field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10052
**Message** <br/> OrderItems{UnitPrice} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank UnitPrice field for an Item while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Item data and send valid non-blank value in UnitPrice field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10053
**Message** <br/> OrderItems{Quantity} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank Quantity field for an Item while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Item data and send valid non-blank value in Quantity field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10054
**Message** <br/> OrderItems{Taxable} cannot be empty.
<br/><br/> **Possible causes** 
<br/> You have provided blank Taxable field for an Item while posting Order
<br/><br/> **Possible solutions**
<br/> Check the Item data and send valid non-blank value in Taxable field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10055
**Message** <br/> Invalid Query format.
<br/><br/> **Possible causes** 
<br/> You have used invalid format for querying records 
<br/><br/> **Possible solutions**
<br/> Check the format and values used for querying and refer our [documentation](https://github.com/webgility/connect-v1.0/wiki/Filtering) for details. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10056
**Message** <br/> Querying by {0} field is not supported.
<br/><br/> **Possible causes** 
<br/> You have queried by a field that is not supported by us 
<br/><br/> **Possible solutions**
<br/> Check the fields that we support for querying each of the Connect APIs. Refer our [documentation](https://github.com/webgility/connect-v1.0/wiki/Filtering) for details. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10057
**Message** <br/> Sorting by {0} field is not supported.
<br/><br/> **Possible causes** 
<br/> You have requested to sort the response data by a field that is not supported by us 
<br/><br/> **Possible solutions**
<br/> Check the fields that we support for 'orderby' clause for each of the Connect APIs. Refer our [documentation](https://github.com/webgility/connect-v1.0/wiki/Pagination) for details. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10058
**Message** <br/> Limit value {0} is not supported. Limit value allowed between 1 to 100.
<br/><br/> **Possible causes** 
<br/> You have requested the size of data as more than 100 or less than 0
<br/><br/> **Possible solutions**
<br/> Enter a value between 0 and 100 for the 'limit' clause while retrieving data. Refer our [documentation](https://github.com/webgility/connect-v1.0/wiki/Pagination) for details. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10059
**Message** <br/> You must enable shipping in your QuickBooks Online Company Preferences to post shipping charges.
<br/><br/> **Possible causes** 
<br/> You have not enabled shipping in Connect Sync Settings Configuration and are trying to post shipping charges for an order to QuickBooks Online 
<br/><br/> **Possible solutions**
<br/> Go to the Connect Sync Settings Configuration screens and enable shipping. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10060
**Message** <br/> The email address field in this order is blank, where as you have selected 'YES' for 'To be emailed' in QuickBooks Sync Settings. To post this order change the setting to 'NO'.
<br/><br/> **Possible causes** 
<br/> You have provided blank email address field 
<br/><br/> **Possible solutions**
<br/> Check the EmailId field and send non-blank value or go to the Connect Sync Settings Configuration screens and select 'No' for 'To be emailed' field. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10062
**Message** <br/>Your Xero Sync Settings are not properly configured. Re-connect to your Xero organization and configure the Xero Sync settings again.
<br/><br/> **Possible causes** 
<br/> Your Xero Sync Settings are not properly configured
<br/><br/> **Possible solutions**
<br/> Re-connect to your Xero organization and configure the Xero Sync settings again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10063
**Message** <br/> Your QuickBooks Sync Settings are not properly configured. Re-connect to your QuickBooks company file and configure the QB Sync settings again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks Sync Settings are not properly configured
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and configure the QB Sync settings again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10064
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10065
**Message** <br/> You have reached the maximum limit for creating Approved Invoices in your Xero account. Please upgrade your Xero pricing plan.
<br/><br/> **Possible causes** 
<br/> You have reached the maximum limit for creating Approved Invoices in your Xero account
<br/><br/> **Possible solutions**
<br/> Please upgrade your Xero pricing plan. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10066
**Message** <br/> The access token has not been authorized or has been revoked by the user. Re-connect to your Xero organization and then try again.
<br/><br/> **Possible causes** 
<br/> The access token has not been authorized or has been revoked by the user
<br/><br/> **Possible solutions**
<br/> Re-connect to your Xero organization and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10067
**Message** <br/> The transaction date cannot be before the period lock date. Please go to your Xero Organization settings and change the period lock date. For more details, refer http://help.xero.com/#Settings_LockDate
<br/><br/> **Possible causes** 
<br/> You have entered transaction date as prior to the period lock date
<br/><br/> **Possible solutions**
<br/> Go to your Xero Organization settings and change the period lock date. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10068
**Message** <br/> Item not found in Xero Organization. Refresh Xero Sync Settings and try again to post the order.
<br/><br/> **Possible causes** 
<br/> The item is created in Xero Organization after the last data download in Connect
<br/><br/> **Possible solutions**
<br/> Refresh Xero Sync Settings so as latest data is downloaded in Connect and try again to post the order. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!
-----------
## 10069
**Message** <br/> This Invoice # is already created in Xero. To post this order, you can change the option under 'Invoice # in Xero should be assigned by' to Xero sync settings.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10070
**Message** <br/> An error occurred in Xero as character limit for one or more order fields exceeded. Update the order data on store and then click Refresh button in Errors tab to sync again or contact Webgility Support team at developersupport@webgility.com.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10071
**Message** <br/> Unable to process. Please try again or contact Support: developersupport@webgility.com or (877) 753-5373
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10072
**Message** <br/> {0} Please contact Support: developersupport@webgility.com or (877) 753-5373
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10073
**Message** <br/> A customer already exists in Accounting system with same CustomerName. Please use a different CustomerName
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10074
**Message** <br/> Customer not found for CustomerId
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10075
**Message** <br/> Your Xero Organization seems to be disconnected. Re-connect your Xero Organization and then try again.
 **Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10076
**Message** <br/> Order already posted to {0}.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10077
**Message** <br/> Error while creating new customer: QB Sync failed. The order can not be posted to QuickBooks as the Customer billing name is sent empty. You can either edit the Customer billing name in store or change your QB Sync settings for creating new customers.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10078
**Message** <br/> Error while creating new contact: Xero Sync failed. The order can not be posted to Xero as the Customer billing name is sent empty. You can either edit the Customer billing name in store or change your Xero Sync settings for creating new contacts.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10079
**Message** <br/> Unable to create item because of invalid char (:)
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10080
**Message** <br/> Order rejected because item(s) {0} was not found in QuickBooks.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10081
**Message** <br/> Value of {0} field is invalid.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 10990
**Message** <br/> Message is displayed same as received from Accounting System.
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!

## 20061
**Message** <br/> Unable to find your Connect Cloud account. Please contact Support: developersupport@webgility.com or (877) 753-5373
**Message** <br/> Your QuickBooks seems to be disconnected. Re-connect to your QuickBooks company file and then try again.
<br/><br/> **Possible causes** 
<br/> Your QuickBooks company file is disconnected
<br/><br/> **Possible solutions**
<br/> Re-connect to your QuickBooks company file and then try again. If the error persists, please contact us to figure out what has happened and how to fix it! Note the time of the error and what you were trying to do when it occurred!