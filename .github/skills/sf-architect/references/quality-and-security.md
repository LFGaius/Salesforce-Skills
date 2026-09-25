# Quality, security, and bulk safety

Read this reference when Apex queries or mutates data, runs in a user-facing
context, processes collections, performs callouts, or starts asynchronous work.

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
`WITH USER_MODE`, user-mode database operations, `WITH SECURITY_ENFORCED`, or
`Security.stripInaccessible(...)`.

Do not silently omit CRUD/FLS handling in LWC, Experience Cloud, REST, or other
user-boundary code unless the requirement explicitly calls for system-context
behavior. Preserve intentional system-context behavior in triggers and
automation rather than applying a user-context rule mechanically.

## Bulk safety

- Accept collections for trigger-related logic.
- Collect IDs in sets and use maps for joins.
- Query once per needed record shape, outside loops.
- Accumulate records and perform DML outside loops.
- Handle null and empty inputs without unnecessary queries or DML.
- Avoid one asynchronous job, event, or callout per record unless a platform
  contract requires it and limits have been considered.
- Design for the largest platform batch the entry point can deliver.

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

