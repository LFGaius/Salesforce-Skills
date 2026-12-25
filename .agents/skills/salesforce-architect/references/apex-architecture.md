# Layered Apex architecture

Use the smallest set of layers that gives each responsibility one predictable
home. This is a decision model, not a framework requirement.

Apply this reference after choosing Apex for the relevant behavior. Flow may
own orchestration, validation may live in metadata, and LWC may use standard
data services without Apex. Do not duplicate those rules in an Apex layer.

## Core model

| Layer | Responsibility |
|---|---|
| Controller, invocable action, or REST resource | External entry point |
| Trigger handler | Database-event routing |
| Service | Business use case or cross-object process |
| Domain | Rules and behavior for one object |
| Selector | Reusable SOQL and query shapes |
| DTO | Data contract across a boundary |

Each branch shows a possible dependency. Siblings share a parent and can
be used independently or together.

### Request from a UI, Flow, or external caller

```text
Controller / Invocable Action / REST Resource
└── Service
    ├── Domain
    ├── Selector
    └── DTO
```

### Trigger

```text
Trigger
└── Trigger Handler
    ├── Domain
    └── Service
        ├── Domain
        └── Selector
```

## Responsibilities and boundaries

### Entry points

Controllers, invocable actions, and REST resources may validate required
parameters, translate request and response shapes, delegate to services, and
convert known failures into boundary-appropriate errors.

Keep SOQL, DML, trigger context, and business orchestration out of entry
points. A very small read-only endpoint may follow an established project
convention that delegates directly to a selector, but do not introduce that
exception by default.

### Trigger handlers

Trigger handlers route each trigger event, perform simple event filtering, and
delegate to domains or services. Keep reusable queries, complex rules, DML
orchestration, callouts, and duplicated service logic out of handlers.

The trigger declares events, checks the object's
[automation setting](automation-settings.md) once, and dispatches to the
handler only when active. The handler can call a domain, a service, or both.

### Services

Services implement business use cases. They may coordinate multiple objects,
call domains and selectors, perform DML, publish events, enqueue asynchronous
work, orchestrate integrations, and build DTOs.

Keep UI details, trigger context variables, reusable SOQL, and object rules
that clearly belong to a domain out of services.

### Domains

Domains own behavior for one SObject: validation, defaults, state transitions,
field-change detection, record classification, and trigger `addError` rules.

Domains normally do not perform DML, SOQL, callouts, event publication,
asynchronous enqueueing, cross-object orchestration, or service calls. Follow
an established project exception only when changing it would create more risk
than preserving it.

### Selectors

Selectors own reusable SOQL. They may return lists, maps, or a single record;
handle empty input; and apply the project's security strategy.

Selectors do not mutate records, perform DML, apply business rules, or call
services or domains.

### DTOs

DTOs define request and response shapes for UI, Flow, REST, and integration
boundaries. They may contain exposed fields and simple constructors.

DTOs do not query, perform DML, implement business rules, or call other
business layers.

## Dependency direction

Prefer these dependencies:

```text
Controller / invocable / REST -> Service
Trigger -> Trigger Handler
Trigger Handler -> Domain, Service
Service -> Domain, Selector, DTO
Selector -> no business layer
DTO -> no business layer
```

Avoid dependencies that reverse the flow, including domain-to-service,
selector-to-domain, selector-to-service, DTO-to-business-layer, and
entry-point-to-domain. Avoid direct trigger-to-domain or trigger-to-service
calls because they bypass event routing.
Check new dependencies for direct and indirect cycles before adding them;
`A -> B -> C -> A` is as problematic as `A -> B -> A`.

## Placement decisions

| Question | Place it in |
|---|---|
| Is it called by LWC or Aura? | Controller |
| Is it called by Flow? | Invocable action |
| Is it called by REST? | REST resource |
| Is it trigger-event routing? | Trigger handler |
| Is it one-object validation, defaulting, or field-change logic? | Domain |
| Is it a cross-object process or DML orchestration? | Service |
| Is it reusable query logic? | Selector |
| Is it a UI, API, Flow, or integration data shape? | DTO |
| Is it batch, queueable, or scheduled execution? | Job class delegating to a service |

## Adaptation rules

- Follow coherent conventions demonstrated by related source files unless
  they create a concrete correctness, security, or maintainability problem.
- Use only the layers the feature needs. Do not create an empty layer to make
  a diagram look complete.
- A simple feature may be `Controller -> Service -> Selector` or
  `Trigger -> Trigger Handler -> Domain`.
- Add layers as responsibilities become distinct; do not make one generic
  helper class the home for unrelated logic.
- Preserve stable public contracts and behavior while improving internals.
