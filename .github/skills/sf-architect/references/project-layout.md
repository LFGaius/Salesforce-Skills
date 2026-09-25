# Project layout and naming

Use this guidance when creating, moving, or naming Apex metadata.

## Determine the existing convention

Apply these rules in order:

1. Inspect existing `.cls` and `.trigger` locations before creating files.
2. Follow the convention used by files related to the same feature.
3. If no Apex classes exist, treat the project as greenfield and use the
   layered layout below. An empty `classes/` directory is not a flat-file
   convention.
4. Treat a project as flat only when existing `.cls` files are stored directly
   under `classes/`.
5. In a flat project, keep new classes flat unless a folder migration is
   explicitly requested. Do not move unrelated files implicitly.
6. In a mixed project, place new files beside the related feature. If there is
   no related feature, use the layered layout.

Salesforce DX permits local subfolders, while deployment still treats Apex
classes as metadata. Triggers remain under `force-app/main/default/triggers/`.

## Layered layout

```text
force-app/main/default/classes/
  controllers/
    OpportunityController.cls
    OpportunityControllerTest.cls
  triggerHandlers/
    OpportunityTriggerHandler.cls
    OpportunityTriggerHandlerTest.cls
  services/
    OpportunityService.cls
    OpportunityServiceTest.cls
  domains/
    OpportunityDomain.cls
    OpportunityDomainTest.cls
  selectors/
    OpportunitySelector.cls
    OpportunitySelectorTest.cls
  dtos/
    OpportunitySummaryDTO.cls

force-app/main/default/triggers/
  OpportunityTrigger.trigger
```

Put a test class in the same layer folder as its primary class. Folder
placement and layer selection are separate decisions: choose only the layers
the feature needs, then place them consistently.

## Naming

| Type | Pattern | Example |
|---|---|---|
| Controller | `<ObjectOrFeature>Controller` | `OpportunityController` |
| Trigger handler | `<Object>TriggerHandler` | `OpportunityTriggerHandler` |
| Service | `<ObjectOrBusinessProcess>Service` | `ApplicationApprovalService` |
| Domain | `<Object>Domain` | `OpportunityDomain` |
| Selector | `<Object>Selector` | `OpportunitySelector` |
| DTO | `<UseCaseOrShape>DTO` | `ApprovalResultDTO` |
| Test | `<ClassUnderTest>Test` | `OpportunityServiceTest` |

Use a business-process service name when the service coordinates several
objects. Prefer names that reveal responsibility over generic names such as
`Helper`, `Manager`, or `Utils`.

