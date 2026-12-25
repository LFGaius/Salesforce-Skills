# Apex implementation patterns

Read this reference after selecting Apex for a feature. These are starting
points; omit layers that have no responsibility. Names illustrate the defaults
in [naming-conventions.md](naming-conventions.md).

## Trigger-based feature

Use when Apex triggers are the selected owner of record automation. Review
existing flows and triggers before adding an entry point.
Use one trigger per SObject within the owning package when practical, and
consolidate related events through its handler. Check the per-object
[automation setting](automation-settings.md) before dispatching any event.

```text
<Object>Trigger.trigger
<Object>TriggerHandler.cls
<Object>Domain.cls             when object rules exist
<Feature>Service.cls           when orchestration or DML exists
<Object>Selector.cls           when reusable queries exist
```

```apex
trigger OpportunityTrigger on Opportunity (before insert, before update) {
    if (AutomationSettings.isActive('Opportunity')) {
        OpportunityTriggerHandler handler = new OpportunityTriggerHandler();

        if (Trigger.isBefore && Trigger.isInsert) {
            handler.beforeInsert(Trigger.new);
        }
        if (Trigger.isBefore && Trigger.isUpdate) {
            handler.beforeUpdate(Trigger.new, Trigger.oldMap);
        }
    }
}
```

The trigger owns the check. The illustrative `AutomationSettings.isActive`
helper matches `AutomationSetting__mdt.Object_API_Name__c` to the supplied
object API name once per invocation and returns true when no record matches.
The handler can call the domain and the service independently.

## LWC or Aura using Apex

First consider supported data services as described in
[ui-components.md](ui-components.md). The following applies when custom Apex
is required.

```text
<Feature>Controller.cls
<Feature>Service.cls
<Object>Selector.cls           when reusable queries justify it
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

These Account examples enforce the caller's permissions. Choose the
[database access mode](apex-quality-security.md) for each operation,
including when a trigger calls the same service.

The selector handles empty inputs and centralizes the query.

```apex
public static List<Account> selectByIds(Set<Id> accountIds) {
    if (accountIds == null || accountIds.isEmpty()) {
        return new List<Account>();
    }
    return [
        SELECT Id, Name, OwnerId
        FROM Account
        WHERE Id IN :accountIds
        WITH USER_MODE
    ];
}
```

The service performs DML outside loops.

```apex
public static void updateAccounts(List<Account> records) {
    if (records == null || records.isEmpty()) {
        return;
    }
    update as user records;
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
