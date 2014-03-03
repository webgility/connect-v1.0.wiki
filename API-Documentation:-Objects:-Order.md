<h3>Object name</h3> 
 order

<h3>Object Description</h3>
An Order is a sale transaction of products or services from a seller to a buyer at agreed prices and quantity. 

<h2> Available API Interaction </h2>

<h3> Post Orders </h3>
The API interaction is used to post the order(s) to an Accounting System and create Sales Invoice or Sales Receipt. It returns the Transaction ID and Transaction Type in response and if the order(s) is already posted to the Accounting System, it would return the latest Transaction IDs of the order(s).

<b>Request</b><br>
 POST sandbox.connect.webgility.com/api/alpha/order

<b>Request Format</b><br>
As request parameter, the details of order(s) that need to be posted to Accounting System should be sent in JSON format. 

{| class="wikitable" 
|-
| Field
| Description
| Type
| Is Required
|-
|Orders
|Root node for the Request data
|String
|Yes
|-
|Orders/OrderID
|Unique Number or ID to identify the order
|String
|Yes
|-
|Orders/CustomerName
| Full Name of the Buyer (Title, First Name, Last Name)
| String
|Yes
|-
|Orders/ItemName
|Name of the Product/ Service
|String
|No
|-
|Orders/ItemDescription
| Full Description of the Product/ Service
|String
|Yes (Atleast 1 item is required)
|-
|Orders/ItemUnitPrice
|Unit Price of Product/ Service sold
|String
|Yes
|-
|Orders/ItemQuantity
|Quantity of each Product/ Service sold
|String
|Yes
|-
|Orders/ItemWeight
|Net weight of Product sold
|String
|No
|-
|Orders/FreeShipping
|Is Shipping offered for free or not?(Y/N) (Default = N)
|String
|No
|-
|Orders/PurchaseDate
|Date of Purchase of Product/ Service
|String
|No
|-
|Orders/PurchaseTime
|Time of Purchase of Product/ Service
|String
|No
|-
|Orders/Currency
|Currency used for sale transaction (Default = USD)
|String
|No
|-
|Orders/PayMethod
|Payment Method used for sale transaction
|String
|No
|-
|Orders/ShipMethod
|Shipping Method to be used for delivery of Product
|String
|No
|-
|Orders/Carrier
|Shipping Carrier to be used for delivery of Product
|String
|No
|-
|Orders/BillingAddress
|Billing Address of the buyer
|String
|No
|-
|Orders/ShippingAddress
|Shipping Address of the buyer
|String
|No
|-
|Orders/ShippingCharges
|Shipping Charges for the sale transaction 
|String
|No
|-
|Orders/TaxCharges
|Tax Charges on the sale transaction 
|String
|No
|-
|Orders/DiscountCharges
|Discount Charges on the sale transaction 
|String
|No
|-
|Orders/TotalCharges
|Total Charges of the sale transaction 
|String
|No
|}

'''Sample Request'''
<pre style="white-space: pre-wrap; 
white-space: -moz-pre-wrap; 
white-space: -pre-wrap; 
white-space: -o-pre-wrap; 
word-wrap: break-word;">
{"Orders":
  [ "OrderID":"1234",
    "CustomerName": 
         {"Title":"Mr.",
          "FirstName":"Dan",
          "LastName": "Scheffler"
          },
     "ItemName":"Iphone",
     "ItemDescription":"Iphone 3 Black Color",
     "ItemUnitPrice":189.99,        
     "ItemQuantity":"1", 
     "ItemWeight":7,
     "FreeShipping":"N",
     "PurchaseDate":"09-28-2012",
     "PurchaseTime":"08:17:50",
     "Currency":"USD",
     "PayMethod": "Check/MoneyOrder", 
     "ShipMethod":"",        
     "Carrier":"Free Shipping",
     "BillingAddress":
        {"Title":"",
         "FirstName":"Dan",
         "LastName":"Scheffler",
         "CompanyName":"ABC",
         "Address1":"123 street",
         "Address2":"",
         "City":"phoenix",
         "State":"Arizona",
         "Zip":"85016",
         "Country":"United States",
         "Email":"dans@abc.com", 
         "Phone":"9893125396",
         "PONumber":""
        },
     "ShippingAddress":
        {"Title":"",
         "FirstName":"", 
         "LastName":"",
         "CompanyName":"",
         "Address1":"",
         "Address2":"",
         "City":"",
         "State":"",
         "Zip":"",
         "Country":"",
         "Email":"dans@abc.com",
         "Phone":"9876543210"
        },
     "ShippingCharges":"0.0000",
     "TaxCharges":"0",
     "DiscountCharges":"0"
     "TotalCharges":189.99, 
  ]
}
</pre>

