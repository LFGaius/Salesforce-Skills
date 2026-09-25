# Salesforce access and execution context

Apply access design to the complete feature: data model, UI, Flow, Apex,
integration, reporting, and distribution. Start with the intended users and
operations, then identify what each execution boundary actually enforces.

## Access design

- Separate object permission, field permission, record sharing, entry-point
  access, and feature/custom permissions. One does not prove the others.
- Prefer focused permission sets and appropriate groups for additive access;
  preserve necessary profile, license, and existing project constraints.
- Include access metadata with a feature when required. An API name, layout
  assignment, record type, or hidden UI control is not a record security boundary.
- Scope privileged work to the business requirement. Validate user-supplied
  IDs, ownership, allowed transitions, and fields before privileged operations.
- Test representative allowed and denied users, including guest/external users
  when relevant. Administrator-only validation does not prove the access model.

## Execution boundaries

| Boundary | Inspect |
|---|---|
| LWC/Aura | Data API enforcement, Apex access, public inputs, exposed fields and errors |
| Flow | Type, launch method, run context, subflows and invoked Apex |
| Apex | Sharing declaration, database operation mode, component API version and CRUD/FLS handling |
| Integration | Credential principal, permission mapping, remote authorization and returned data |
| Report | Folder access plus object, field, record and report permissions |
| Dashboard | Folder access, specified running user or dynamic viewer, drill-through and subscriptions |

Flow system context with sharing does not imply that object and field permissions
are enforced. Inspect the actual launch context and validate untrusted inputs;
see [Flow security rules](https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/rules-flow.html).
For Apex details read [apex-quality-security.md](apex-quality-security.md).

## Failure and exposure

- Choose deliberate denied-access behavior: fail the operation, return a clear
  restricted result, or omit inaccessible data only when that matches the contract.
  Do not silently skip a required synchronization and report success.
- Avoid leaking protected data through formulas, roll-ups, logs, exception
  messages, exports, or integration payloads.
- Keep secrets in appropriate credential mechanisms. Custom labels, custom
  metadata, client code, and committed configuration are not secret stores.
- For reporting, inspect dashboard running users and distribution separately
  from source report permissions. Read [reports-dashboards.md](reports-dashboards.md).
- Use [testing-delivery.md](testing-delivery.md) to verify the relevant contexts
  and state clearly where org access limited security testing.
