# Bulk Apex Triggers

> [!NOTE]
>
> Section 2 of 2 · Module [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers) · original page: [Bulk Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_bulk)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to bulkify Apex triggers. Triggers can fire for one record (for example, from the UI) or for many records (from bulk DML or the API), so you should always assume the trigger works on a collection. You learn to loop over all of `Trigger.new`, run SOQL once outside the loop instead of inside it, and run DML once on a collection instead of once per record. You then apply these patterns to the `AddRelatedRecord` trigger, which adds a default opportunity to accounts that don't have one. Bulk patterns improve performance, use fewer server resources and keep you within governor limits on the multitenant platform. The SOQL and DML advice applies to any Apex, including classes.

---
---

[↩️ Back to **Apex Triggers**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Apex Triggers**](../01-get-started-with-apex-triggers/README.md)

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

### 1. Why bulkify

- Apex triggers are optimized to operate in bulk. Bulk design patterns give better performance, use fewer server resources and are less likely to exceed platform limits.
- Governor limits exist so that runaway code doesn't monopolize resources on the multitenant platform.
- The main ways to bulkify: operate on all records in the trigger, and perform SOQL and DML on collections of sObjects instead of single sObjects.
- The SOQL and DML best practices apply to any Apex code, including classes. The examples use the `Trigger.new` context variable.

### 2. Operating on record sets

- A trigger usually operates on one record when the action comes from the UI. If the action comes from bulk DML or the API (for example, importing many records), the trigger operates on a record set.
- Always assume the trigger operates on a collection so it works in all circumstances.
- Not bulk: `Account a = Trigger.new[0];` only handles the first record.
- Bulk: `for(Account a : Trigger.new) { a.Description = 'New description'; }` works whether `Trigger.new` has one record or many.

### 3. Performing bulk SOQL

- Fewer queries help you avoid the query limits: 100 SOQL queries for synchronous Apex and 200 for asynchronous Apex.
- Anti-pattern: a SOQL query inside a `for` loop over `Trigger.new` runs once per record and can hit the limit.
- Best practice: run the query once, outside the loop.
- Use an inner (subquery) such as `(SELECT Id FROM Opportunities)` to get related child records along with the parent accounts.
- Connect the query to the trigger records with `WHERE Id IN :Trigger.new`, which filters to the accounts that fired the trigger.
- Then iterate over the query result collection (for example `acctsWithOpps`). Related records are already retrieved, so no queries are needed in the loop.
- If you don't need the parent accounts, query the child directly with `WHERE AccountId IN :Trigger.new`. The results cover all accounts in the trigger context, not one specific account.
- A SOQL `for` loop combines the query and the loop in one statement: `for(Opportunity opp : [SELECT ... WHERE AccountId IN :Trigger.new])`.
- Triggers execute on batches of 200 records. If 400 records fire a trigger, it fires twice. So you get no extra benefit from SOQL `for` loop batching in triggers, although the SOQL `for` loop is more elegant.

### 4. Performing bulk DML

- Perform DML on a collection of sObjects when possible. DML on each sObject individually uses resources inefficiently.
- The Apex runtime allows up to 150 DML calls in one transaction.
- Anti-pattern: calling `update` inside a `for` loop, so one DML statement runs per opportunity. With many accounts this easily exceeds 150.
- Best practice: add the records to update to a list (for example `oppsToUpdate`) inside the loop, then call `update as user oppsToUpdate;` once outside the loop.
- This pattern uses one DML call regardless of how many sObjects are updated.

### 5. Bulk design pattern in action: AddRelatedRecord

- Requirements: the trigger fires after accounts are inserted or updated and adds a default opportunity for every account that doesn't already have one.
- Newly inserted accounts never have an opportunity, so all of them need one. For updated accounts, you must check which have no related opportunity.
- Use `switch on Trigger.operationType` with `when AFTER_INSERT` and `when AFTER_UPDATE` to handle the two cases, and a `toProcess` list to track the accounts to process.
- For `AFTER_INSERT`: `toProcess = Trigger.New;` with no query needed.
- For `AFTER_UPDATE`: query accounts `WHERE Id IN :Trigger.New AND Id NOT IN (SELECT AccountId FROM Opportunity WHERE AccountId IN :Trigger.New)`. This works because it is an after trigger, so you can query the affected records from the database.
- Loop over `toProcess`, building new `Opportunity` records (Name, `StageName='Prospecting'`, `CloseDate=System.today().addMonths(1)`, `AccountId`) and add them to `oppList`.
- After the loop, insert once: `if (oppList.size() > 0) { insert as user oppList; }`.
- To test, create an account named Lions and Cats and check its Opportunities related list for the new opportunity.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Bulkification | Writing Apex so it efficiently processes many records at once and stays within governor limits. |
| Trigger.new | Context variable holding the list of new sObject records that fired the trigger. |
| Trigger.operationType | Context variable of the `System.TriggerOperation` enum, used in a `switch` statement to tell which operation fired the trigger (for example `AFTER_INSERT`, `AFTER_UPDATE`). |
| SOQL for loop | A loop that combines the SOQL query and the iteration in one statement, such as `for(Opportunity o : [SELECT ...])`. |
| Governor limits | Runtime limits that stop runaway code from monopolizing shared resources on the multitenant platform. |
| Inner query (subquery) | A query nested in a SOQL query, such as `(SELECT Id FROM Opportunities)`, to retrieve related child records with the parent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Non-bulk trigger (avoid)

