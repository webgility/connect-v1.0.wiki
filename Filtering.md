You can filter for particular records in Accounting Software using HTTP question mark and 'where' clause at the end of the API End-point that are using to make GET calls. 

#### Format
---------------
You can use following format for querying any API:<br\> 
GET api.connect.webgility.com/v1/{API name}?where={field1name}=’{value1}’AND {field2name}=’{value2}’<br\>
e.g. GET https://api.connect.webgility.com/v1/accounts?where=AccountId=’55’ANDAccountCode=’ACC01’

The number of states and attributes behind the HTTP question mark should not go out of the maximum limit of HTTP URL limit=2048 characters & the values for query parameters have to be URL-encoded. 

#### Fields Supported
------------------------------------
https://docs.google.com/a/webgility.com/document/d/1n8DTfY1jCYvhnhsVi9Q38eU0Khi9802ubsLutO-h0xc/edit

- In filters, most of the fields are 'case sensitive' - as not supported b Accounting system.
- List of fields supported vs not supported?
- QBO does not supports Manual Journal  DESCRIPTION, so hiding it from supported fields
- In Accounts API - Account Type and Classification are not supported for OrderBy in QBO, so not support in API order by for both Acc systems
- AMOUNTPAID (total-balance) is also not supported for Invoices by QBO, hiding from API filters and order by

#### Use of Logical Operators<br\>
---------------------
We would currently support use of only ‘AND’ operator while querying since QBO supports only AND while XERO supports AND as well as OR.
If you want to filter for express a complex query, use parentheses and python’s bitwise or and and operators:
- Any number of fields
<br\>

#### Use of Comparison Operators<br\>
---------------------
**Use of '>’, ‘=’ and ‘<’ operator**<br\>
For all the date and amount fields that can be used for querying, we would support ‘>’, ‘=’ and ‘<’ operator while for all other fields, only ‘=’ is supported. Dates would be used in UTC format.
e.g. /v1/invoices?where=Invoices.AmountDue>’1000’
<br\>

**Use of '%' operator**<br\>
We would also support use of ‘%’ in the values of states & attributes. 

e.g. if developer wants to search for an account with account name starting with ch, he can use GET /
accounts?where=AccountName=ch%
If the value itself has ‘%’ in it, user would have to use 2 extra % in the value. e.g. ?value=%10%%% means that all the values would be retrieved that start with anything, end with anything and has 10% in between.
To use %: for 10% vs 10 vs 10x

#### Error Message<br\>
--------------------------------
In case the field sent in the query is not supported, then error message: Querying by ‘xyz’ field is not supported
In case the Query format is invalid, then error message: Invalid Query format

The following types of comparisons are supported by Webgility Connect:
Comparison	Meaning
=	x equals y
<	x is less than y
<=	x is less than or equal to y
>	x is greater than y
>=	x is greater than or equal to y
!=	x is not equal to y
<<	x IN y, where y is a list or query
>>	x IS y, where y is None/NULL
%	x LIKE y where y may contain wildcards
**	x ILIKE y where y may contain wildcards
~	Negation

**More query examples**
Get active users:
Get users who are either staff or superusers: