# Configuration and integrations

Use for configuration metadata, credentials, callouts, events, and related
integration contracts. Apply [naming-conventions.md](naming-conventions.md) and
[security.md](security.md) to the affected components.

## Choose configuration by lifecycle

- Use custom metadata for suitable deployable business configuration. Distinguish
  the type definition, its fields, and configuration records in the dependency set.
- For record automation switches, use the specific
  [AutomationSetting convention](automation-settings.md).
- Use custom settings when their hierarchy or runtime behavior meets a real
  requirement; do not substitute them mechanically for custom metadata.
- Use operational objects for mutable business records with transactional
  lifecycles, reporting, and ownership needs.
- Use custom labels for translatable user-facing text, not secrets or arbitrary
  structured configuration. Preserve label keys and translations.
- Avoid hard-coded org record IDs. Resolve configured identities or stable keys
  and make missing/ambiguous configuration behavior explicit.
- Keep environment-specific values separate from portable component identities.
  Check packaging/manageability restrictions before choosing where values live.

## External contracts and credentials

- Decide synchronous versus asynchronous interaction from latency, transaction,
  volume, and recovery requirements. Reuse the project's supported integration
  pattern before adding a second transport or authentication mechanism.
- Use named/external credentials for supported authenticated callouts. Separate
  endpoint configuration, authentication, principal access, and secret provisioning.
- Credential metadata deployment does not by itself provision usable tokens or
  all authentication material. Identify required target-environment setup without
  exporting secrets into source or logs. See [credential provisioning](https://developer.salesforce.com/docs/platform/named-credentials/guide/nc-populate-external-credentials.html).
- Define request/response schemas, validation, timeouts, error mapping, duplicate
  handling, and compatibility before implementing consumers.
- Keep public contracts stable; version only when there is a meaningful contract
  change, with a migration plan for existing callers.
- Use bounded retries for transient failures, with idempotency or deduplication
  where repeated processing could duplicate effects. Treat permanent failures
  separately and make recovery observable.

## Events and asynchronous work

- Name business events for facts that occurred and keep payloads focused on a
  clear contract. Choose Platform Events, CDC, scheduled work, or another supported
  mechanism from the requirement rather than interchangeable naming.
- Define publication timing, consumer transaction boundaries, ordering needs,
  replay/retry behavior, retention assumptions, and duplicate handling.
- Do not assume enqueueing or publication means downstream processing succeeded.
- Avoid one job or callout per triggering record by default; account for batch
  volume and cumulative platform limits.

## Verification

Use mocks for deterministic Apex callout behavior and test malformed responses,
timeouts, denied access, duplicate messages, and relevant partial failures.
Check configuration records and permissions alongside code. Distinguish simulated
tests from any authorized end-to-end connectivity check in the target environment.

Consult current [Named Credentials guidance](https://developer.salesforce.com/docs/platform/named-credentials/guide/get-started.html)
and [event-driven architecture guidance](https://architect.salesforce.com/docs/architect/decision-guides/guide/event-driven)
when selecting platform features or verifying release-specific behavior.
