# Objects, fields, and data-model metadata

Model business concepts and their lifecycle before choosing metadata. Apply
[naming conventions](naming-conventions.md) and the project's vocabulary to
identifiers and user-facing labels.

## Reuse and ownership

- Inspect related standard, custom, and managed-package objects and fields.
  Compare meanings and behavior before creating a similar component.
- Reuse standard capabilities when their semantics fit; do not overload an
  unrelated standard field merely to avoid a custom field.
- Define what one record represents, its lifecycle, owner, source of truth,
  business key, expected volume, and retention needs.
- Separate operational records from deployable configuration when deciding
  between an object, custom metadata, or another configuration mechanism.
- Identify consumers: automation, UI, integrations, reports, and imports.
  Preserve established API contracts unless migration is within scope.

Salesforce's [objects and fields introduction](https://trailhead.salesforce.com/data_modeling/objects_intro)
provides the underlying model and field-type distinctions.

## Field semantics

- Choose a type that expresses the value: date versus timestamp, numeric
  quantity versus textual identifier, currency versus general number.
- Define precision, scale, length, units, timezone expectations, blank
  behavior, defaults, and whether a value is measured or derived.
- Use a formula for an appropriate live derivation; use stored values when
  the requirement needs a snapshot or independently maintained state.
- For picklists, define stable API values, readable labels, restrictions,
  defaults, dependencies, and record-type availability.
- Reuse a global value set when the values have shared meaning and ownership;
  identical current labels alone do not establish that.
- Consider filtering, aggregation, and integration requirements before
  choosing multi-select picklists or large unstructured text.
- Define external IDs and uniqueness from business matching requirements;
  neither substitutes for a complete deduplication policy.
- Add descriptions and useful help text. Explain special semantics or
  constraints where a label cannot communicate them.

## Relationships and record types

- Choose lookup or master-detail from ownership, independent existence,
  sharing, required-parent, deletion, reparenting, and aggregation needs.
- Use junction records when the relationship itself has attributes or
  lifecycle; avoid repeated fields representing a growing related list.
- Evaluate relationship and ownership concentration when volume or
  concurrent updates could create contention.
- Review relationship changes for sharing, roll-up, deletion, and report
  consequences. A relationship conversion is a behavioral migration.
- Introduce record types for meaningful business-process, layout, or
  picklist distinctions; a simple classification may only need a field.
- Include record-type availability, defaults, picklist values, and layout
  assignments in the feature's dependency review.
- Record-type assignment is not a record visibility security boundary.

Check [relationship considerations](https://help.salesforce.com/s/articleView?id=platform.relationships_considerations.htm&language=en_US)
and [record-type access](https://help.salesforce.com/s/articleView?id=sf.permissions_record_type_access.htm&language=en_US).

## Integrity, access, and reporting

- Distinguish universally required fields, conditional validation, and
  page-specific required input. UI requirements do not protect every
  integration or data-load path.
- Give each validation rule a clear invariant, actionable error, and
  intentional handling of existing incomplete records.
- Gate record validation rules through the applicable per-object
  [automation setting](automation-settings.md) so an intentional pause is
  consistent with Apex triggers and record-triggered Flows.
- Evaluate validation alongside defaults and automation to prevent rules
  from making legitimate transitions impossible.
- Include object/field permissions and sharing changes where required.
  Layout placement or hidden UI controls do not establish data security.
- Consider sensitivity, audit/history needs, and exposure through formulas,
  roll-ups, report fields, and integration outputs. Apply [security.md](security.md).
- Ensure required custom objects allow reporting and report types expose
  needed fields and relationships. Follow [reports-dashboards.md](reports-dashboards.md)
  when the task includes building or changing reporting assets.
- Check reporting grain: related rows can multiply a parent's contribution
  to counts and sums. Test reports affected by relationship changes.

See [required-field enforcement scopes](https://help.salesforce.com/s/articleView?id=000003107&language=en_US)
and Salesforce's [layered access model](https://help.salesforce.com/s/articleView?id=xcloud.security_user_access_overview.htm&language=en_US).

## Migration and verification

- Before renaming, deleting, changing type, narrowing length, introducing
  uniqueness, or requiring values, assess existing data and dependencies
  in formulas, automation, UI, integrations, and analytics.
- Plan sequencing, backfill, reconciliation, recovery, and consumer changes.
  Deployed definitions alone do not prove existing data is valid.
- For risky conversions, evaluate a replacement field and consumer migration
  instead of relying on an in-place conversion.
- Verify representative create/update/import behavior, invalid inputs,
  relevant user permissions, relationships, and downstream reports.
- Review source-format metadata and related deployment dependencies;
  preserve unrelated fields and settings when changing an object.
  Follow [testing and delivery](testing-delivery.md) for shared checks.

Review [field-type conversion considerations](https://help.salesforce.com/s/articleView?id=platform.notes_on_changing_custom_field_types.htm&language=en_US)
before changing an existing field's type.
