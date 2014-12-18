Connect APIs support pagination for retrieving records from Accounting System using HTTP question mark at the end of the API End-point that are used to make GET calls.

**Format:**
<br\> GET api.connect.webgility.com/v1/{API name}?limit=(value}&offset={value}&orderby={fieldname}{&desc=true}

**1. Limit**
------------------
The limit clause is used to limit the number of returned rows. It specifies the maximum number of total records returned within a single API request and defaults to 100. Limit clause can be used to change the number of returned rows to any other value (with maximum limit of 100). 

In case limit> 100 is specified, then following error is returned in response to the API call:
<br\> {"status":"400","message":"Limit value 1001 is not supported. Maximum limit value allowed is 100"}

**2. Offset**
------------------
The offset clause is used to skip a given number of first rows. If a limit clause is used, offset is applied first: for example, limit 15 offset 30 returns rows 31 through 45.

offset (default 1, if not specified) = Starting point (in the order which data is retrieved from database)
offset means starting point (Item no) for both QBO as well as Xero and not page number.

'Offset’ is supported for all APIs for both Accounting System. 

**3. OrderBy**
------------------
To return rows in order, use the order_by() method

orderby (Mandatory if limit & offset are mentioned) = Field name by which records should be sorted while selecting the offset as well as for displaying data. By default the data would be sorted in ascending order. Only single field is supported.

Orderby is supported for ONLY those fields for which API filtering is supported


API name
Filtering supported for fields
Accounts
ACCOUNTID, ACCOUNTCODE, NAME
Customers
CUSTOMERID, CUSTOMERNAME, FIRSTNAME, LASTNAME, COMPANYNAME, EMAILADDRESS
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
VENDORID, FIRSTNAME, LASTNAME, COMPANYNAME, EMAILADDRESS

**4. DESC**
------------------
desc (optional parameter) = It ‘s value can be true or false(default). If its value is true, then data would be sorted in descending order. It can be used only if orderby parameter is mentioned and would be ignored if orderby parameter is not mentioned.


- In Accounts API - Account Type and Classification are not supported for OrderBy in QBO, so not support in API order by for both Acc systems
- AMOUNTPAID (total-balance) is also not supported for Invoices by QBO, hiding from API filters and order by

- fyi, currently get data by limit filter is not normalized as Xero does not support limit for all apis
and offset is supported for customer and invoice only so its also not like QBO
{"status":"400","message":"Limit value 1001 is too large. Max allowed value is 100"}

Reference - https://docs.recurly.com/api/basics/pagination
https://developers.google.com/chart/interactive/docs/querylanguage#Where
http://peewee.readthedocs.org/en/latest/peewee/querying.html
