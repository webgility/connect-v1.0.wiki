Connect APIs support pagination for retrieving records from Accounting System using HTTP question mark at the end of the API End-point that are used to make GET calls.

**Format:**
<br\> GET api.connect.webgility.com/v1/{API name}?limit=(value}&offset={value}&orderby={fieldname}{&desc=true}

**1. limit**
------------------
The limit clause is used to limit the number of returned rows. It specifies the maximum number of total records returned within a single API request and defaults to 100. Limit clause can be used to change the number of returned rows to any other value (with maximum limit of 100). 

In case limit value is specified as negative or more than 100, then following error is returned in response to the API call:
<br\> {"status":"400","message":"Limit value {value} is not supported. Limit value allowed between 1 to 100."}

**2. offset**
------------------
The offset clause is used to skip a given number of first rows and specifies the starting point for retrieving data from Accounting system. It's default value is 0.

If a limit clause is used, offset is applied first. For example, limit 15 offset 30 returns rows 31 through 45.

**3. orderby**
------------------
Orderby clause is used to return rows in order for a specified field. It specifies the field name by which records should be sorted while selecting the offset as well as for displaying data.

It is mandatory to use 'orderby' if limit and/ or offset clause is used in API call. Only single field is can be used in orderby clause at a time.

Orderby is supported for ONLY below fields with respect to each API. 

|API name | Fields that can be used for 'orderby' clause |
|:--------|:---------------------------------------------|
|Accounts | ACCOUNTID, ACCOUNTCODE, NAME| 
|Customers| CUSTOMERID, CUSTOMERNAME, FIRSTNAME, LASTNAME, COMPANYNAME, EMAILADDRESS |
|Invoices | INVOICEID, INVOICENUMBER, INVOICEDATE, DUEDATE, AMOUNTDUE, STATUS, TOTAL |
|Items |ITEMID |
|ManualJournals |MANUALJOURNALID, JOURNALDATE |
|SalesTransactions |CUSTOMERNAME, EMAILADDRESS, CUSTOMERID |
|Vendors |VENDORID, FIRSTNAME, LASTNAME, COMPANYNAME, EMAILADDRESS |

**4. desc**
------------------
Desc clause is used to return the records in descending order and can have value as either 'true' or 'false'. 

If its value is true, then data would be sorted in descending order. It is an optional parameter with default value as 'false' and so by default the data would always be sorted in ascending order.

It can be used only if orderby clause is mentioned in the API call and would be ignored if orderby parameter is not mentioned.