# Per-object automation settings

Establish this baseline during Salesforce implementation work and use it for
Apex triggers, record-triggered Flows, and validation rules. It gives
administrators a deliberate way to suspend an object's record automation during
operations such as data loads. Preserve an existing equivalent mechanism and
its semantics when one is already in use.

## Establish the configuration

- Inspect the target org and source for an existing automation control. If none
  exists, create the `AutomationSetting__mdt` custom metadata type with an
  `Is_Active__c` checkbox and a record for each object in the org inventory.
  Default records to active. Explicitly set inactive only for objects whose
  automation is intentionally suspended.
- Store the exact object API name in a text field such as
  `Object_API_Name__c` when it cannot be represented by a valid custom metadata
  record DeveloperName. For example, `My_Custom_Object__c` may be stored in
  this field while its metadata record has a valid stable key. Map each object
  to exactly one record; do not rely on the label for programmatic identity.
- When the org cannot be inspected, add records for affected objects that can
  be established from source and report that the org-wide inventory remains
  unverified. Do not guess the other objects or claim full coverage.
- Keep the metadata type and records deployable and administrator editable in
  the intended org or package. Confirm permissions and manageability before
  promising an operational switch.
- Define missing-record behavior as active, so an omitted configuration record
  does not silently disable automation. Test both configured and missing cases.

Example inventory entries:

| Record key | `Object_API_Name__c` | `Is_Active__c` |
|---|---|---|
| `Account` | `Account` | `true` |
| `My_Custom_Object` | `My_Custom_Object__c` | `false` only during an intentional pause |

## Check before record processing

- An Apex trigger checks the relevant object's setting before dispatching to
  its handler. If inactive, it exits before business rules, queries, DML,
  events, or jobs. Centralize the lookup if several triggers need it, while
  keeping the check bulk-safe.
- A record-triggered Flow retrieves its object's setting at the start, then
  uses a Decision to end immediately when inactive. Do not reference custom
  metadata directly in the Flow trigger's entry criteria formula; Salesforce
  documents an error with that pattern. Treat no matching record as active.
- A validation rule gates its existing error condition with the appropriate
  `Is_Active__c` value using the `$CustomMetadata` reference to the specific
  record. Verify that record is deployed, and test the rule in both states.
- Apply the switch to the intended object automation only. If a service is
  called from another entry point, do not let a trigger-specific bypass erase
  its independent business behavior.
- When establishing the baseline, inventory existing record-triggered
  automation on affected objects and update each relevant path. An ungated
  Flow or validation rule means the object switch does not provide a complete
  bypass; report that gap rather than claiming it does.

Disabling validation and automation can admit data that the normal application
would reject. Document the operator, reason, duration, recovery procedure, and
post-load checks when an object is turned off. Reactivation should be explicit.

## Verify

- With the setting active, the original behavior still runs.
- With it inactive, each relevant trigger, Flow, and validation rule skips its
  own processing while unrelated automation continues.
- With no record, behavior follows the defined active default.
- Bulk operations do not perform one metadata lookup per record.
- Deployment contains the type, field, object records, and all references.

Salesforce documents [custom metadata in validation rule formulas](https://help.salesforce.com/s/articleView?id=sf.custommetadatatypes_validation_rules.htm&language=en_US&type=5)
and the [Flow entry-criteria limitation](https://help.salesforce.com/s/articleView?id=004052059&language=en_US&type=1).
