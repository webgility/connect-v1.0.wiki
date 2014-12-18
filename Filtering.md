While retrieving data from Accounting System using Connect APIs, particular records in Accounting System can be filtered using HTTP question mark and 'where' clause at the end of the API End-point that are used to make GET calls. 

#### Format
---------------
To query any API, following format should be used:<br\> 
GET api.connect.webgility.com/v1/{API name}?where={field1name}=’{value1}’AND {field2name}=’{value2}’<br\>

e.g. In order to retrieve only that account from Accounting system that has AccountId equal to 55 and AccountCode equal to ACC01, the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountId=’55’ANDAccountCode=’ACC01’

The number of states and attributes behind the HTTP question mark should not go out of the maximum limit of HTTP URL limit=2048 characters & the values for query parameters have to be URL-encoded. 

#### Fields Supported
------------------------------------
- In filters, most of the fields are 'case sensitive' - as not supported b Accounting system.

For each API, filtering would be supported for only Normalised and important fields for now. 

Also, Connect would not currently support retrieval of entity attributes (e.g. billingAddress). Hence, we would also not support attributes inside entity attributes (e.g. billingAddress/region)

The fields supported for each API is listed as below:

API name
Filtering supported for fields
Accounts
ACCOUNTID, ACCOUNTCODE, NAME, TYPE, CLASSIFICATION, ISACTIVE
Customers
CUSTOMERID, CUSTOMERNAME, FIRSTNAME, LASTNAME, COMPANYNAME, ISACTIVE, EMAILADDRESS
Invoices
INVOICEID, INVOICENUMBER, INVOICEDATE, DUEDATE, AMOUNTDUE, STATUS, TOTAL
Items
ITEMID
ManualJournals
MANUALJOURNALID, JOURNALDATE
SalesTransactions
CUSTOMERNAME, EMAILADDRESS, CUSTOMERID
**All 3 fields are retrieved from Database
Vendors
VENDORID, FIRSTNAME, LASTNAME, COMPANYNAME, ISACTIVE, EMAILADDRESS

Exception: If an end-user has manually created any customer in Accounting system after the last data download, then CustomerId for that customer would not be available in the database and an error message would be sent back – ‘No Customer found for this Email Address’.

#### Use of Logical Operators<br\>
---------------------
Currently, only ‘AND’ operator is supported for querying Connect APIs. Querying using 'OR' operator is not yet supported due to limitation in some of the Accounting systems. 

While using 'AND'operator,there is no restriction on the number of fields that can be used for querying. 
<br\>

#### Use of Comparison Operators<br\>
---------------------
The following types of comparisons are supported by Webgility Connect:
|Comparison Operator | Meaning |
|:------------------:|:---------|
|=	|x equals y|
|<	|x is less than y|
|<=	|x is less than or equal to y|
|>	|x is greater than y|
|>=	|x is greater than or equal to y|
|%	|x LIKE y where y may contain wildcards|

For all the date and amount fields that can be used for querying, the comparison operators '>’, ‘=’ and ‘<’ can be used while for all other fields, only ‘=’ is supported. Dates should be used only in UTC format.

e.g. In order to retrieve only those invoices from Accounting system that have Amount due more than $1000, the API call would be as follows:
GET https://api.connect.webgility.com/v1/invoices?where=AmountDue>’1000’
<br\>

You can also use ‘%’ in the values of states & attributes to query for results that have value like the state and attribute mentioned. If the attribute value itself has ‘%’ in it, then add 2 additional % in the query.

e.g. 
<br\>In order to retrieve account(s) with account name starting with 'ch', the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=ch%

In order to retrieve account(s) with account name ending with 'ch', the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%ch

In order to retrieve account(s) where account name has 'ch' somewhere and starting and ending with anything, the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%ch%
 
In order to retrieve account(s) with account name starting with '10%', the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=10%%%

In order to retrieve account(s) with account name ending with '10%', the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%10%%

In order to retrieve account(s) where account name has '10%' somewhere and starting and ending with anything, the API call would be as follows:
<br\>GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%10%%%

#### Error Message<br\>
--------------------------------
If the field sent in the query is not supported, then error message displayed is: "Querying by ‘xyz’ field is not supported".

If the Query format is invalid, then error message displayed is: "Invalid Query format".