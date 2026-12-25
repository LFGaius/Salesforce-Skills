---
name: salesforce-architect
description: Design, implement, and review Salesforce solutions across objects, fields, Flow, Apex, LWC, Aura, security, configuration, integrations, native reports, dashboards, and related metadata. Use for Salesforce architecture, adaptable naming conventions, testing, and source changes; not for unrelated analytics or generic web dashboards.
---

# Salesforce Architect

Design maintainable Salesforce solutions by giving each business rule a clear
owner and choosing the platform capabilities that fit the requirement.

## Shared principles

- Inspect existing metadata and automation before adding a competing solution.
- Choose the simplest approach that satisfies behavior, security, volume,
  transaction, reporting, and maintenance requirements.
- Use only generally available Salesforce features. Never select or implement
  a Beta, Pilot, Developer Preview, or Experimental feature. Before using a
  release-sensitive capability, confirm its GA status in current official
  Salesforce documentation and its availability in the target org and API
  version. Documentation of a feature alone does not establish GA. If status
  is unclear or sources conflict, use a confirmed GA alternative.
- Keep business-rule ownership explicit across validation, Flow, Apex, and UI.
  An Apex service is one possible owner, not a requirement for every process.
- When adding or changing record automation, use the existing per-object
  control or establish `AutomationSetting__mdt` for the affected objects.
  Check it only in Apex triggers, record-triggered Flows, and validation rules
  in scope. Treat an org-wide rollout as a separate task.
- Resolve naming from project guidance and representative metadata, with the
  defaults in this skill filling gaps. Recommend snake_case for new LWC bundle
  names; preserve existing public identities unless migration is requested.
- Keep new Apex classes and tests directly under their package's `classes/`.
  Other metadata follows its own source format, including component bundles,
  object child metadata, and report/dashboard folders.
- Make access, failure handling, collection processing, and verification part
  of the design. Add only layers and abstractions with a real responsibility.

## Working method

1. Establish the business outcome, affected users, data, entry points, scale,
   and acceptance criteria. For reporting, establish metric definitions too.
2. Inspect relevant source, project conventions, API versions, dependencies,
   permissions, automation, tests, and GA status of candidate features. Use
   org inspection when available and relevant; do not invent metadata or
   assume the local project is complete.
3. Choose standard configuration, Flow, UI components, Apex, or a combination.
   Explain consequential tradeoffs; preserve coherent existing conventions.
4. Load the references below for the affected areas. Implement only the
   authorized scope, including metadata dependencies and meaningful checks.
5. Verify the business outcome at the right boundary and with representative
   users/data. Distinguish source checks from org validation and executed tests.
6. Report the resulting behavior, verification evidence, and remaining limits.
   A design/review request alone does not authorize deployment or activation.

## Capability selection

| Concern | Starting point |
|---|---|
| Data structure and constraints | Objects, fields, relationships, formulas, validation |
| Record automation or guided business process | Flow, Apex, or an explicit hybrid based on requirements |
| Custom interactive experience | LWC; preserve relevant Aura integrations |
| Component data access | Standard components and supported data services; Apex when needed |
| Reusable complex server behavior | Apex responsibilities and bulk-safe contracts |
| Authorization | Object/field permissions, sharing, permission sets, custom permissions |
| Deployable configuration and external systems | Configuration metadata, credentials, integration contracts |
| Operational reporting | Native report types, reports, dashboards, and folders |

Neither Flow-first nor Apex-first is universal. Account for existing automation,
dependency complexity, data volume, transaction semantics, and maintainers.

## Reference routing

Read only the references needed for the task; combine them for cross-feature work.

| When | Reference |
|---|---|
| Resolving or adapting project standards | [Project conventions](references/project-conventions.md) |
| Creating, reviewing, or changing names | [Naming conventions](references/naming-conventions.md) |
| Creating or moving metadata source | [Project layout](references/project-layout.md) |
| Designing objects, fields, relationships, or validation | [Data model](references/data-model.md) |
| Choosing or implementing Flow and record automation | [Flow and automation](references/flows-automation.md) |
| Setting up automation controls or changing triggers, record-triggered Flows, or validation rules | [Automation settings](references/automation-settings.md) |
| Building LWC or maintaining Aura | [UI components](references/ui-components.md) |
| Building native reports, report types, or dashboards | [Reports and dashboards](references/reports-dashboards.md) |
| Handling permissions, user data, or execution context | [Security](references/security.md) |
| Configuration, callouts, events, and external contracts | [Configuration and integrations](references/configuration-integrations.md) |
| Designing Apex responsibilities or dependencies | [Apex architecture](references/apex-architecture.md) |
| Implementing Apex entry points and jobs | [Apex patterns](references/apex-patterns.md) |
| Apex data access, transactions, or collections | [Apex quality and security](references/apex-quality-security.md) |
| Processing large Apex result sets, record-type picklists, or newer syntax | [Apex language features](references/apex-language-features.md) |
| Writing or reviewing Apex tests | [Apex testing](references/apex-testing.md) |
| Verifying behavior or delivering metadata changes | [Testing and delivery](references/testing-delivery.md) |
| Reviewing or restructuring an existing solution | [Refactoring](references/refactoring.md) |

## Completion criteria

Check only what applies: the solution meets its business outcome; names and
source layout follow the selected conventions; dependencies and access are
accounted for; existing contracts remain stable; relevant failure, volume,
user-context, and reporting cases are verified. State what could not be tested.

For release-sensitive behavior, metadata schemas, and limits, consult current
official Salesforce documentation for the target API version and org features.
Verify that every selected capability is GA in the target environment.
Reference examples are project defaults, not an exhaustive platform manual.
