# Testing and delivery across Salesforce

Choose verification from the behavior and metadata being changed. Reuse the
project's supported test tools. Do not demand Apex tests for an isolated report
or naming-document edit, or present an XML parse as proof of runtime correctness.

## Verification by area

| Area | Meaningful evidence |
|---|---|
| Objects and fields | Metadata/dependency validation; representative valid/invalid create, update and import behavior; permissions and affected consumers |
| Flow | Supported automated tests or reproducible checks of success, skip, fault and relevant bulk paths; correct activation and user context |
| Apex | Focused behavior tests, relevant bulk/security cases and deployment test requirements; see apex-testing.md |
| LWC | Existing lint/build/Jest checks as appropriate; UI states, events, data refresh, accessibility and actual target rendering |
| Aura | Existing harness and target-org interaction checks; component contracts and interoperability |
| Reports/dashboard | Independent reconciliation, filters, source dependencies, actual rendering/refresh and representative viewers |
| Integration | Contract and mock tests, retry/duplicate behavior; authorized environment connectivity where required |
| Permissions | Allowed/denied user scenarios at the actual entry points and data operations |

Load [apex-testing.md](apex-testing.md) only for Apex testing and
[reports-dashboards.md](reports-dashboards.md) for reporting acceptance criteria.
Check current Flow test support for the target release and Flow type. Use Apex
tests exercising Flow or documented manual checks where automated coverage is
unavailable. One Flow debug interview is not evidence of bulk safety.

## Source and dependencies

- Inspect metadata schemas, supported API versions, references, source layout,
  and required sidecars. Do not copy unsupported XML fields from another version.
- Include or verify dependencies: object fields, record types, picklist values,
  permissions, subflows, Apex actions, UI targets, labels, configuration records,
  report types, source reports, and folders as applicable.
- Keep existing unrelated fields/settings when editing a composite component.
- Use project deployment configuration and existing automation where available.
  Build a coherent dependency set rather than assuming one file is sufficient.
- Treat API-name changes, folder moves, field conversions, and removals as
  migrations. Inspect data, consumers, package constraints, and recovery options.

## Org validation and rollout

- Establish the intended target org from the task/project context. Do not assume
  a configured default is the intended deployment target.
- Perform source checks first, then validation/deployment and runtime checks as
  authorized by the task. A source change request does not automatically require
  production deployment, Flow activation, or changes to report subscriptions.
- Verify the selected Apex test level and its coverage rules when applicable;
  do not quote an overall percentage as sufficient for every deployment mode.
- Account for Flow active versions, report/dashboard running-user references,
  credential provisioning, and org-specific values in the rollout.
- For automation migrations, prevent old and new owners from both executing.
  Account for existing scheduled/paused work if its behavior would be affected.
- Verify post-deployment behavior with appropriate users and representative data.
  Avoid creating production sample records merely to claim verification.

## Handoff

State separately what changed, what was checked locally, what was validated in
an org, which tests actually ran, and what remains unverified. Include necessary
activation/configuration steps or migration limitations. Do not equate successful
deployment with correct calculations, runtime access, or UI behavior.

See the [CLI deployment reference](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html)
and [Metadata API coverage](https://developer.salesforce.com/docs/success/metadata-coverage-report/references)
for target-version capabilities and delivery requirements.
