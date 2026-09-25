# LWC and Aura components

Use this reference when designing or changing Salesforce UI components. Read
[naming-conventions.md](naming-conventions.md) for the authoritative naming
policy, [security.md](security.md) for access decisions, and
[testing-delivery.md](testing-delivery.md) for verification and delivery.

## Choose the UI and its boundary

- First inspect the page, target container, existing components, and users' task.
  A standard page, base component, or Screen Flow may already meet the need.
- Prefer LWC for new custom UI where the required container and capability
  support it. Extend existing Aura deliberately; avoid an unrelated rewrite.
- Aura can contain LWC; LWC cannot contain Aura. Use a small Aura wrapper when
  interoperability requires it, with an explicit contract between components.
- Give a component a cohesive interaction or presentation responsibility. Split
  it when independent reuse, state ownership, or testing justifies the boundary.
- Pass data down through a small public API and communicate changes through
  events. Treat parent-provided objects as read-only; copy before modification.
- Expose child properties and methods with `@api`. Treat an incoming `@api`
  value as parent-owned after initialization; send an event to request a change
  rather than mutating that public input inside the child.
- Fields are reactive by default. Use `@track` when a component must observe
  internal mutations of plain objects or arrays. It does not observe internal
  mutation of `Date`, `Set`, `Map`, or class instances; assign a new value
  instead.
- Avoid passing large object graphs through many child levels. Pass focused
  identifiers or data, let a component load what it owns, or use supported
  shared state where appropriate. Events communicate child actions upward;
  they are not a replacement for parent-to-child data flow.
- Keep database rules and authorization in the platform/server layer. Client
  validation improves feedback but cannot enforce a business invariant alone.
- Match targets and exposed properties in the component metadata to actual use
  in record pages, app pages, Flow screens, Experience Cloud, or other hosts.

## Names and bundle identity

Recommend `snake_case` for new LWC bundle names and their primary filenames,
subject to the project override rules in the shared naming reference. This is
the skill's convention; Salesforce also supports its common camelCase style.

| Identity | Example |
|---|---|
| Bundle folder | `lwc/loan_application_summary/` |
| Primary files | `loan_application_summary.js`, `.html`, `.js-meta.xml` |
| Optional styles | `loan_application_summary.css` |
| LWC template tag | `<c-loan_application_summary></c-loan_application_summary>` |
| JavaScript import | `import LoanApplicationSummary from 'c/loan_application_summary';` |
| Exported class | `export default class LoanApplicationSummary extends LightningElement {}` |
| Public property and HTML attribute | `applicationId` and `application-id` |

Underscores remain underscores in the tag and module specifier. Keep JavaScript
classes PascalCase and methods/properties camelCase unless explicitly overridden;
the bundle convention does not replace language or framework conventions.
Place bundles directly under `lwc/`; keep primary filenames exactly aligned.
For API modules, keep the entry-point JS filename aligned with the bundle too.

Preserve existing bundle names and public APIs unless a migration is in scope.
A rename needs dependency checks across templates, imports, pages, Flow screens,
and other consumers; renaming local files does not remove the old org component.
For Aura, follow its established bundle naming and retain resource suffixes such
as `Controller.js`, `Helper.js`, and `Renderer.js`. Reference Aura bundles with
their namespace and colon, for example `<c:loanApplicationWorkspace />`.

## Data access and refresh

- Start with supported base components and Lightning Data Service/UI API. Use
  GraphQL when its supported queries and container fit the data requirement.
  Check current object, adapter, offline, and API-version support for the task.
- Use Apex when server orchestration, transaction requirements, integrations,
  or unsupported data operations justify it. Keep that boundary explicit and
  follow the Apex references for controllers and services when introduced.
- Request only needed fields; use schema imports when the object/field is known.
  Paginate large results and avoid requests repeated by rendering or event loops.
- Choose reactive reads versus imperative actions deliberately. Do not mutate
  server data from a wire handler or from an uncontrolled render lifecycle.
- Use `@wire` for reactive reads through supported adapters or
  `@AuraEnabled(cacheable=true)` Apex methods, with `$property` for reactive
  parameters. Treat wired values as immutable. Use imperative calls when an
  operation mutates data or requires explicit execution control.
- Plan cache updates after writes: use `refreshApex` for wired Apex, re-invoke
  imperative reads, and notify LDS of relevant records changed outside LDS with
  `notifyRecordUpdateAvailable`. Use the refresh mechanism of the chosen
  GraphQL adapter. A RefreshView event does not itself refresh every data source.

## Template and DOM conventions

- Use `lwc:if`, `lwc:elseif`, and `lwc:else` for new conditional rendering.
  Keep each `lwc:elseif` or `lwc:else` immediately after the preceding branch;
  avoid legacy `if:true` and `if:false` in new markup.
- Prefer `lwc:ref` and `this.refs` when JavaScript must access a specific
  element owned by the component. Check that a conditional element is rendered
  before using its ref. Do not apply refs inside iteration templates.
- Use getters for presentation logic unless current official Salesforce
  documentation confirms complex template expressions are GA in the target
  org's release and the component uses a supported API version. After GA is
  confirmed, keep expressions short and readable, quote complex expressions
  in HTML attributes, and move repeated or complex logic to getters or
  methods. Do not raise a component's API version solely on the basis of beta
  or preview documentation.

## Usability, security, and verification

- Model initial loading, populated, empty, denied, and failed states separately.
  Catch promise failures, preserve useful input, and prevent duplicate submits.
- Prefer Lightning base components and supported styling hooks. Do not depend
  on another component's internal DOM or private CSS. Provide accessible labels,
  keyboard operation, focus behavior, and understandable error announcements.
- Respect sharing and object/field access throughout the data path. Hidden UI
  controls do not authorize server actions. Keep credentials out of browser code
  and avoid exposing raw server exceptions or sensitive data in logs/messages.
- Test changed behavior with the project's LWC Jest setup: public inputs/events,
  rendering states, user actions, and async success/failure. Mock data boundaries;
  avoid tests coupled to private base-component markup.
- Verify host integration, metadata properties, permission behavior, refresh,
  and accessibility in an appropriate environment when available. Jest does not
  connect to an org or prove Aura interoperability; report remaining checks.

## Official references

- [LWC bundle rules](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-folder), [JavaScript classes](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-javascript.html), and [module imports](https://developer.salesforce.com/docs/platform/lwc/guide/js-share-code.html).
- [Property names](https://developer.salesforce.com/docs/platform/lwc/guide/js-props-names) and [Aura coexistence](https://developer.salesforce.com/docs/platform/lwc/guide/interop-intro.html).
- [Data guidelines](https://developer.salesforce.com/docs/platform/lwc/guide/data-guidelines) and [RefreshView](https://developer.salesforce.com/docs/platform/lwc/guide/data-refreshview.html).
- [Accessibility](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-accessibility.html), [error handling](https://developer.salesforce.com/docs/platform/lwc/guide/data-error.html), and [LWC testing](https://developer.salesforce.com/docs/platform/lwc/guide/testing.html).
- [Reactivity](https://developer.salesforce.com/docs/platform/lwc/guide/reactivity-fields.html), [wire service](https://developer.salesforce.com/docs/platform/lwc/guide/data-wire-service-about.html), [conditional directives and refs](https://developer.salesforce.com/docs/platform/lwc/guide/reference-directives), and [template expression limits](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-html-expressions-considerations.html).
