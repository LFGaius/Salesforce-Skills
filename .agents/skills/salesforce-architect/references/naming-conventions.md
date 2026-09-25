# Adaptive Salesforce naming conventions

Keep names meaningful and consistent across metadata, code, and user-facing
labels. This reference owns naming defaults; project-specific overrides belong
in the project's conventions document, as described in
[project-conventions.md](project-conventions.md).

## Resolve the convention

1. Apply explicit user direction and applicable project or package standards.
2. Otherwise follow a coherent convention in related metadata for that family.
3. If the related area has no clear pattern, inspect representative project
   examples of the same metadata family.
4. Fill remaining gaps with the defaults below.

Inspect several examples where available; do not treat a legacy exception or
one oddly named class as a project standard. Resolve inconsistent areas using
the closest coherent pattern and state the assumption. Ask only when a material
choice remains unresolved, not for every new component.

For new LWC bundles, apply the snake_case recommendation below unless explicit
user/project guidance chooses another style. Existing camelCase bundle names
alone do not override that preference and do not need renaming.

Platform identifier rules take precedence over stylistic preferences. Preserve
existing identities during ordinary edits; applying a new convention is not
authorization for a broad rename.

## Separate labels, identities, and filenames

- Labels serve users and administrators. Use readable business language,
  appropriate singular/plural object labels, and translations where required.
- API/developer names are stable technical contracts. Avoid environment names,
  personal names, incidental ticket numbers, and routine version suffixes.
- Metadata full names, source paths, component tags, and module imports may
  encode an object, namespace, or folder in addition to the developer name.
  Use the actual metadata representation rather than guessing from the label.
- Respect each type's length, casing, character, uniqueness, and reserved-name
  rules. Do not apply LWC identifier rules to all Salesforce metadata.
- Preserve platform suffixes such as `__c`, `__mdt`, and `__e`; a custom
  relationship reference such as `Application__r` is not the field API name.
  Inspect relationship metadata rather than guessing child relationship names.
- A project prefix is a naming convention, distinct from a Salesforce package
  namespace. Do not fabricate namespace prefixes.

## Metadata defaults

These are adaptable examples, not universal Salesforce requirements. Identify
the right metadata family before selecting a pattern.

| Family | Default pattern or example |
|---|---|
| Custom object | Singular business concept: `Loan_Application__c` |
| Custom field | Business meaning: `Approval_Status__c`, `Requested_Amount__c` |
| Lookup field | Referenced concept: `Application__c`; relationship name is separate |
| Record type | Business variant: `Business_Application` |
| Picklist API value | Stable business value: `Under_Review`; label: Under Review |
| Validation rule | Rejected condition or invariant: `Require_Rejection_Reason` |
| Record-triggered Flow | `<Capability>_<Timing>_<Purpose>`: `LoanApplication_AfterSave_NotifyReviewer` |
| Screen Flow | `<Capability>_Screen_<Purpose>`: `LoanApplication_Screen_Submit` |
| Autolaunched/subflow | `<Capability>_<Purpose>`: `LoanApplication_CalculateEligibility` |
| Scheduled Flow | `<Capability>_Scheduled_<Purpose>`: `LoanApplication_Scheduled_RemindReviewers` |
| Flow element | Verb and purpose: `Get_Eligible_Reviewers`, `Assign_Approval_Status` |
| Flow resource | Meaningful value/type when useful: `eligibleReviewerIds`, `approvalThreshold` |
| LWC bundle | snake_case: `loan_application_summary` |
| Aura bundle | Existing convention; fallback: `loanApplicationWorkspace` |
| Permission set | Capability and access role: `LoanApplication_Reviewer` |
| Permission-set group | Persona: `Lending_Operations` |
| Custom permission | Capability: `Approve_Loan_Applications` |
| Custom metadata type | Configuration concept: `Approval_Policy__mdt` |
| Custom metadata record | Stable policy key: `Standard`; distinct from the type's name |
| Custom setting | Configuration concept: `Processing_Settings__c` |
| Custom label | Purpose: `LoanApplication_Submission_Success` |
| Platform event | Business fact: `Loan_Application_Approved__e` |
| Named/external credential | External system and purpose: `CreditBureau_API`, `CreditBureau_Auth` |
| Lightning page | Capability and purpose: `LoanApplication_Record_Page` |
| Layout | Clear audience/use: Loan Application Reviewer Layout; preserve object qualification |
| Quick action | Business action: `Submit_For_Review`; preserve object qualification where applicable |
| Custom report type | Primary entities: `Applications_With_Reviewers` |
| Report | Subject and breakdown: `Applications_By_Status` |
| Dashboard | Audience and purpose: `Lending_Operations_Overview` |
| Report/dashboard folder | Audience or capability: `Lending_Operations` |

