# Get Started with Apex Triggers

> [!NOTE]
>
> Section 1 of 2 · Module [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers) · original page: [Get Started with Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Apex triggers: Apex code that runs automatically before or after record events such as insert, update, delete and undelete. You learn the trigger syntax, the difference between before and after triggers, how to use context variables like `Trigger.new` and `Trigger.old`, how to call a class method from a trigger, how to create related records, how to block saves with `addError()`, and how to make callouts from a trigger by using Queueable Apex. The unit ends with a hands-on challenge worth 500 points. It recommends that you first complete Quick Start: Apex, Apex Basics and Database, and SOQL for Admins.

---
---

[↩️ Back to **Apex Triggers**](../README.md) · [↪️ Next **2️⃣ Bulk Apex Triggers**](../02-bulk-apex-triggers/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What triggers are and when to use them

- Apex triggers let you run custom actions before or after events on records, such as insertions, updates, or deletions.
- Triggers can do anything Apex can do, including running SOQL and DML or calling custom Apex methods.
- Typical uses are performing operations based on specific conditions, modifying related records, and restricting certain operations.
- Use point-and-click tools (validation rules and flows) first for simple tasks like validating a field value or updating a field. Use Apex triggers when performance and scale matter, when the logic is too complex for point-and-click tools, or when you run CPU-intensive operations.
- Triggers can be defined for top-level standard objects such as Account or Contact, for custom objects, and for some standard child objects.
- Triggers are active by default when created. Salesforce fires active triggers automatically when the specified database events occur.

### 2. Trigger syntax and events

- A trigger definition starts with the `trigger` keyword, then the trigger name, the object it is associated with, and the events it fires on: `trigger TriggerName on ObjectName (trigger_events) { code_block }`.
- This syntax differs from a class definition.
- To run a trigger on several operations, list multiple events separated by commas.
- The supported events are `before insert`, `before update`, `before delete`, `after insert`, `after update`, `after delete` and `after undelete`.
- Salesforce compiles and deploys a trigger when you save it. If there are errors, deployment fails and the details appear in the Output panel.

### 3. Before triggers vs. after triggers

- Before triggers update or validate record values before they are saved to the database.
- After triggers access field values that the system sets, such as a record's `Id` or `LastModifiedDate`, and affect changes in other records.
- Records that fire an after trigger are read-only.
- The system saves the records that fired a before trigger after the trigger finishes. You can modify them without an explicit DML insert or update, and performing DML on those records causes an error.

### 4. Trigger context variables

- Context variables give access to the records that caused the trigger to fire. A trigger can fire for one record or for many records in bulk, so always iterate over the collections, for example `for (Account a : Trigger.new)`.
- `Trigger.isExecuting` is true if the current context is a trigger, not a Visualforce page, web service, or `executeanonymous()` call.
- `Trigger.isInsert`, `Trigger.isUpdate`, `Trigger.isDelete` and `Trigger.isUndelete` are true when the trigger fired due to that operation. `Trigger.isUndelete` is true after a record is recovered from the Recycle Bin.
- `Trigger.isBefore` is true if the trigger fired before any record was saved. `Trigger.isAfter` is true if it fired after all records were saved.
- `Trigger.new` is a list of the new versions of the sObject records. It is available only in insert, update and undelete triggers, and the records can be modified only in before triggers.
- `Trigger.newMap` is a map of IDs to the new versions of the records. It is available only in before update, after insert, after update and after undelete triggers.
- `Trigger.old` is a list of the old versions of the records. It is available only in update and delete triggers. `Trigger.oldMap` is a map of IDs to the old versions, also only in update and delete triggers.
- `Trigger.operationType` returns a `System.TriggerOperation` enum with the values `BEFORE_INSERT`, `BEFORE_UPDATE`, `BEFORE_DELETE`, `AFTER_INSERT`, `AFTER_UPDATE`, `AFTER_DELETE` and `AFTER_UNDELETE`. It works well with a `switch` statement when logic varies by trigger type.
- `Trigger.size` is the number of records processed in a trigger invocation. DML operations with more than 200 records are processed in batches and the trigger is invoked for each batch. `Trigger.size` counts only the records in the current batch.

### 5. Calling a class method from a trigger

- Triggers can call public utility methods in other classes. This enables code reuse, keeps triggers small, improves maintainability, and lets you use object-oriented programming.
- In the example, `ContactNotificationTrigger` on Contact (`after insert, after delete`) checks `Trigger.isInsert`, counts the records with `Trigger.new.size()`, builds a `Set<String>` of recipient IDs from `UserInfo.getUserId()`, and calls the static method `CustomContactNotification.notifyUsers(recipientIDs, recordCount)`.
- The utility class queries the `CustomNotificationType` with `DeveloperName='New_Contact_Notification'`, builds a `Messaging.CustomNotification` (title, body, type ID, target ID) and calls `send()` in a try/catch.
- Custom notifications are available only in Lightning Experience. Creating and editing them requires the Customize Application user permission. You create the notification type in Setup under Custom Notifications (Notification Builder) with a name, an API name and a supported channel such as Desktop.

### 6. Adding related records

- Triggers often access and manage records related to the records in the trigger context.
- The `AddRelatedRecord` trigger on Account (`after insert, after update`) runs a SOQL query with a child subquery to get each account's opportunities. It loops over `Trigger.new` and adds a default Opportunity if the account has none. It then inserts the new opportunities with a single DML statement after the loop.
- The opportunity uses `StageName='Prospecting'`, a `CloseDate` one month ahead, and `AccountId` set to the account.
- The trigger is not as efficient as it could be, because it iterates over all accounts rather than only those without opportunities. The Bulk Trigger Design Patterns unit shows how to improve it.

### 7. Using trigger exceptions with addError()

- To prevent records from being saved, call `addError()` on the sObject in question. It throws a fatal error inside the trigger, and the message is displayed in the user interface and logged.
- The `AccountDeletion` example is a `before delete` trigger. It finds accounts in `Trigger.old` that have related opportunities and calls `Trigger.oldMap.get(a.Id).addError('Cannot delete account with related opportunities.')`.
- Calling `addError()` rolls back the entire set of operations, except when bulk DML is called with partial success.
- If a bulk DML call in a Salesforce Platform API spawned the trigger, the runtime engine sets the bad records aside and attempts a partial save of the records without errors.
- If an Apex DML statement spawned the trigger, any error rolls back the entire operation, but the engine still processes every record to compile a full list of errors.
- Disable the `AccountDeletion` trigger afterwards, because you can't check the challenges while it is active. To do so, set the status to `Inactive` in `AccountDeletion.trigger-meta.xml` and deploy the change.

### 8. Triggers and callouts

- Calls from Apex to external web services are called callouts.
- A callout from a trigger must be made asynchronously, so the trigger doesn't block the user while it waits for the external service's response.
- To make an asynchronous callout from a trigger, use the Queueable Interface with the `Database.AllowsCallouts` marker. The class implements `Queueable, Database.AllowsCallouts` and defines the callout in `execute(QueueableContext context)`.
- The trigger calls `System.enqueueJob(new CalloutQueueable())` to add the job to the asynchronous queue.
- To run a callout against a real endpoint, you must use a valid URL and add a remote site in Salesforce. The example uses a hypothetical endpoint.

### 9. Testing and tooling notes

- The unit uses Web Console and its Command Palette commands, such as `SFDX: Create Apex Trigger`, `SFDX: Create Apex Class` and `SFDX: Create Anonymous Apex Script`, to create and test code.
- Triggers live in `force-app/main/default/triggers` and classes in `force-app/main/default/classes`.
- To see `System.debug()` output, filter the Output panel on `USER_DEBUG`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Apex trigger | Apex code that runs automatically before or after specified record events (insert, update, delete, undelete) on an object. |
| Before trigger | A trigger that fires before records are saved. It is used to update or validate record values, and the triggering records can be modified without DML. |
| After trigger | A trigger that fires after records are saved. It is used to read system-set fields like `Id` and to change other records. The triggering records are read-only. |
| Context variable | A `Trigger` class variable, such as `Trigger.new` or `Trigger.isInsert`, that gives information about the records and event that fired the trigger. |
| Trigger.new | List of the new versions of the sObject records. Available in insert, update and undelete triggers, and modifiable only in before triggers. |
| Trigger.old | List of the old versions of the sObject records. Available only in update and delete triggers. |
| Trigger.newMap / Trigger.oldMap | Maps of record IDs to the new or old versions of the records. `newMap` is available in before update, after insert, after update and after undelete. `oldMap` is available in update and delete triggers. |
| Trigger.operationType | Returns a `System.TriggerOperation` enum value for the current operation, such as `BEFORE_INSERT` or `AFTER_UNDELETE`. |
| Trigger.size | The number of records in the current trigger invocation (batch). DML with more than 200 records is processed in batches. |
| addError() | An sObject method that throws a fatal error in a trigger to prevent the record from being saved. The message is displayed in the UI and logged. |
| Callout | An Apex call to an external web service. |
| Queueable interface | An Apex interface for asynchronous jobs. With `Database.AllowsCallouts` it allows callouts, and it is started with `System.enqueueJob()`. |
| Database.AllowsCallouts | A marker interface that a Queueable class implements so it can make callouts. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Basic trigger syntax

```apex
trigger HelloWorldTrigger on Account (before insert) {
    System.debug('Hello World!');
}
```

### Iterating over Trigger.new in a before trigger

```apex
trigger HelloWorldTrigger on Account (before insert) {
    for(Account a : Trigger.new) {
        a.Description = 'New description';
    }
}
```

### Using Boolean context variables with multiple events

```apex
trigger ContextExampleTrigger on Account (before insert, after insert, after delete) {
    if (Trigger.isInsert) {
        if (Trigger.isBefore) {
            // Process before insert
        } else if (Trigger.isAfter) {
            // Process after insert
        }
    }
    else if (Trigger.isDelete) {
        // Process after delete
    }
}
```

### Calling a static class method from a trigger

```apex
trigger ContactNotificationTrigger on Contact (after insert, after delete) {
    if (Trigger.isInsert) {
        Integer recordCount = Trigger.new.size();
        Set<String> recipientIDs = new Set<String>{UserInfo.getUserId()};
        CustomContactNotification.notifyUsers(recipientIDs, recordCount);
    }
    else if (Trigger.isDelete) {
        // Process after delete
    }
}
```

### Adding related records

```apex
trigger AddRelatedRecord on Account(after insert, after update) {
    List<Opportunity> oppList = new List<Opportunity>();
    Map<Id,Account> acctsWithOpps = new Map<Id,Account>(
        [SELECT Id,(SELECT Id FROM Opportunities)
         FROM Account
         WHERE Id IN :Trigger.new
         WITH USER_MODE]);
    for(Account a : Trigger.new) {
        if (acctsWithOpps.get(a.Id).Opportunities.size() == 0) {
            oppList.add(new Opportunity(Name=a.Name + ' Opportunity',
                                       StageName='Prospecting',
                                       CloseDate=System.today().addMonths(1),
                                       AccountId=a.Id));
        }
    }
    if (oppList.size() > 0) {
        insert as user oppList;
    }
}
```

### Blocking a delete with addError()

```apex
trigger AccountDeletion on Account (before delete) {
    for (Account a : [SELECT Id FROM Account
                     WHERE Id IN (SELECT AccountId FROM Opportunity) AND
                     Id IN :Trigger.old
                     WITH USER_MODE]) {
        Trigger.oldMap.get(a.Id).addError(
            'Cannot delete account with related opportunities.');
    }
}
```

### Asynchronous callout from a trigger

```apex
public with sharing class CalloutQueueable implements Queueable, Database.AllowsCallouts {
    public void execute(QueueableContext context) {
        HttpRequest request = new HttpRequest();
        request.setEndPoint('http://yourHost/yourService');
        request.setMethod('GET');
        HttpResponse response = new HTTP().send(request);
        if (response.getStatusCode() == 200) {
            System.debug('Callout successful: ' + response.getBody());
        } else {
            System.debug('Callout failed with status: ' + response.getStatus());
        }
    }
}

trigger CalloutTrigger on Account (before insert, before update) {
    ID jobId = System.enqueueJob(new CalloutQueueable());
}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can write the trigger syntax: `trigger Name on Object (events) { ... }`.
- [ ] I can list all seven trigger events.
- [ ] I can explain the difference between before and after triggers, including that after-trigger records are read-only.
- [ ] I know that records in a before trigger are saved automatically, so no DML is needed and DML on them causes an error.
- [ ] I can name the context variables and say when `Trigger.new`, `newMap`, `old` and `oldMap` are available.
- [ ] I know that DML with more than 200 records runs in batches and `Trigger.size` counts only the current batch.
- [ ] I can use `Trigger.isInsert`, `isBefore` and similar variables to branch inside a multi-event trigger.
- [ ] I can call a static method from a utility class in a trigger.
- [ ] I can query related records and insert child records in one DML statement after the loop.
- [ ] I can block a save or delete with `addError()` and describe the rollback and partial-save behaviour.
- [ ] I can make a callout from a trigger with a Queueable class that implements `Database.AllowsCallouts`, started with `System.enqueueJob()`.
- [ ] I know to deactivate `AccountDeletion` before checking the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following are valid trigger events? (Select all that apply.)

- [x] **A. before insert** ✅
- [x] **B. after undelete** ✅
- [ ] C. before undelete
- [x] **D. after delete** ✅
- [ ] E. before merge

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The supported events are before insert, before update, before delete, after insert, after update, after delete and after undelete. There is no `before undelete` event, and `before merge` isn't a trigger event.

### Question 2

You need to read a record's system-generated `Id` right after it is inserted and use it to create a child record. Which trigger type should you use?

- [ ] A. before insert
- [x] **B. after insert** ✅
- [ ] C. before update
- [ ] D. before delete

**Answer:** B

> [!TIP]
>
> **Why:** After triggers can access system-set values such as `Id`. In a before insert trigger, the record hasn't been saved yet, so it has no `Id`.

### Question 3

In a before insert trigger, you want to set `Description` on each new account. What is the correct approach?

- [ ] A. Loop over `Trigger.new`, set the field, and then call `update Trigger.new;`
- [x] **B. Loop over `Trigger.new` and set the field without any DML** ✅
- [ ] C. Loop over `Trigger.old` and set the field
- [ ] D. Call `Database.insert()` on each account

**Answer:** B

> [!TIP]
>
> **Why:** The system saves records that fired a before trigger after the trigger finishes, so changes are saved automatically. Performing DML on those records causes an error. `Trigger.old` isn't available in insert triggers.

### Question 4

In which triggers is `Trigger.old` available?

- [ ] A. Insert and update triggers
- [x] **B. Update and delete triggers** ✅
- [ ] C. Delete and undelete triggers
- [ ] D. All triggers

**Answer:** B

> [!TIP]
>
> **Why:** `Trigger.old` and `Trigger.oldMap` are available only in update and delete triggers. Insert records have no old version, and undelete triggers use `Trigger.new`.

### Question 5

A trigger on Account is fired by an Apex DML statement that inserts 450 records. What does `Trigger.size` return in each invocation?

- [ ] A. 450 every time
- [x] **B. Up to 200, the number of records in the current batch** ✅
- [ ] C. Always 1
- [ ] D. Always 200

**Answer:** B

> [!TIP]
>
> **Why:** DML operations with more than 200 records are processed in batches and the trigger runs for each batch. `Trigger.size` counts only the records in the current batch (here 200, 200 and 50).

### Question 6

What is the correct way to prevent an account from being deleted in a before delete trigger?

- [x] **A. Call `addError()` on the record from `Trigger.oldMap` or `Trigger.old`** ✅
- [ ] B. Throw a `DmlException` in a different class
- [ ] C. Set `Trigger.new` to null
- [ ] D. Call `delete` on the account again

**Answer:** A

> [!TIP]
>
> **Why:** `addError()` on the sObject throws a fatal error in the trigger. The message is shown in the UI and logged, and the operation is blocked. In delete triggers the records are available through `Trigger.old` and `Trigger.oldMap`.

### Question 7

A bulk DML call from the Salesforce Platform API spawns a trigger, and `addError()` is called on some records. What happens?

- [ ] A. The entire operation always rolls back
- [x] **B. The runtime engine sets the bad records aside and attempts a partial save of the remaining records** ✅
- [ ] C. All records are saved and the errors are ignored
- [ ] D. Only the first record is processed

**Answer:** B

> [!TIP]
>
> **Why:** When a bulk DML call in the Platform API spawns the trigger, the runtime engine sets aside the records with errors and attempts to save the ones without errors. If an Apex DML statement spawned the trigger, any error rolls back the whole operation.

### Question 8

How should a trigger make a callout to an external web service?

- [ ] A. Synchronously from the trigger body, because callouts are always allowed
- [x] **B. Asynchronously, by enqueuing a Queueable class that implements `Database.AllowsCallouts`** ✅
- [ ] C. By calling `Trigger.callout()`
- [ ] D. By using a validation rule

**Answer:** B

> [!TIP]
>
> **Why:** A callout from a trigger must be asynchronous so that the trigger doesn't block while waiting for the response. The unit uses a Queueable class with `Database.AllowsCallouts`, started with `System.enqueueJob()`.

### Question 9

Which statements about calling class methods from triggers are true? (Select all that apply.)

- [x] **A. It enables code reuse** ✅
- [x] **B. It keeps triggers smaller** ✅
- [x] **C. It improves maintenance of Apex code** ✅
- [ ] D. Triggers are not allowed to call methods in other classes

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Triggers can call public utility methods in other classes, which supports code reuse, shorter triggers, easier maintenance and object-oriented programming.

### Question 10

When is a trigger a better choice than a flow or validation rule?

- [ ] A. For any simple field update
- [x] **B. When performance and scale are important, the logic is too complex for point-and-click tools, or the operations are CPU-intensive** ✅
- [ ] C. Never, flows can do everything
- [ ] D. Only for custom objects

**Answer:** B

> [!TIP]
>
> **Why:** The unit recommends validation rules and flows for tasks such as validating a field value or updating a field. It recommends Apex triggers when scale, complexity, or CPU-intensive work is involved.

### Question 11

Which context variable would you check to find out that a trigger fired after a record was recovered from the Recycle Bin?

- [ ] A. `Trigger.isDelete`
- [x] **B. `Trigger.isUndelete`** ✅
- [ ] C. `Trigger.isBefore`
- [ ] D. `Trigger.isExecuting`

**Answer:** B

> [!TIP]
>
> **Why:** `Trigger.isUndelete` is true when the trigger fired after a record is recovered from the Recycle Bin. This happens in after undelete triggers.

### Question 12

After completing the `AccountDeletion` example, what must you do before checking the challenge?

- [ ] A. Delete the Apples and Oranges account
- [x] **B. Disable the `AccountDeletion` trigger by setting its status to `Inactive`** ✅
- [ ] C. Nothing, it has no effect on the challenge
- [ ] D. Convert it to an after delete trigger

**Answer:** B

> [!TIP]
>
> **Why:** If the `AccountDeletion` trigger stays active, you can't check your challenges. You set the status in the `.trigger-meta.xml` file to `Inactive` and deploy the change.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, D |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A, B, C |
| 10 | B |
| 11 | B |
| 12 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Apex Triggers**](../README.md) · [↪️ Next **2️⃣ Bulk Apex Triggers**](../02-bulk-apex-triggers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
