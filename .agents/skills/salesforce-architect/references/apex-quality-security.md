# Apex quality, security, and bulk safety

Read this reference when Apex queries or mutates data, runs in a user-facing
context, processes collections, performs callouts, or starts asynchronous work.
For access across Flow, UI, metadata, and reporting, also use
[security.md](security.md).

## Sharing

Use project conventions when they are explicit. Otherwise start with:

| Type | Default |
|---|---|
| Controller | `with sharing` |
| Invocable action | `with sharing` |
| REST resource | `with sharing` or `inherited sharing` |
| Trigger handler | `with sharing` or `inherited sharing` |
| Service | `with sharing` or `inherited sharing` |
| Domain | `with sharing` or `inherited sharing` |
| Selector | `with sharing` |
| DTO | Usually no sharing modifier |

Use `without sharing` only when system-level record access is an explicit
requirement. Document the reason close to the declaration.

Sharing controls record access, not object- or field-level permissions.

## CRUD and field-level security

For user-facing Apex, choose and apply a deliberate object- and field-security
strategy. Depending on the contract and project convention, this can include
explicit user-mode database operations or `Security.stripInaccessible(...)`
with access checks appropriate to the contract. Check the class's API version:
database-operation defaults and supported security clauses can change by
version. Do not prescribe `WITH SECURITY_ENFORCED` for new code; it is not
supported at API 67.0 and later. See the
[Summer '26 Apex changes](https://developer.salesforce.com/blogs/2026/06/the-salesforce-developers-guide-to-the-summer-26-release).

Do not silently omit CRUD/FLS handling in LWC, Experience Cloud, REST, or other
user-boundary code unless the requirement explicitly calls for system-context
behavior. Preserve intentional system-context behavior in triggers and
automation rather than applying a user-context rule mechanically.

## Bulk safety

- Accept collections for trigger-related logic.
- Collect IDs in sets and use maps for joins.
- Query once per needed record shape, outside loops.
- This includes methods called from loops: inspect the call path for hidden
  SOQL, DML, enqueueing, and event publication.
- Accumulate records and perform DML outside loops.
- Avoid repeated nested scans over growing collections. Pre-index one side
  with a map or set when the work would otherwise grow quadratically; a small,
  bounded nested loop can be clearer and is acceptable.
- Handle null and empty inputs without unnecessary queries or DML.
- Avoid one asynchronous job, event, or callout per record unless a platform
  contract requires it and limits have been considered.
- Design for the largest platform batch the entry point can deliver.
- For a sizeable read that fits one transaction but risks heap pressure, use a
  SOQL `for` loop instead of first materializing every row in a list. Keep
  queries and DML out of its body and called methods. For work beyond one
  transaction, evaluate Batch Apex or cursors with chained Queueables using
  [Apex language features](apex-language-features.md).

## Reusable values and documentation

- Keep reusable compile-time values in an existing `Constants` Apex class,
  scoped by business area where the project has several domains. Create the
  class when the first shared constant is introduced. Do not put mutable
  operational settings, translated text, record IDs, or values with a
  deployment lifecycle there; use the appropriate configuration mechanism.
- Use ApexDoc comments on public APIs and non-obvious contracts. Summarize
  purpose, document meaningful parameters and returns, and include `@throws`
  where a caller needs to handle a defined failure. Use `@see`, `@example`,
  `@since`, `@version`, or `@author` only when useful and maintained by the
  project. Explain intentional `without sharing` access close to the class.
- Do not add verbose comments to self-explanatory private methods or repeat
  the implementation line by line.

## Transaction behavior

- Make partial-success behavior explicit when using `Database` methods with
  `allOrNone=false`.
- Do not catch exceptions only to suppress them. Translate known failures at
  the correct boundary and preserve useful diagnostics for unexpected ones.
- Keep callouts and DML ordering compatible with platform transaction rules.
- Make recursion and re-entry controls specific to the operation; avoid global
  static flags that incorrectly suppress valid work in later chunks.

## Review checks

```text
[ ] Sharing behavior is intentional.
[ ] CRUD/FLS behavior matches the entry point and requirement.
[ ] SOQL, DML, enqueueing, and event publication are outside record loops.
[ ] Null, empty, single-record, and bulk inputs are safe.
[ ] Failure and partial-success behavior is explicit.
[ ] No layer performs work owned by another layer without a clear reason.
```
