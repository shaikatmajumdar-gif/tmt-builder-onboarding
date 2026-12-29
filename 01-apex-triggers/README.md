# Apex Triggers

> [!NOTE]
>
> Study guide for the Trailhead module [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers) · 2 sections · 22 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [↪️ Next **2️⃣ Apex Testing**](../02-apex-testing/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Apex Triggers](01-get-started-with-apex-triggers/README.md) · 12 questions
   - This unit introduces Apex triggers: Apex code that runs automatically before or after record events such as insert, update, delete and undelete. You learn the trigger syntax, the difference between before and after triggers, how to use context variables like `Trigger.new` and `Trigger.old`, how to call a class method from a trigger, how to create related records, how to block saves with `addError()`, and how to make callouts from a trigger by using Queueable Apex. The unit ends with a hands-on challenge worth 500 points. It recommends that you first complete Quick Start: Apex, Apex Basics and Database, and SOQL for Admins.
2. [2️⃣ Bulk Apex Triggers](02-bulk-apex-triggers/README.md) · 10 questions
   - This unit teaches you how to bulkify Apex triggers. Triggers can fire for one record (for example, from the UI) or for many records (from bulk DML or the API), so you should always assume the trigger works on a collection. You learn to loop over all of `Trigger.new`, run SOQL once outside the loop instead of inside it, and run DML once on a collection instead of once per record. You then apply these patterns to the `AddRelatedRecord` trigger, which adds a default opportunity to accounts that don't have one. Bulk patterns improve performance, use fewer server resources and keep you within governor limits on the multitenant platform. The SOQL and DML advice applies to any Apex, including classes.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Apex Triggers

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

### Bulk Apex Triggers

- [ ] Always assume a trigger gets a collection of records and loop over `Trigger.new`.
- [ ] Never put SOQL queries inside a loop. Query once, using `WHERE Id IN :Trigger.new` or `WHERE AccountId IN :Trigger.new`.
- [ ] Know the limits: 100 SOQL queries (sync) and 200 (async), and 150 DML calls per transaction.
- [ ] Collect records in a list and perform DML once outside the loop.
- [ ] Know the SOQL for loop syntax and that triggers run in batches of 200 records.
- [ ] Be able to explain how `AddRelatedRecord` handles `AFTER_INSERT` and `AFTER_UPDATE` with `Trigger.operationType`.
- [ ] Remember that the SOQL and DML best practices apply to any Apex, not just triggers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [↪️ Next **2️⃣ Apex Testing**](../02-apex-testing/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
