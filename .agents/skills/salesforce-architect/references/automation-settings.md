# Per-object automation settings

Administrators can pause an object's record automation during operations such
as data loads. Check the switch only in Apex triggers, record-triggered Flows,
and validation rules. Keep handlers, domains, services, selectors, and
controllers independent of the switch so other callers retain their behavior.

## Scope

- Inspect source and the target org when available. Reuse an equivalent
  control and preserve its semantics. The convention below applies when
  establishing `AutomationSetting__mdt`.
- For a feature, configure only affected objects and gate the automation
  being added or changed. Identify other paths that would still run during
  a pause. Report gaps and leave unrelated automation in place.
- For an explicitly requested org-wide rollout, inventory the objects,
  create a record for each, and cover each applicable entry point. If org
  access is unavailable, use only confirmed source metadata and report
  the inventory and coverage as unverified.

## Establish the configuration

- Create the custom metadata type if absent. Require the text field
  `Object_API_Name__c` on every record, including standard objects. Store the
  exact object API name with its namespace and suffix where applicable.
  When migrating existing records, populate and verify names before enforcing
  the requirement or switching lookups.
- Map each affected object to exactly one record with a stable, valid `DeveloperName`.
  Check for duplicate object mappings and key collisions before deployment.
  Preserve existing keys used by formulas.
- Default the `Is_Active__c` checkbox to true for new records. Preserve any
  intentional pause when updating existing records.
- Keep the metadata type and records deployable and administrator editable in
  the intended org or package. Confirm permissions and manageability before
  promising an operational switch.

| Record `DeveloperName` | `Object_API_Name__c` | `Is_Active__c` |
|---|---|---|
| `Account` | `Account` | `true` |
| `Opportunity` | `Opportunity` | `true` |
| `Loan_Application` | `Loan_Application__c` | `false` during an intentional pause |

## Check before record processing

- **Apex trigger** — Match `Object_API_Name__c` once per trigger invocation.
  Skip handler dispatch only when a matching record is inactive. A shared
  lookup helper can serve multiple triggers.
- **Record-triggered Flow** — Start each independent path with Get Records
  filtered by `Object_API_Name__c`. Use a Decision to end the path only when
  a record was found and `Is_Active__c` is false. Keep custom metadata out of
  the Start element's entry criteria formula.
- **Validation rule** — Wrap the complete existing error condition in
  `AND()` with the checkbox on the specific record. The formula references
  the record's `DeveloperName` directly. Include that record in the deployment
  or verify it already exists in the target org.

For example, Apex and Flow match `Object_API_Name__c = 'Loan_Application__c'`.
A validation rule on that object reads the same record by its key
`Loan_Application`. This example rejects a nonpositive requested amount
when automation is active.

```text
AND(
    $CustomMetadata.AutomationSetting__mdt.Loan_Application.Is_Active__c,
    Requested_Amount__c <= 0
)
```

Disabling validation and automation can admit data that the normal application
would reject. Document the operator, reason, duration, recovery procedure, and
post-load checks when an object is turned off. Reactivation should be explicit.

## Verify

- With the setting active, the original behavior still runs.
- With it inactive, each relevant trigger, Flow, and validation rule skips its
  own processing while unrelated automation continues.
- With no match, Apex and Flow continue as active. Treat lookup faults
  separately. For validation rules, flag a missing referenced record as a
  deployment dependency that must be resolved.
- Exercise bulk operations and check for lookups inside record loops.
  Verify the type, both fields, and records in the target deployment.
  Confirm each formula references the same record Apex and Flow retrieve.

Salesforce documents [custom metadata in validation rule formulas](https://help.salesforce.com/s/articleView?id=sf.custommetadatatypes_validation_rules.htm&language=en_US&type=5)
and the [Flow entry-criteria limitation](https://help.salesforce.com/s/articleView?id=004052059&language=en_US&type=1).