<b>Response Format</b><br>
All responses return the Transaction Type & Transaction ID in a JSON formatted String that gives the status details of transactions for all the orders posted. The various fields passed in the response string are as given below: 

{| class="wikitable"
|-
| Field
| Type
| Description
|-
| StatusCode
| Integer
| Status Code for whether API was successfully called or not 
<br>(0 for Success, -1 for Failure)</br>
|-
| StatusMessage
| String
| Message for whether API was successfully called or not 
<br>('Success' if API is successfully called, 'Error' if any issue occurs while calling API)</br>
|-
| Result
| String
| Root node for the response to the API Interaction
|-
| Result/StatusCode
| Integer
| Status Code for whether Order was successfully posted to Accounting System or not 
<br>(0 for Success, -1 for Failure)</br>
|-
| Result/StatusMessage
| String
| Status Message for whether Order was successfully posted to Accounting System or not 
<br>('Success', 'Error')</br>
|-
| Result/Message
| String
| Detailed Message giving the transaction status
|-
| Result/AcTxnType
| String
| Type of Transaction created in the Accounting System (Sales Receipt, Invoice, NA)
|-
| Result/AcTxnNo
| String
| Sales Receipt Number or Sales Invoice Number if Transaction is successful, else it is blank
|-
| Result/OrderID
| String
| Unique ID for the order received as input parameter
|-
| Result/AcStatus
| String
| Status of the order in Accounting System (Posted, Pending, Not Posted)
|-
| Result/AcPostedDate
| String
| Date of posting the order to Accounting System (Format: mmddyyyy)
|}

'''Sample Response'''
 {
  "StatusCode": "0",
  "StatusMessage": "Success",
  "Result": 
   {"StatusCode": "0",
    "StatusMessage": "Success",
    "Message": "Order successfully posted to Accounting System",
    "AcTxnType": "Invoice",
    "AcTxnNo": "1034",
    "OrderID": "11",
    "AcStatus": "Posted",
    "AcPostedDate": "08302013"
    }
  }

The various usecases and the possible output values passed in the response string are as given below:

{| class="wikitable"
|-
|align="center" |'''UseCase'''
! scope="col" |''' StatusCode '''
! scope="col" |''' StatusMessage'''
! scope="col" width="300pt"|''' Message '''
! scope="col" |''' AcTxnType'''
! scope="col" |''' AcTxnNo'''
! scope="col" |''' AcStatus'''
|-
|align="left"|'''Order is successfully posted & an Invoice is created in Accounting System'''
|align="center"| 0
|align="center"| Success
|Order successfully posted to Accounting System
|align="center"| Invoice
|align="center"| 1234 (e.g.)
|align="center"| Posted
|-
|align="left"| '''Order is successfully posted & a Sales Receipt is created in Accounting System'''
|align="center"| 0
|align="center"| Success
|Order successfully posted to Accounting System
|align="center"| Sales Receipt
|align="center"| 4321 (e.g.)
|align="center"| Posted
|-
|align="left"| '''Order is currently in Queue'''
|align="center"| 0
|align="center"| Success
|Order in queue
|align="center"| NA
|align="center"| NA
|align="center"| Pending
|-
|align="left"| '''Transaction failed and order could not be posted'''
|align="center"| -1
|align="center"| Error
|Error while posting to Accounting System - (error details)
|align="center"| NA
|align="center"| NA
|align="center"| Not Posted
|}