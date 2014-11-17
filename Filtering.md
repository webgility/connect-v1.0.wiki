Filtering

- AND Operator - Any number of fields
- In filters, most of the fields are 'case sensitive' - as not supported b Accounting system.
- QBO does not supports Manual Journal  DESCRIPTION, so hiding it from supported fields
- In Accounts API - Account Type and Classification are not supported for OrderBy in QBO, so not support in API order by for both Acc systems
- AMOUNTPAID (total-balance) is also not supported for Invoices by QBO, hiding from API filters and order by
- fyi, currently get data by limit filter is not normalized as Xero does not support limit for all apis
and offset is supported for customer and invoice only so its also not like QBO
{"status":"400","message":"Limit value 1001 is too large. Max allowed value is 100"}


limit (default 100, if not specified) = Maximum number of total records retrieved
offset (default 1, if not specified) = Starting point (in the order which data is retrieved from database)
orderby (optional parameter) = Field name by which records should be sorted while selecting the offset as well as for displaying data. By default the data would be sorted in ascending order. Only single field supported
desc (optional parameter) = It ‘s value can be true or false(default). If its value is true, then data would be sorted in descending order. It can be used only if orderby parameter is mentioned and would be ignored if orderby parameter is not mentioned.

Format to be used: /api/v1/invoices?limit=25&offset=50{&orderby=invoiceid{&desc=true}}

Reference - https://docs.recurly.com/api/basics/pagination
