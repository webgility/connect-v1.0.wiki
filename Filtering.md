Particular records in Accounting Software can be filtered using HTTP question mark and 'where' clause at the end of the API End-point that are used to make GET calls. 

#### Format
---------------
To query any API, following format should be used:<br\> 
GET api.connect.webgility.com/v1/{API name}?where={field1name}=’{value1}’AND {field2name}=’{value2}’<br\>

e.g. In order to retrieve only that account from Accounting system that has AccountId equal to 55 and AccountCode equal to ACC01, the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountId=’55’ANDAccountCode=’ACC01’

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
Currently, only ‘AND’ operator is supported for querying Connect APIs. Querying using 'OR' operator is not yet supported due to limitation of some of the Accounting systems. 

While using 'AND'operator,there is no restriction on the number of fields that can be used for querying. 
<br\>

#### Use of Comparison Operators<br\>
---------------------
For all the date and amount fields that can be used for querying, the comparison operators '>’, ‘=’ and ‘<’ can be used while for all other fields, only ‘=’ is supported. Dates should be used only in UTC format.
e.g. In order to retrieve only those invoices from Accounting system that have Amount due more than $1000, the API call would be as follows:
GET https://api.connect.webgility.com/v1/invoices?where=AmountDue>’1000’
<br\>

|Comparison Operator | Meaning |
|:------------------:|:---------:|
|=	             |x equals y|
|<	             |x is less than y|
|<=	             |x is less than or equal to y|
|>	             |x is greater than y|
|>=	             |x is greater than or equal to y|
|%	|x LIKE y where y may contain wildcards

You can also use ‘%’ in the values of states & attributes to query for results that have value like the state and attribute mentioned. 
<br\>e.g. In order to retrieve account(s) with account name starting with 'ch', the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=ch%

In order to retrieve account(s) with account name ending with 'ch', the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%ch

In order to retrieve account(s) where account name has 'ch' somewhere and starting and ending with anything, the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%ch%

If the attribute value itself has ‘%’ in it, then add 2 additional % in the query. 
e.g. In order to retrieve account(s) with account name starting with '10%', the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=10%%%

In order to retrieve account(s) with account name ending with '10%', the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%10%%

In order to retrieve account(s) where account name has '10%' somewhere and starting and ending with anything, the API call would be as follows:
GET https://api.connect.webgility.com/v1/accounts?where=AccountName=%ch%

?value=%10%%% means that all the values would be retrieved that start with anything, end with anything and has 10% in between.
To use %: for 10% vs 10 vs 10x

#### Error Message<br\>
--------------------------------
In case the field sent in the query is not supported, then error message: Querying by ‘xyz’ field is not supported
In case the Query format is invalid, then error message: Invalid Query format

The following types of comparisons are supported by Webgility Connect:

!=	x is not equal to y
<<	x IN y, where y is a list or query
>>	x IS y, where y is None/NULL
%	x LIKE y where y may contain wildcards
**	x ILIKE y where y may contain wildcards
~	Negation

**More query examples**
Get active users:
Get users who are either staff or superusers: