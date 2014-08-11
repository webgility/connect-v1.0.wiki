<h3>Object name</h3> 
 Orders

<h3>Overview</h3> 

{| class="wikitable"
|-
| URL
| https://api.connect.webgility.com/v1/orders
|-
| Methods Supported
| POST
|-
| Description
| Allows you to post orders to an Accounting System 
|-
|}

<h3>Object Description</h3>
Orders is a collection of sale transactions of products or services from a seller to a buyer at agreed price and quantity. 

<h3>Request Format</h3>
As request parameter, the details of order(s) that need to be posted to an Accounting System should be sent in JSON format. 

{| class="wikitable" 
|-
| Field
| Type
| Description
| Required?
|-
|<code>OrderId</code>
|string
|Unique identifier for order for the purposes of API call
|Yes
|-
|<code>OrderNumber</code>
|integer
|Unique identifier for order as placed by original customer
|Yes
|-
|<code>OrderDate</code>
|datetime
|Date the order was placed
|Yes
|-
|<code>Customer</code>
| reference type
| Customer Information. See below for the layout of customer details
| Some fields are mandatory. See below for details
|-
|<code>BillingAddress</code>
| reference type
| Address associated with the payment. See below for the layout of billing address
| No
|-
|<code>ShippingAddress</code>
| reference type
| Address for the shipment. See below for the layout of shipping address
| No
|-
|<code>OrderItems</code>
| reference type
| Order line items. See below for the layout of items
| Some fields are mandatory. See below for details
|-
|<code>ShipmentStatus</code>
|string
|UNSHIPPED, PARTIALLY_SHIPPED, SHIPPED.
Optional. Will be used in future for additional transaction options.
|No
|-
|<code>ShipmentMethod</code>
|string
|Shipment Method selected for delivery of items
|No
|-
|<code>ShipmentCarrier</code>
|string
|Shipping carrier selected for delivery of items
|No
|-
|<code>ShippingCharges</code>
|double
|Total shipping charges will be recorded against a specific shipping item as specified by end-user.
|No
|-
|<code>ShipmentCost</code>
|double
|Optional. Will be used in future to record shipping expenses
|No
|-
|<code>TotalDiscounts</code>
|double
|Total discount will be recorded against a specific discount item as specified by end-user
|No
|-
|<code>TotalTax</code>
|double
|Total taxes will be recorded against a specific tax item item as specified by end-user
|No
|-
|<code>TotalAmount</code>
|string
|Total charges of the sale transaction
|Yes
|-
|<code>PaymentStatus</code>
|string
|PENDING, PAID
|Yes
|-
|<code>PaymentMethod</code>
|string
|Payment method for the order. CHECK, CREDITCARD, PAYPAL, OTHER. </br>
Optional. Will be used in future for additional transaction options.
|Yes
|-
|<code>PaymentNotes</code>
|string
|Optional. String containing details of payment such as payment id, last 4 of card, card type, etc.
|No
|-
|<code>Notes</code>
|string
|Optional Order Notes
|No
|-
|<code>Currency</code>
|string
|USD. Default is USD and no other currencies supported currently.
|No
|-
|}

<br/>The <code>Customer</code> field: <code>Customer</code> gives details of the customer and has following properties:
<br/>
{| class="wikitable"
|-
| Field Name
| Type
| Description
| Required
|-
| <code>FirstName</code>
| string
| First name of customer (max length = 255)
| Yes
|-
| <code>LastName</code>
| string
| Last Name of customer (max length = 255)
| Yes
|-
| <code>CompanyName</code>
| string
| Name of customer organisation (max length = 500)
| No
|-
| <code>EmailAddress</code>
| string
| Email address of contact person (umlauts not supported) (max length = 500)
| No
|-
|}

