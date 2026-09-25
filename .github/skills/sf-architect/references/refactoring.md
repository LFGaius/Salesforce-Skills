# Refactoring and architecture review

Use this reference when reorganizing existing Apex or reviewing architectural
quality.

## Refactoring sequence

1. Identify every entry point: trigger, controller, invocable action, REST
   resource, batch, queueable, schedulable, or event subscriber.
2. Establish current behavior and test coverage before moving responsibilities.
3. Move one-object rules into a domain.
4. Move business-process and cross-object orchestration into a service.
5. Move reusable SOQL into a selector.
6. Add DTOs only where data crosses a UI, API, Flow, or integration boundary.
7. Make entry points thin and keep jobs focused on execution mechanics.
8. Preserve public method signatures and external contracts when practical.
9. Add or update focused tests before considering the refactor complete.
10. Avoid changing unrelated architecture in the same refactor.

Preserve behavior before improving style. When a convention is imperfect but
widely used, prefer an incremental seam over a broad migration unless the
migration is part of the request.

## Common anti-patterns

### Fat trigger

A trigger contains business rules, SOQL, or DML instead of delegating to a
handler.

### Fat controller

A controller queries, mutates data, and orchestrates business logic rather
than adapting the external request to a service.

### Generic helper or manager

A broadly named class collects unrelated logic because no responsibility was
chosen. Split by business capability or architectural role.

### Query duplication

The same query shape appears in several business classes. Consolidate it in a
selector when reuse is genuine.

### Domain doing service work

Methods such as `OpportunityDomain.updateAccountsCreateCasesAndSendEmails()`
mix object behavior with orchestration. Put the process in a service and leave
Opportunity-specific rules in the domain.

### Selector doing business work

A method such as `OpportunitySelector.getOpportunitiesThatNeedOnboarding()`
mixes querying with business classification. Prefer a neutral selector method,
then classify in a domain or service.

### Layer proliferation

Empty wrappers and one-line pass-through classes add ceremony without
separating responsibilities. Remove or avoid layers that have no independent
reason to exist.

## Review output

When reviewing rather than implementing, report findings by impact. Identify
the affected entry point, misplaced responsibility, concrete risk, and the
smallest safe correction. Distinguish established project conventions from
new recommendations.

