# Apex language and data-access features

Use this reference when a feature benefits from large-result processing,
record-type picklists, multiline content, or concise null handling. Check the
target class API version, org release, and official GA status before selecting
a newer feature. If any capability below is not GA in the target environment,
use a GA alternative.

## Large result sets

- A SOQL `for` loop streams query results in internal chunks and can reduce
  heap use when a normal query would materialize too many records. It does not
  remove SOQL row or transaction limits. Do not issue a query or DML for each
  record in the loop body or a method it calls.
- For work spanning transactions, compare Batch Apex with Apex Cursors plus
  chained Queueables. Salesforce lists Apex Cursors as GA from API 66.0;
  confirm that the target org supports them.
  Use `Database.getCursor()` or `Database.getCursorWithBinds()` and
  `Cursor.fetch(position, count)` when flexible chunk size, traversal, or
  per-chunk control matters. Carry the cursor and next position between jobs;
  define ordering, retries, idempotency, expiration, and progress tracking.
- A cursor is not a governor-limit bypass. Each `fetch()` uses a SOQL query,
  and fetched rows count against the transaction's query-row limit. Check
  cursor-specific limits as well, and size each Queueable transaction to stay
  within all limits. Batch Apex may remain the simpler choice for a standard
  one-pass job.

See Salesforce's [Apex Cursors guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_cursors.htm)
and [Spring '26 developer release guide](https://developer.salesforce.com/blogs/2026/01/developers-guide-to-the-spring-26-release).

## Record-type picklists

- When Apex needs values for a specific record type, consider
  `ConnectApi.RecordUi.getPicklistValuesByRecordType(objectApiName, recordTypeId)`
  only after confirming GA and API support in the target org. Inspect the
  returned collection for the requested field, default, and dependent-value
  relationships.
- For an LWC that only needs picklist data, prefer the supported UI API wire
  adapters where they meet the requirement; an Apex bridge adds a server
  contract and test surface.

See Salesforce's [Spring '26 developer release guide](https://developer.salesforce.com/blogs/2026/01/developers-guide-to-the-spring-26-release)
and [LWC picklist adapter](https://developer.salesforce.com/docs/platform/lwc/guide/reference-wire-adapters-picklist-values-record.html).

## Strings and null handling

- In API 67.0 or later, after confirming GA in the target org, use triple
  single-quoted literals (`'''`) when a multiline SOQL fragment, JSON
  example, email, or payload is clearer than concatenation. Line breaks and
  indentation become part of the value; verify exact output when whitespace
  matters.
- After confirming GA and API support, use `String.template()` with named
  `${name}` placeholders when dynamic values make a multiline string clearer.
  It formats values as text; use SOQL bind variables for queries and a JSON
  serializer for structured payloads rather than treating string interpolation
  as escaping or validation.
- Use `??` for a simple null fallback when it improves readability. Keep
  explicit conditional logic when null, false, and empty values have distinct
  meanings.

See Salesforce's [Summer '26 Apex changes](https://developer.salesforce.com/blogs/2026/06/the-salesforce-developers-guide-to-the-summer-26-release).
