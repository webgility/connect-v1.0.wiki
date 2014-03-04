<h3>Object name</h3> 
 product

<h3>Object Description</h3>
A Product is an item that is manufactured or refined for sale by the merchant. 

<h2> Available API Interactions </h2>

<h3> Get list of all Products </h3>
The API interaction is used to get the list of all products from the Accounting Software.

<b>Request</b><br>
 GET connect.webgility.com/api/alpha/product

<b>Request Format</b><br>
There are no Request parameters needed for Product API as it retrieves the entire list of existing products in the Accounting Software.

<b>Response Format</b><br>

{| class="wikitable"
|-
| Field
| Type
| Description
|-
| width="200pt"| StatusCode
| width="70pt"| Integer
| width="320pt"| Response code from API call
|-
| StatusMessage
| String
| Response message for API call
|-
| Result
| String
| Root node for the Product
|-
| Result/ Name
| String
| Id/ Name of Product or Service
|-
| Result/FullyQualifiedName
| String
| Id/ Name of Parent product/service:Name of product/service
|-
| Result/ Description
| String
| Description of product/service as on Sales forms
|-
| Result/ Active
| Boolean
| If the product is active in Accounting Software or not
|-
| Result/ IsTaxable
| Boolean
| If the product is taxable or not
|-
| Result/ SalesUnitPrice
| Double
| Unit Price for Sales
|-
| Result/ Type
| String
| Type of the Product as given in Accounting Software
|-
| Result/ IncomeAccountRef
| String
| Income Account for product
|-
| Result/ IncomeAccountRef/ Name
| String
| Name of the Income Account
|-
| Result/ IncomeAccountRef/ Value
| String
| ID linked with the Income Account
|-
| Result/ ExpenseAccountRef
| String
| Expense Account for product
|-
| Result/ ExpenseAccountRef/ Name
| String
| Name of the Expense Account
|-
| Result/ ExpenseAccountRef/ Value
| String
| ID linked with the Expense Account
|-
| Result/ ParentRef
| String
| Parent Product/Service for the product/ service
|-
| Result/ ParentRef/ Value
| String
| ID linked with the Parent Product/Service
|-
| Result/ ParentRef/ Name
| String
| Name of the Parent Product/Service
|-
| Result/ PurchaseDesc
| String
| Description for the product/ service as on Purchase forms
|-
| Result/ PurchaseUnitPrice
| Double
| Unit Price for Purchase of product/ service
|-
| Result/ TrackQtyOnHand
| Boolean
| If the Quantity on Hand is tracked or not
|-
| Result/ QtyOnHand
| Double
| Quantity on hand, if it is tracked
|-
| Result/ Domain
| String
| Name of the Accounting Software 
|-
| Result/ Id
| String
| Unique ID linked with each product/ service
|-
| Result/ SyncToken
| String
| Token representing number of operations performed on the entity
|-
| Result/ MetaData
| String
| Token representing number of operations performed on the entity
|-
| Result/ MetaData/ CreateTime
| String
| Date and Time of creation of product in Accounting software(Format: yyyy-mm-ddThh:mm:ssTimezone)
|-
| Result/ MetaData/ LastUpdatedTime
| String
| Date and Time of last update for product in Accounting software(Format: yyyy-mm-ddThh:mm:ssTimezone)
|-
|} 

'''Sample Response'''
 { "StatusCode": 1, 
   "StatusMessage": "success", 
   "Result": { 
      "Name": "Test item",
      "FullyQualifiedName": "Hours:Test item",
      "Description": "test description sales",
      "Active": true,
      "IsTaxable": false,
      "SalesUnitPrice": 12.5,
      "Type": "Inventory",
      "IncomeAccountRef": {
        "Name": "Sales of Product Income",
        "Value": "57"
      },
      "ExpenseAccountRef": {
        "Name": "Cost of Goods Sold",
        "Value": "58"
      },
      "ParentRef": {
        "Value": "2",
        "Name": "Hours"
      },
      "PurchaseDesc": "Test desc purchase",
      "PurchaseUnitPrice": 10.5,
      "TrackQtyOnHand": true,
      "QtyOnHand": 10,
      "Domain": "QBO",
      "Id": "23",
      "SyncToken": "1",
      "MetaData": {
        "CreateTime": "2014-02-28T16:01:20+05:30",
        "LastUpdatedTime": "2014-02-28T16:05:35+05:30"
         }
    }
  }