```apex
trigger MyTriggerNotBulk on Account(before insert) {
    Account a = Trigger.new[0];
    a.Description = 'New description';
}
```

### Bulk trigger looping over Trigger.new

```apex
trigger MyTriggerBulk on Account(before insert) {
    for(Account a : Trigger.new) {
        a.Description = 'New description';
    }
}
```

### Bulk SOQL with subquery

```apex
trigger SoqlTriggerBulk on Account(after update) {
    List<Account> acctsWithOpps =
        [SELECT Id,(SELECT Id,Name,CloseDate FROM Opportunities)
         FROM Account WHERE Id IN :Trigger.new
         WITH USER_MODE];
    for(Account a : acctsWithOpps) {
        Opportunity[] relatedOpps = a.Opportunities;
        // Do some other processing
    }
}
```

### SOQL for loop

```apex
trigger SoqlTriggerBulk on Account(after update) {
    for(Opportunity opp : [SELECT Id,Name,CloseDate FROM Opportunity
                           WHERE AccountId IN :Trigger.new
                           WITH USER_MODE]) {
        // Do some other processing
    }
}
```

### Bulk DML on a collection

```apex
trigger DmlTriggerBulk on Account(after update) {
    List<Opportunity> relatedOpps = [SELECT Id,Name,Probability FROM Opportunity
        WHERE AccountId IN :Trigger.new
        WITH USER_MODE];
    List<Opportunity> oppsToUpdate = new List<Opportunity>();
    for(Opportunity opp : relatedOpps) {
        if ((opp.Probability >= 50) && (opp.Probability < 100)) {
            opp.Description = 'New description for opportunity.';
            oppsToUpdate.add(opp);
        }
    }
    update as user oppsToUpdate;
}
```

### AddRelatedRecord trigger

