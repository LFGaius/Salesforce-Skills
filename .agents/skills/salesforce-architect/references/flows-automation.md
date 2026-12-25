# Flows and automation

Choose automation around the business outcome, existing execution paths,
transaction requirements, volume, and the team responsible for maintenance.
Neither Flow nor Apex is mandatory for every requirement. Apply
[naming conventions](naming-conventions.md) to Flow and resource identifiers.

## Discover and choose

- Inspect active and relevant draft Flows, Apex triggers, invocable actions,
  validation rules, approvals, scheduled work, and legacy automation.
- Identify which entry points can change the same fields or related records.
  Record the triggering event, qualifying transition, expected effects,
  consistency needs, failure behavior, and owner of each business rule.
- Reuse coherent implementations when extending them fits their purpose.
  Treat migration or consolidation as explicit scope, not an incidental rewrite.
- Use formulas, defaults, or validation rules when they directly express the
  requirement without an automation process.
- Use Flow for suitable declarative orchestration and guided user interaction.
  Use Apex when complexity, transaction control, performance, supported events,
  or existing architecture make it the better fit.
- Use Flow with invocable Apex when Flow can own orchestration and a bounded,
  reusable operation benefits from code. Define collection inputs, output
  mapping, errors, security behavior, and transaction boundaries.
- Consider automation density and cumulative transaction cost, not merely
  the number of elements in the proposed Flow.
- Prefer a coherent record-triggered entry mechanism per object. If Flow and
  Apex already coexist, map their interactions before changing ownership.
- Do not interpret coherent ownership as requiring one enormous Flow.
  Keep processes focused and define ordering where execution depends on it.

Use Salesforce's [record-triggered automation decision guide](https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered)
to verify current capabilities and selection considerations.

## Execution and collections

- Prefer before-save updates for changes confined to the triggering record
  when the needed values and operations are available in that context.
- Use after-save work for effects that require the saved record or related
  records; after-save does not by itself mean after the transaction commits.
- Verify available elements for the Flow type. In particular, do not assume
  before-save record-triggered Flows can call invocable Apex.
- Define create versus update behavior, entry conditions, and meaningful
  field transitions using current and prior values where applicable.
- Make repeat execution harmless where possible. Avoid repeatedly updating
  a record whose intended values are already correct.
- Analyze related-object automation for cycles; an individually safe Flow
  can still form a recursive chain with other automation.
- Gather and transform collections, then query or persist in groups.
  Keep Get/Create/Update/Delete Records and external calls outside loops.
- For record-triggered Flows, check the [automation setting](automation-settings.md)
  at the start of each independent path. Use Get Records by `Object_API_Name__c`
  and a Decision. Continue when no record matches. Keep custom metadata out
  of the trigger's entry criteria formula.
- Retrieve only needed records and fields; handle no matches, multiple
  matches, nulls, duplicates, and empty collections deliberately.
- Do not hard-code org-specific record IDs or assume natural query ordering.
- Use asynchronous or scheduled paths when delayed consistency is acceptable,
  with a defined retry, duplicate-handling, and monitoring plan.

Apply relevant [Flow Builder best practices](https://help.salesforce.com/s/articleView?id=sf.flow_prep_bestpractices.htm&language=en_US)
and verify [before-save capabilities](https://help.salesforce.com/s/articleView?id=sf.flow_concepts_trigger_record.htm&language=en_US).

## Boundaries, security, and failures

- Give subflows a clear purpose and explicit input/output contract.
  Extract meaningful reuse or complexity rather than every small decision.
- Inspect the actual execution context of the launch method, subflows,
  and Apex actions; do not assume every Flow enforces user permissions.
- Scope system-context operations to their business need and validate
  user-supplied identifiers before privileged work. Apply [security.md](security.md).
- Define whether failure blocks the transaction, allows partial completion,
  or schedules recovery. A fault connector must not silently turn failure
  into success.
- Provide useful user messages and diagnostic context without exposing
  protected values or raw internal errors.
- For screen Flows, address accessibility, input validation, cancellation,
  back navigation, repeat submissions, and already-committed operations.
- Record screen, wait, asynchronous, and callout transaction boundaries
  when they affect rollback or business consistency.

Check [Flow run context](https://help.salesforce.com/s/articleView?id=sf.flow_distribute_context.htm&language=en_US)
and the [form-building decision guide](https://architect.salesforce.com/docs/architect/decision-guides/guide/build-forms).

## Verification and delivery

- Exercise successful, skipped, failure, and boundary paths with explicit
  expected outcomes, including relevant restricted-user behavior.
- Test representative bulk transactions through the real triggering path,
  including other automation; one debug interview does not prove bulk safety.
- Use supported automated Flow tests and isolated data where available.
  Verify support for the target release and Flow type.
- Use Apex tests exercising Flow or documented manual checks for gaps;
  do not invent coverage claims from unsupported testing mechanisms.
- Identify deployment dependencies, the intended active version, and any
  migration or deactivation required to prevent duplicate execution.
  Follow [testing and delivery](testing-delivery.md) for shared checks.

Consult the current [automated Flow testing documentation](https://help.salesforce.com/s/articleView?id=platform.automate_flow_test_record_data_cloud_triggered.htm&language=en_US).
