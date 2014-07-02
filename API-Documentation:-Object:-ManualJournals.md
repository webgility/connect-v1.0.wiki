<h3>Object name</h3> 
 ManualJournals

<h3>Object Description</h3>

Manual Journals is a collection of journal entries that are posted manually in an Accounting system. Each Journal Entry is a transaction in which there are at least two parts—a Debit and a Credit—called distribution lines. Each distribution line has an account from the Chart of Accounts. The total of the Debit column equals the total of the Credit column.

The provided response fields are:

{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
| <code>ManualJournalId</code>
| string
| Journal Identifier
|-
| <code>JournalDate</code>
| datetime
| Date entered when the transaction occurred
|-
| <code>Description</code>
| string
| User entered note or description of journal being posted
|-
| <code>Status</code>
| string
| Status of the Journal Entry.
DRAFT, POSTED, DELETED, VOIDED
|-
| <code>LineAmountTypes</code>
| string
| Indicates whether line items include tax or not. 
Valid values: Exclusive, Inclusive, NoTax
|-
| <code>JournalLines</code>
| reference type
| An array of Journal lines. See below for the layout of Journal lines.
|-
| <code>TaxAmount</code>
| double
| Total tax on journal entry
|-
| <code>TaxName</code>
| string
| Tax name for the journal entry
|-
| <code>QBSyncToken</code>
| integer
| Version number of the entity.  Required for the update operation.
|-
| <code>ResponseAt</code>
| datetime
| UTC timestamp when the response is sent by the server
|-
| <code>CreatedAt</code>
| datetime
| UTC timestamp of created date of manual journal
|-
| <code>UpdatedAt</code>
| datetime
| UTC timestamp of last update to manual journal
|-
|} 

<br/>The <code>JournalLines</code> field: <code>JournalLines</code> lists all journal lines for a manual journal in the form of an array, with each journal line having following properties:
<br/>
{| class="wikitable"
|-
| Field Name
| Type
| Description
|-
| <code>Description</code>
| string
| Free form text description of journal line
|-
| <code>LineAmount</code>
| double
| Amount of journal line. This will be a positive value for a debit and negative for a credit
|-
| <code>PostingType</code>
| string
| Indicates whether journal line is a Debit or Credit. <br/>Valid values: Credit, Debit
|-
| <code>AccountCode</code>
| string
| Unique identifier of the Account associated with the journal line
|-
| <code>AccountName</code>
| string
| Name of the Account associated with the journal line
|-
| <code>TaxAmount</code>
| double
| Total tax on a journal line
|-
| <code>TaxType</code>
| string
| Tax type for the  journal line. <br/>Valid values = INPUT, OUTPUT, NONE, GSTONIMPORTS
|-
| <code>TaxName</code>
| string
| Tax name for the  journal line
|-
|}

<h1> Available API Interactions </h1>

<h2> Get all journals </h2>
The API interaction is used to get list of all the manual journals from an Accounting System.

'''Request'''
 GET api.connect.webgility.com/v1/manualjournals

'''Request data'''
 (empty) 

'''Sample response'''
 
 HTTP/1.1 200 OK
  
  {
    "ManualJournals":
     {"ManualJournalId": "842",
      "JournalDate": "2013-06-29T00:00:00", 
      "Description": "General Journal", 
      "Status": "POSTED", 
      "LineAmountTypes": "NoTax", 
      "JournalLines":[
         {
           "Description ": "test line 1", 
           "LineAmount": 100.0,
           "PostingType ": "Debit", 
           "AccountCode": "200", 
           "AccountName": "Accounts Payable", 
          },
         {
           "Description ": "test line 2", 
           "LineAmount": -85.0,
           "PostingType ": "Credit", 
           "AccountCode": "090", 
           "AccountName": "Checking Account", 
          },
         {
           "Description ": "test line 3", 
           "LineAmount": -15.0,
           "PostingType ": "Credit", 
           "AccountCode": "210", 
           "AccountName": "Unpaid Expense Claims", 
          }
      ]
      "TaxAmount": 12.0, 
      "TaxName": "Sales Tax", 
      "QBSyncToken": "1", 
      "ResponseAt": "2014-02-28T16:15:14.261",
      "CreatedAt": "2009-05-14T01:44:26.747",
      "UpdatedAt": "2013-12-26T01:04:21.707"
    }
  }

<h2> Get a journal by id </h2>
The API interaction is used to get a journal by ManualJournalId field from an Accounting System.

'''Request'''
 GET api.connect.webgility.com/v1/manualjournals/{ManualJournalId}

'''Request data'''
 (empty) 

'''Sample response'''
 
 HTTP/1.1 200 OK
  
  {
    "ManualJournal":
     {"ManualJournalId": "842",
      "JournalDate": "2013-06-29T00:00:00", 
      "Description": "General Journal", 
      "Status": "POSTED", 
      "LineAmountTypes": "NoTax", 
      "JournalLines":[
         {
           "Description ": "test line 1", 
           "LineAmount": 100.0,
           "PostingType ": "Debit", 
           "AccountCode": "200", 
           "AccountName": "Accounts Payable", 
          },
         {
           "Description ": "test line 2", 
           "LineAmount": -85.0,
           "PostingType ": "Credit", 
           "AccountCode": "090", 
           "AccountName": "Checking Account", 
          },
         {
           "Description ": "test line 3", 
           "LineAmount": -15.0,
           "PostingType ": "Credit", 
           "AccountCode": "210", 
           "AccountName": "Unpaid Expense Claims", 
          }
      ]
      "TaxAmount": 12.0, 
      "TaxName": "Sales Tax", 
      "QBSyncToken": "1", 
      "ResponseAt": "2014-02-28T16:15:14.261",
      "CreatedAt": "2009-05-14T01:44:26.747",
      "UpdatedAt": "2013-12-26T01:04:21.707"
    }
  }

<h2> Count journals </h2>
The API interaction is used to get the count of all manual journals in an Accounting System.

'''Request'''
 GET api.connect.webgility.com/v1/manualjournals/count

'''Request data'''
 (empty) 

'''Sample response'''
 
 HTTP/1.1 200 OK
  
  {
    "count": 120
  }
