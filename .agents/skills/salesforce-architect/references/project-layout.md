# Salesforce source layout

Read this reference when creating or moving metadata. Apply
[naming-conventions.md](naming-conventions.md) to component identities.

## Use the project's source format

Inspect `sfdx-project.json`, package directories, source behavior options,
existing files, and ignore rules. Preserve the project's supported Salesforce
DX format; metadata types have different directory and decomposition rules.

Illustrative locations beneath one package's `main/default/`:

| Metadata | Source location |
|---|---|
| Apex classes and tests | `classes/LoanApprovalService.cls` and adjacent `.cls-meta.xml` |
| Apex triggers | `triggers/LoanApplicationTrigger.trigger` and adjacent `.trigger-meta.xml` |
| Custom object | `objects/Loan_Application__c/Loan_Application__c.object-meta.xml` |
| Custom field | `objects/Loan_Application__c/fields/Approval_Status__c.field-meta.xml` |
| Flow | `flows/LoanApplication_AfterSave_NotifyReviewer.flow-meta.xml` |
| LWC | `lwc/loan_application_summary/` with matching bundle files |
| Aura | `aura/loanApplicationWorkspace/` with framework bundle resources |
| Permission set | `permissionsets/LoanApplication_Reviewer.permissionset-meta.xml` |
| Reports | `reports/<folder>/<report>.report-meta.xml` plus folder metadata |
| Dashboards | `dashboards/<folder>/<dashboard>.dashboard-meta.xml` plus folder metadata |

The table is illustrative, not an instruction to create a full component set.
Use retrieved examples, supported generators, or current metadata documentation
for types not shown. Do not infer a filename by appending `-meta.xml` to every
developer name: bundles, child metadata, and aggregates differ.

## Flat Apex policy

- Put new Apex classes and tests directly under the owning package's
  `classes/`; do not add layer, feature, or test subfolders.
- Keep source and metadata sidecars together. Names and dependencies express
  the architecture; a layer directory does not enforce an Apex boundary.
- Preserve existing paths during ordinary edits. Flatten existing classes
  only when reorganization is in scope; new classes still use the flat layout.
- During an authorized migration, move paired files, check duplicate class
  identities, update path-based tooling, and validate the resulting metadata.
- Keep triggers in `triggers/`. Do not apply flat Apex placement to object
  child metadata, LWC/Aura bundles, or reports/dashboard folders.

## Packages and moves

Use existing package boundaries. Introduce another package only when ownership,
dependencies, or deployment lifecycle justify it; a directory alone does not
create namespace isolation.

A local move may alter a metadata identity, especially for folder-based types.
Inspect dependencies and deployment behavior before renaming or moving reports,
dashboards, fields, Flow, or components. Do not implicitly generate destructive
changes or remove deployed components as part of a source tidy-up.

See the [Salesforce source-format handbook](https://github.com/forcedotcom/source-deploy-retrieve/blob/main/HANDBOOK.md)
and [LWC folder rules](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-folder).
