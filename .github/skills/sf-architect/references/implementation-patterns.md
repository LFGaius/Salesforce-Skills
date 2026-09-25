# Implementation patterns

Read this reference when designing a new feature or when a compact template is
useful. These are starting points; omit layers that have no responsibility.

## Trigger-based feature

Use for requirements driven by record creation, update, deletion, or
undelete.

```text
<Object>Trigger.trigger
<Object>TriggerHandler.cls
<Object>Domain.cls             when object rules exist
<Feature>Service.cls           when orchestration or DML exists
<Object>Selector.cls           when reusable queries exist
```

```apex
trigger OpportunityTrigger on Opportunity (before insert, before update) {
    OpportunityTriggerHandler handler = new OpportunityTriggerHandler();

    if (Trigger.isBefore && Trigger.isInsert) {
        handler.beforeInsert(Trigger.new);
    }
    if (Trigger.isBefore && Trigger.isUpdate) {
        handler.beforeUpdate(Trigger.new, Trigger.oldMap);
    }
}
```

The handler creates or calls the relevant domain and delegates cross-object
work to a service. Keep the trigger free of business logic.

## LWC- or Aura-backed feature

```text
<Feature>Controller.cls
<Feature>Service.cls
<Object>Selector.cls           when queries exist
<Feature>DTO.cls               when a stable boundary shape helps
```

```text
Controller -> Service -> Selector / Domain / DTO
```

Keep the controller limited to boundary validation, delegation, response
mapping, and handled user-facing errors.

## Flow invocable action

```text
<Verb><Feature>Action.cls
<Feature>Service.cls
<Feature>RequestDTO.cls        when inputs need a dedicated shape
<Feature>ResultDTO.cls         when outputs need a dedicated shape
```

The invocable method adapts bulk Flow input to a bulk-safe service and returns
results in the order and shape required by the Flow contract.

## REST endpoint

```text
<Feature>RestResource.cls
<Feature>Service.cls
<Feature>RequestDTO.cls
<Feature>ResponseDTO.cls
```

The resource owns HTTP concerns. The service owns the business process. Keep
serialization contracts explicit and avoid leaking internal implementation
details through the API.

## Asynchronous execution

Batch, queueable, schedulable, and platform-event entry classes should remain
thin and delegate reusable business behavior to services. Pass identifiers or
small serializable inputs when practical, and query current records through a
selector inside the transaction that performs the work.

## Compact layer examples

Domain methods express object behavior:

```apex
public void validateBeforeSave() {
    for (Opportunity record : records) {
        if (record.StageName == 'Closed Won' && record.Amount == null) {
            record.Amount.addError('Amount is required.');
        }
    }
}
```

Selectors handle empty inputs and centralize queries:

```apex
public static List<Account> selectByIds(Set<Id> accountIds) {
    if (accountIds == null || accountIds.isEmpty()) {
        return new List<Account>();
    }
    return [
        SELECT Id, Name, OwnerId
        FROM Account
        WHERE Id IN :accountIds
    ];
}
```

Services collect work and perform DML outside loops:

```apex
public static void updateAccounts(List<Account> records) {
    if (records == null || records.isEmpty()) {
        return;
    }
    update records;
}
```

DTOs contain data, not business behavior:

```apex
public class ApprovalResultDTO {
    @AuraEnabled public Boolean success;
    @AuraEnabled public Id recordId;
    @AuraEnabled public String message;
}
```

