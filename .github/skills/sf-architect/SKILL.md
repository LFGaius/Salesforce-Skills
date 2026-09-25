---
name: sf-architect
description: Design, implement, refactor, or review Salesforce Apex architecture, project structure, and layer-aware unit tests using adaptable Controllers, Trigger Handlers, Services, Domains, Selectors, and DTOs.
---

# Salesforce Apex Architect

Design maintainable Apex by giving each responsibility one clear home while
adapting to the conventions and scale of the project.

## Core outcome

Produce the smallest architecture that keeps:

- external and database entry points thin;
- business processes in services;
- one-object behavior in domains;
- reusable queries in selectors;
- boundary contracts in DTOs;
- all collection-based behavior bulk-safe;
- sharing, CRUD, and field access intentional;
- tests focused on observable behavior.

This is an adaptable model, not a mandatory framework. Do not add a layer that
has no responsibility.

## Working method

1. Inspect existing Apex locations, related implementations, metadata, tests,
   and public contracts.
2. Identify the entry point and separate boundary concerns, business processes,
   object rules, queries, and data contracts.
3. Choose the fewest layers that make those responsibilities clear.
4. Keep dependencies flowing from entry points toward services, domains,
   selectors, and DTOs; do not create circular or reverse dependencies.
5. Preserve established conventions and behavior unless the request includes a
   migration or a concrete problem requires change.
6. Verify security, bulk behavior, failure handling, and relevant tests before
   considering the work complete.

## Responsibility map

| Concern | Default home |
|---|---|
| LWC, Aura, or external UI entry | Controller |
| Flow entry | Invocable action |
| HTTP API entry | REST resource |
| Trigger-event routing | Trigger handler |
| One-object validation, defaulting, or state transition | Domain |
| Cross-object process or DML orchestration | Service |
| Reusable SOQL | Selector |
| UI, API, Flow, or integration shape | DTO |
| Batch, queueable, or scheduled mechanics | Thin job class delegating to a service |

Use this map as the starting point. Existing coherent project conventions take
precedence when changing them would create unnecessary risk.

## Reference routing

Read only the references relevant to the request:

- For layer responsibilities, dependency direction, placement decisions, and
  adaptation rules, read
  [architecture.md](references/architecture.md).
- When creating, moving, or naming Apex files, read
  [project-layout.md](references/project-layout.md).
- When building a trigger, LWC/Aura controller, invocable action, REST
  resource, or asynchronous entry point, read
  [implementation-patterns.md](references/implementation-patterns.md).
- When code queries or mutates data, handles user-facing access, processes
  collections, performs callouts, or starts asynchronous work, read
  [quality-and-security.md](references/quality-and-security.md).
- When creating, changing, or reviewing tests, or whenever production behavior
  changes, read
  [unit-testing.md](references/unit-testing.md).
- When restructuring existing code or conducting an architecture review, read
  [refactoring.md](references/refactoring.md).

Do not load every reference by default. Combine references when a request spans
multiple concerns; for example, a new trigger-backed feature normally needs
architecture, project layout, implementation patterns, quality and security,
and unit testing.

## Non-negotiable checks

Before finalizing an Apex change, verify:

```text
[ ] The entry point delegates rather than owning business logic.
[ ] Object-specific rules have one clear home.
[ ] Cross-object work and DML orchestration have one clear home.
[ ] Reusable SOQL is centralized.
[ ] No unnecessary layer or generic helper was introduced.
[ ] SOQL, DML, enqueueing, and event publication are outside record loops.
[ ] Null, empty, single-record, and bulk inputs are handled.
[ ] Sharing and CRUD/FLS behavior are intentional.
[ ] Existing public contracts and unrelated architecture remain stable.
[ ] Tests cover positive, negative, single-record, bulk, and relevant user-context behavior.
[ ] Assertions prove outcomes rather than merely execute lines.
```
