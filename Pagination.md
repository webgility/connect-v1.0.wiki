Connect APIs support pagination for retrieving records using GET method.
The paginate() method makes it easy to grab a page or records. paginate() takes two parameters, page_number, and items_per_page.

Limit
The limit clause is used to limit the number of returned rows.

limit (default ‘100’ if not specified, Maximum limit is 100 if specified) = Maximum number of total records retrieved
Currently, if limit> 100 is specified, then following error is returned:
{"status":"400","message":"Limit value 1001 is too large. Max allowed value is 100"}
The error message should be changed to “Limit value 1001 is not supported. Maximum limit value allowed is 100"”

The amount of records returns within a single API request defaults to 50. It may be changed to a maximum of 200 using a per_page query parameter, e.g. to return 200 accounts at a time:

Offset
The offset clause is used to skip a given number of first rows. If a limit clause is used, offset is applied first: for example, limit 15 offset 30 returns rows 31 through 45.

offset (default 1, if not specified) = Starting point (in the order which data is retrieved from database)
Currently, offset means page number for Xero while starting point for QBO. It needs to be changed to starting point (Item no) for both QBO as well as Xero.

Currently, we support ‘offset’ for only Invoices & Contacts in Xero but it needs to be supported for all APIs for both Accounting System. Hence for Xero, all APIs except Contacts & Invoices, Connect would fetch all data and split it at Connect’s end to support ‘offset’.

OrderBy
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

DESC
desc (optional parameter) = It ‘s value can be true or false(default). If its value is true, then data would be sorted in descending order. It can be used only if orderby parameter is mentioned and would be ignored if orderby parameter is not mentioned.

Format
 /api/v1/invoices?limit=25&offset=50&orderby=invoiceid{&desc=true}

- In Accounts API - Account Type and Classification are not supported for OrderBy in QBO, so not support in API order by for both Acc systems
- AMOUNTPAID (total-balance) is also not supported for Invoices by QBO, hiding from API filters and order by

- fyi, currently get data by limit filter is not normalized as Xero does not support limit for all apis
and offset is supported for customer and invoice only so its also not like QBO
{"status":"400","message":"Limit value 1001 is too large. Max allowed value is 100"}

Reference - https://docs.recurly.com/api/basics/pagination
https://developers.google.com/chart/interactive/docs/querylanguage#Where
http://peewee.readthedocs.org/en/latest/peewee/querying.html
