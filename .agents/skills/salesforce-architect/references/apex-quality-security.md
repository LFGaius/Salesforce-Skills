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

Sharing declarations govern record access. Object and field permissions
depend on the database access mode and any explicit checks.

## Database access, CRUD, and field-level security

Check the API version of the class or trigger that performs each operation.
Database operations default to system mode through API 66.0 and user mode
from 67.0. Triggers have an implicit `without sharing` context. A user-mode
operation still enforces sharing, including inside a trigger.

Trace the path through handlers, services, and selectors. Set the access
mode explicitly at each query and write where supported.

| Required access | SOQL | DML | Supported Database methods |
|---|---|---|---|
| Enforce user sharing, CRUD and FLS | `WITH USER_MODE` | `update as user records;` | `AccessLevel.USER_MODE` |
| System access for a documented operation | `WITH SYSTEM_MODE` | `update as system records;` | `AccessLevel.SYSTEM_MODE` |

- In system mode the class's sharing context governs record access. Check
  sharing separately when a process needs records outside the user's access.
  Limit elevated operations to their intended callers and fields.
- For user-facing code, use user mode or enforce the required checks explicitly.
  Use `Security.stripInaccessible(...)` when the contract permits omitting
  inaccessible fields. Handle any removed fields needed for the operation.
- Before changing API versions, test with a restricted user through both
  automation and any shared UI or API paths. Check required writes and denied
  access. `WITH SECURITY_ENFORCED` no longer compiles at API 67.0 and later.

See Salesforce's [database access modes](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-enforce-usermode.html),
[sharing and trigger context](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-keywords-sharing.html),
and [versioned security defaults](https://developer.salesforce.com/docs/platform/lwc/guide/apex-security).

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
