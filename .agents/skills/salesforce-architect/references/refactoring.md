# Salesforce architecture review and refactoring

Use for reviewing or restructuring an existing Salesforce solution. Distinguish
a review request from authorization to implement or deploy its recommendations.

## Establish the behavior and dependencies

Inspect the affected model, active automation, relevant drafts, Apex, UI,
permissions, integrations, reports, and tests. Identify the current business-rule
owner and the data/permission context at each boundary.

Report findings by impact: evidence and location, observable problem, affected
users or consumers, and the smallest correction. Distinguish demonstrated
defects from conventions and possible risks. Do not assume local source contains
every active org dependency.

## Choose an incremental change

- Preserve API identities and behavior unless migration is in scope.
- Move one responsibility at a time and establish acceptance checks first.
- For a Flow/Apex ownership change, map ordering and re-entry, migrate behavior,
  and account for activation/deactivation so both implementations do not run.
- For field/relationship changes, inspect existing data, consumers, report
  types, access, and necessary backfills before changing the definition.
- For UI extraction, preserve public properties, events, targets, and consumers.
- For reporting changes, preserve metric definitions, source dependencies,
  folder access, and intended running-user behavior.
- Keep unrelated style changes and folder migrations out of feature fixes.

Use [testing-delivery.md](testing-delivery.md) for verification and rollout.
Use [project-layout.md](project-layout.md) for the flat Apex policy; other
metadata retains its own source structure.

## Apex-specific improvements

When Apex is the selected owner, use [apex-architecture.md](apex-architecture.md):

- Keep triggers and boundary adapters thin.
- Extract object rules into domains when there is enough behavior to justify one.
- Put business-process orchestration and DML coordination in services.
- Centralize reusable SOQL in selectors; avoid adding wrappers without purpose.
- Use DTOs at meaningful boundaries and preserve public contracts.
- Keep dependency direction explicit and prevent circular layer dependencies.

## Problems to look for

- The same rule implemented independently in Flow, Apex, and UI.
- Parallel automation entry paths with unclear ordering or repeated side effects.
- UI-only validation or hidden controls being treated as security.
- Broad helpers, fat controllers/triggers, and layers with no responsibility.
- Domains doing cross-object orchestration, or selectors applying business rules.
- Hard-coded org IDs, endpoint credentials, or environment-specific assumptions.
- New objects or fields duplicating existing business concepts.
- Reports counting repeated join rows as unique entities or summing repeated
  parent values; dashboards using a broader running user without design intent.
- Test coverage or successful deployment being presented as proof of the
  complete user-facing or numerical outcome.