<br/>The <code>BillingAddress</code> field: <code>BillingAddress</code> is an optional field and gives the details of billing address of the customer. It has following properties: 
<br/>

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
| <code>FirstName</code>
| string
| First name for billing address 
|-
| <code>LastName</code>
| string
| Last name for billing address
|-
| <code>FullPhoneNumber</code>
| string
| Complete phone number for billing address
|-
| <code>AddressLine1</code>
| string
| AddressLine1
|-
| <code>AddressLine2</code>
| string
| AddressLine2
|-
| <code>AddressLine3</code>
| string
| AddressLine3
|-
| <code>AddressLine4</code>
| string
| AddressLine4
|-
| <code>City</code>
| string
| City
|-
| <code>Region</code>
| string
| Region
|-
| <code>PostalCode</code>
| string
| PostalCode
|-
| <code>Country</code>
| string
| Country
|-
|}

<br/>The <code>ShippingAddress</code> field: <code>ShippingAddress</code> is an optional field and gives the details of shipping address of the customer. It has following properties:
<br/>

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
| <code>FirstName</code>
| string
| First name for shipping address 
|-
| <code>LastName</code>
| string
| Last name for shipping address
|-
| <code>FullPhoneNumber</code>
| string
| Complete phone number for shipping address
|-
| <code>AddressLine1</code>
| string
| AddressLine1
|-
| <code>AddressLine2</code>
| string
| AddressLine2
|-
| <code>AddressLine3</code>
| string
| AddressLine3
|-
| <code>AddressLine4</code>
| string
| AddressLine4
|-
| <code>City</code>
| string
| City
|-
| <code>Region</code>
| string
| Region
|-
| <code>PostalCode</code>
| string
| PostalCode
|-
| <code>Country</code>
| string
| Country
|-
|}

<br/>The <code>OrderItems</code> field: <code>OrderItems</code> lists details of all the line items for the order. It is an array of items, each with the following properties:
<br/>
{| class="wikitable"
|-
| Field Name
| Type
| Description
| Required
|-
| <code>SKU</code>
| string
| Stock Keeping Unit - identifier for the Item
| No
|-
| <code>Name</code>
| string
| Item name
| Yes
|-
| <code>Description</code>
| string
| Item description
| No
|-
| <code>UnitPrice</code>
| double
| Unit sale price of the item
| Yes
|-
| <code>UnitCost</code>
| double
| Unit purchase price of the item. Optional. Used when creating a new item in Accounting System.
| No
|-
| <code>Quantity</code>
| integer
| Quantity of the item sold
| Yes
|-
| <code>Taxable</code>
| boolean
| Indicates whether the item is Taxable or not
| Yes
|-
|}

<h3>Response Format</h3>
API response returns the details of accounting transaction for all the orders in a JSON formatted string. The provided response fields are:

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
|<code>OrderId</code>
| string
| Unique identifier for order
|-
|<code>Transactions</code>
| reference type
| Details of transactions that are created in Accounting System. See below for the layout of Transactions
|-
|<code>Items</code>
| reference type
| Details of items sent in POST request. See below for the layout of Items
|-
|<code>Customers</code>
| reference type
| Details of customer(s) sent in POST request. See below for the layout of Customers
|-
| <code>ResponseAt</code>
| datetime
| UTC timestamp when the response is sent by the server
|-
| <code>CreatedAt</code>
| datetime
| UTC timestamp of created date of transaction
|-
| <code>UpdatedAt</code>
| datetime
| UTC timestamp of last update to transaction
|-
|} 

<br/>The <code>Transactions</code> field: <code>Transactions</code> lists all the transactions that are created in Accounting System and has following properties:
<br/>

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
|<code>TransactionId</code>
| string
| Unique identifier for the transaction created
|-
|<code>TransactionNumber</code>
| integer
| Number/Code identifying the transaction
|-
|<code>Type</code>
| string
| Type of transaction created in the Accounting System. Valid values: Invoice, SalesReceipt, Payment, CreditMemo
|-
|}

<br/>The <code>Items</code> field: <code>Items</code> gives details of all the items that are sent in POST request to Accounting System and has following properties:
<br/>

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
|<code>SKU</code>
| string
| SKU of the item sent in POST request that is a unique identifier 
|-
|<code>Name</code>
| string
| Name of the item sent in POST request
|-
|<code>ItemId</code>
| integer
| Identifer of the item in Accounting
|-
|<code>ItemStatus</code>
| string
| MATCHED, MAPPED, CREATED
|-
|}

