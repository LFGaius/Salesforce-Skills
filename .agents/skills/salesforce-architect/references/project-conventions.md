# Adapting the skill to a project

Use a small project conventions document to override reusable defaults. First
look for applicable `AGENTS.md`, an existing standards document, or a path named
by the user. A repository may use `docs/salesforce-conventions.md`; this filename
is optional. Do not create a new policy document during every feature task.

## Resolve and apply

- Read explicit guidance, then inspect representative metadata of the affected
  family. Record meaningful assumptions in the task response when evidence is
  thin or conflicting.
- Treat missing settings as unspecified, not as permission to invent company
  prefixes, org names, ownership, or business vocabulary.
- Follow [naming-conventions.md](naming-conventions.md) for precedence and
  fallback names. Language and platform validity requirements still apply.
- Use a project's documented overrides consistently; retain established public
  identities unless migration is part of the work.
- Update a conventions document when requested to establish or maintain project
  standards. Prefer that document over editing the reusable skill for every
  client. Link it from existing project guidance when useful and in scope.

## Compact profile to adapt

The following is a starting set of choices, not a required new file or a complete
corporate policy. Include only settings with a practical effect on the project.

| Setting | Skill fallback / what to record |
|---|---|
| Vocabulary and abbreviations | Business terms used in existing metadata; document approved abbreviations |
| Component prefixes | None unless the project defines a purpose and scope |
| Metadata naming | Family-specific patterns in naming-conventions.md |
| Labels and language | Readable business labels; record locale/translation needs |
| LWC bundles | snake_case for new bundle and primary-file names |
| Existing LWC/Aura identities | Preserve unless a migration is requested |
| Apex role names and acronym casing | Service, Domain, Selector, DTO, etc.; adapt to coherent project usage |
| Apex placement | Flat classes directory within each package |
| Other source layout | Metadata-native structure and project source behavior options |
| Flow naming and ownership | Purpose/type-based names; document the owner of each business process |
| Packages and API versions | Actual project configuration and component versions |
| Access model | Intended user/system context and permission ownership for each capability |
| Reporting definitions | Metric grain, date/currency conventions, report/dashboard folders and audience |
| Verification and delivery | Existing tests, environments, deployment/activation workflow |

When documenting an override, give its scope, rule, and a valid example.
For example: “New Lending LWC bundles use snake_case:
`loan_application_summary`; existing bundles retain their names.” Document
intentional exceptions so the next feature does not create a competing standard.