```apex
trigger AddRelatedRecord on Account(after insert, after update) {
    List<Opportunity> oppList = new List<Opportunity>();
    List<Account> toProcess = null;
    switch on Trigger.operationType {
        when AFTER_INSERT {
            toProcess = Trigger.New;
        }
        when AFTER_UPDATE {
            toProcess = [SELECT Id,Name FROM Account
                         WHERE Id IN :Trigger.New AND
                         Id NOT IN (SELECT AccountId FROM Opportunity
                                    WHERE AccountId IN :Trigger.New)
                         WITH USER_MODE];
        }
    }
    for (Account a : toProcess) {
        oppList.add(new Opportunity(Name=a.Name + ' Opportunity',
                                    StageName='Prospecting',
                                    CloseDate=System.today().addMonths(1),
                                    AccountId=a.Id));
    }
    if (oppList.size() > 0) {
        insert as user oppList;
    }
}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Always assume a trigger gets a collection of records and loop over `Trigger.new`.
- [ ] Never put SOQL queries inside a loop. Query once, using `WHERE Id IN :Trigger.new` or `WHERE AccountId IN :Trigger.new`.
- [ ] Know the limits: 100 SOQL queries (sync) and 200 (async), and 150 DML calls per transaction.
- [ ] Collect records in a list and perform DML once outside the loop.
- [ ] Know the SOQL for loop syntax and that triggers run in batches of 200 records.
- [ ] Be able to explain how `AddRelatedRecord` handles `AFTER_INSERT` and `AFTER_UPDATE` with `Trigger.operationType`.
- [ ] Remember that the SOQL and DML best practices apply to any Apex, not just triggers.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main problem with `Account a = Trigger.new[0];` in a trigger?

- [x] **A. It only processes the first record when multiple records fire the trigger** ✅
- [ ] B. It causes a compile error
- [ ] C. It exceeds the DML limit
- [ ] D. It cannot be used in before triggers

**Answer:** A

> [!TIP]
>
> **Why:** Triggers can receive many records from bulk DML or the API. Accessing only index 0 ignores the rest. Loop over `Trigger.new` instead.

### Question 2

When does a trigger typically operate on a record set rather than one record?

- [ ] A. When a user edits a record in the UI
- [x] **B. When the action originates from bulk DML or the API** ✅
- [ ] C. Only in before triggers
- [ ] D. Only in asynchronous Apex

**Answer:** B

> [!TIP]
>
> **Why:** UI actions usually involve one record. Bulk DML and API imports pass many records to the trigger.

### Question 3

What are the SOQL query limits per transaction?

- [ ] A. 50 synchronous, 100 asynchronous
- [x] **B. 100 synchronous, 200 asynchronous** ✅
- [ ] C. 150 synchronous, 300 asynchronous
- [ ] D. 200 for both

**Answer:** B

> [!TIP]
>
> **Why:** The limit is 100 SOQL queries for synchronous Apex and 200 for asynchronous Apex.

### Question 4

What is the DML statement limit in one transaction?

- [ ] A. 50
- [ ] B. 100
- [x] **C. 150** ✅
- [ ] D. 200

**Answer:** C

> [!TIP]
>
> **Why:** The Apex runtime allows up to 150 DML calls in one transaction.

### Question 5

Which are good bulk practices for triggers? Select all that apply.

- [ ] A. Run SOQL queries inside a `for` loop over `Trigger.new`
- [x] **B. Run a single SOQL query outside the loop using `WHERE Id IN :Trigger.new`** ✅
- [x] **C. Add records to a list in the loop and run DML once after the loop** ✅
- [ ] D. Call `update` on every record individually inside the loop

**Answer:** B, C

> [!TIP]
>
> **Why:** Querying once and doing DML once on a collection keeps you within limits. Queries and DML inside loops run once per record and can exceed limits.

### Question 6

How many times does a trigger fire if 400 records cause it to fire?

- [ ] A. Once
- [x] **B. Twice, once per 200 records** ✅
- [ ] C. Four times
- [ ] D. 400 times

**Answer:** B

> [!TIP]
>
> **Why:** Triggers execute on batches of 200 records, so 400 records fire the trigger twice.

### Question 7

In `AddRelatedRecord`, why can all `Trigger.New` accounts be assigned directly to `toProcess` for `AFTER_INSERT`?

- [x] **A. Because inserted accounts can't have opportunities yet, so all need a default one** ✅
- [ ] B. Because after insert triggers can't run queries
- [ ] C. Because `Trigger.New` is empty on insert
- [ ] D. Because opportunities are created automatically

**Answer:** A

> [!TIP]
>
> **Why:** Newly inserted accounts never have a default opportunity, so no query is needed. For updates, the trigger must find accounts without opportunities.

### Question 8

What does `WHERE AccountId IN :Trigger.new` return when querying Opportunity?

- [ ] A. Opportunities for one specific account
- [ ] B. All opportunities in the org
- [x] **C. Opportunities related to all accounts in this trigger context** ✅
- [ ] D. Only closed opportunities

**Answer:** C

> [!TIP]
>
> **Why:** The results cover all accounts in the trigger context and are not tied to one specific account.

### Question 9

Why does the `AddRelatedRecord` trigger check `if (oppList.size() > 0)` before the DML?

- [x] **A. To avoid a DML call when there is nothing to insert** ✅
- [ ] B. Because `insert` requires at least 200 records
- [ ] C. To avoid the SOQL limit
- [ ] D. To make it a before trigger

**Answer:** A

> [!TIP]
>
> **Why:** If no opportunities were added, the `insert` is unnecessary, so the check avoids a pointless DML call. It performs one `insert` on the whole list.

### Question 10

Which context variable does the trigger use in a `switch` statement to separate inserts from updates?

- [ ] A. `Trigger.isInsert`
- [x] **B. `Trigger.operationType`** ✅
- [ ] C. `Trigger.old`
- [ ] D. `Trigger.size`

**Answer:** B

> [!TIP]
>
> **Why:** The example uses `switch on Trigger.operationType` with `when AFTER_INSERT` and `when AFTER_UPDATE`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | B, C |
| 6 | B |
| 7 | A |
| 8 | C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Bulk Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_bulk)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Apex Triggers**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Apex Triggers**](../01-get-started-with-apex-triggers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