<br/>The <code>Customers</code> field: <code>Customers</code> gives details of all the customers that are sent in POST request to Accounting System and has following properties:
<br/>

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
|<code>CustomerId</code>
| string
| Identifier of the customer sent in POST request
|-
| <code>FirstName</code>
| string
| First name of customer (max length = 255)
|-
| <code>LastName</code>
| string
| Last Name of customer (max length = 255)
|-
| <code>CompanyName</code>
| string
| Name of customer organisation (max length = 500)
|-
| <code>CustomerStatus</code>
| string
| Customer status. Valid values = MATCHED, CREATED
|-
|}

<h2> Available API Interaction </h2>

<h3> Post Orders </h3>
The API interaction is used to post one of more orders to an Accounting System.

'''Request'''

 POST connect.webgility.com/api/v1/orders

'''Sample Request'''
  
  {
    "Orders":
       {
      "OrderId": "123",
      "OrderNumber": "21",
      "OrderDate": "2013-12-26T01:04:21.707",
      "Customer":
         {
          "FirstName": "Dan",
          "LastName": "Scheffler",
          "CompanyName": "ABC Corp.",
          "EmailAddress": "dans@abc.com"
          },
      "BillingAddress":
         {
          "FirstName": "Webgility",
          "LastName": "Inc",
          "FullPhoneNumber": "717-567-2378",
          "AddressLine1": "Webgility, Inc.",
          "AddressLine2": "301",
          "AddressLine3": "Howard Street",
          "AddressLine4": "Ste 950",
          "City": "San Francisco",
          "Region": "CA",
          "PostalCode": "94105",
          "Country": "USA"
          },
      "ShippingAddress":
         {
          "FirstName": "Dan",
          "LastName": "Scheffler",
          "FullPhoneNumber": "987-456-8765",
          "AddressLine1": "516-520",
          "AddressLine2": "Main Street",
          "AddressLine3": "Near Central Park",
          "AddressLine4": "Opposite Rio Cafe",
          "City": "NYC",
          "Region": "NY",
          "PostalCode": "52010",
          "Country": "USA"
         },
      "OrderItems":
         {
          "SKU":"103095",
          "Name":"Iphone",
          "Description":"Iphone 3 Black Color",
          "UnitPrice":189.99,
          "UnitCost":149.99,
          "Quantity":"1",
          "Taxable": true
          },
      "ShipmentStatus":"UNSHIPPED", 
      "ShipmentMethod":"Courier", 
      "ShipmentCarrier":"Fedex", 
      "ShippingCharges":0.00, 
      "TotalDiscounts":"0.00",
      "TotalTax":"11.57",
      "TotalAmount:"189.99",
      "PaymentStatus":"PENDING", 
      "PaymentMethod":"Check/MoneyOrder", 
      "PaymentNotes":"test_id", 
      "Notes":"test notes"    
      "Currency":"USD",
       }
  }
 
'''Sample Response'''
 
 HTTP/1.1 200 OK
  
  {
    "Orders":
       {
       "OrderId": "123",
       "Transactions":
         {
          "TransactionId": "69",
          "TransactionNumber": "INV-0042",
          "Type": "Invoice"
          },
       "Items":
         {
          "SKU": "19",
          "Name": "Merino-2011-L",
          "ItemId": "238",
          "ItemStatus": "CREATED"
          },
      "Customers":
         {
         "CustomerId": "1",
         "FirstName": "John",
         "LastName": "Williams",
         "CompanyName": "ABC Pvt Ltd",
         "CustomerStatus": "CREATED"
          },
      "ResponseAt": "2014-02-28T16:15:14.261",
      "CreatedAt": "2009-05-14T01:44:26.747",
      "UpdatedAt": "2013-12-26T01:04:21.707"
       }
  }
  