Flow version and activation are separate from the Flow API name. Keep that API
name stable for routine revisions. Do not encode execution order only in a name.
For reports and dashboards, keep folder identity and component identity distinct;
preserve their qualified references and folder access during changes.

For metadata not listed, check the project's existing examples and the current
Metadata API definition. Do not apply custom-field suffixes to unrelated types.

## LWC snake_case recommendation

Use snake_case for new LWC component and API-module bundle names unless an
explicit project standard specifies otherwise. Apply it to the primary file
basenames too: `loan_application_summary.js`, `.html`, and `.js-meta.xml`.

- Template tag: `<c-loan_application_summary></c-loan_application_summary>`.
- Module specifier: `c/loan_application_summary`.
- JavaScript class: `LoanApplicationSummary`; members: `applicationId`.
- Underscores stay underscores in the tag; do not convert them into hyphens.
- Start with a lowercase letter; use alphanumerics and single underscores,
  without trailing or consecutive underscores, spaces, or hyphens.

This is the skill's preferred naming style. Salesforce permits underscores and
illustrates camelCase as another valid style. Existing bundles keep their
identities unless migration is part of the request. This recommendation does
not require changing JavaScript member casing or existing Aura names.
See [LWC folder rules](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-folder)
and [UI guidance](ui-components.md).

## Apex defaults

| Responsibility | Pattern | Example |
|---|---|---|
| Trigger | `<Object>Trigger` | `OpportunityTrigger` |
| Trigger handler | `<Object>TriggerHandler` | `OpportunityTriggerHandler` |
| UI controller | `<ObjectOrFeature>Controller` | `OpportunityBoardController` |
| Invocable action | `<BusinessAction>Action` | `SubmitApplicationAction` |
| REST resource | `<Resource>RestResource` | `ApplicationRestResource` |
| Service | `<ObjectOrBusinessProcess>Service` | `ApplicationApprovalService` |
| Domain | `<Object>Domain` | `OpportunityDomain` |
| Selector | `<Object>Selector` | `OpportunitySelector` |
| Boundary DTO | `<PurposeOrShape>DTO` | `ApprovalResultDTO` |
| Batch job | `<Purpose>Batch` | `ExpiredApplicationBatch` |
| Queueable job | `<Purpose>Queueable` | `ApplicationSyncQueueable` |
| Scheduled job | `<Purpose>Scheduler` | `ApplicationSyncScheduler` |
| Exception | `<Context>Exception` | `ApplicationApprovalException` |
| Test | `<ClassUnderTest>Test` | `ApplicationApprovalServiceTest` |
| Shared test-data utility | `<Scope>UnitTestUtils` | `ApplicationUnitTestUtils` |
| Test double | `<Dependency>Mock` or `<Dependency>Stub` | `PaymentGatewayMock` |
| Reusable constants | `Constants` or `<Scope>Constants` | `ApplicationConstants` |

Create only needed types. Prefer business-capability stems for orchestration and
object stems for object-specific rules or queries. Preserve established acronym
casing (`DTO`/`Dto`) and vocabulary (`Service`/`UseCase`) without changing
the responsibility boundaries.

## Methods, members, and tests

- Use PascalCase for Apex types and camelCase for methods/variables by default;
  use UPPER_SNAKE_CASE for constants where consistent with the project.
- Use action verbs for commands (`approveApplications`) and result-oriented
  names for queries (`selectByAccountIds`).
- Name Boolean values as predicates, collections in the plural, and maps by
  their lookup key where useful: `isEligible`, `reviewers`, `contactsByAccountId`.
- Match established test-method style. Otherwise choose a consistent behavior
  name such as `syncContactNames_updatesRelatedContacts` or
  `method_condition_expectedResult`. Capability names may suit integration tests.
- Avoid vague `Helper`, `Manager`, `Common`, `Utils`, `New`, `V2`, or
  `Impl` unless the project gives them precise meaning or a stable contract
  requires them. Framework-mandated Aura filenames are not subject to this rule.

Renames require dependency and migration analysis across code, Flow, formulas,
permissions, integrations, UI, and reports. A local filename change does not
guarantee that the old component is removed or consumers are updated.
