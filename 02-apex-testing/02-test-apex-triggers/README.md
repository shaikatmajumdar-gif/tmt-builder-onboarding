# Test Apex Triggers

> [!NOTE]
>
> Section 2 of 3 · Module [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) · original page: [Test Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_triggers)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to write and run an Apex unit test for a trigger that fires on a single record operation. You test the `AccountDeletion` trigger, a `before delete` trigger on `Account` that blocks deletion of accounts that have related opportunities. You create a test class named `TestAccountDeletion`, set up test data inside the test method, and delete the account inside a `Test.startTest()` and `Test.stopTest()` block. You then check the `Database.DeleteResult` to confirm the trigger blocked the deletion. You also run all test methods in the class from the Testing side panel. The unit ends by asking you to create the `RestrictContactByName` trigger on `Contact` for the hands-on challenge.

---
---

[↩️ Back to **Apex Testing**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Apex Unit Tests**](../01-get-started-with-apex-unit-tests/README.md) · [↪️ Next **3️⃣ Create Test Data for Apex Tests**](../03-create-test-data-for-apex-tests/README.md)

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

### 1. Learning objectives and prerequisites

- You will be able to write a test for a trigger that fires on a single record operation.
- You will be able to execute all test methods in a class.
- The trigger under test is `AccountDeletion`, a `before delete` trigger on `Account`. It prevents deletion of an account that has related opportunities.
- Create the trigger in the editor with the Command Palette (Ctrl+Shift+P or ⌘+Shift+P) and the command `SFDX: Create Apex Trigger`. Choose the sObject `Account`, the event `before delete`, and the directory `force-app/main/default/triggers`.
- If you disabled `AccountDeletion` in an earlier unit so the challenge checker could run, re-enable it. In Setup, open Apex Triggers, click Edit next to the trigger, select Is Active, and save.
- If your org still has the triggers `AddRelatedRecord`, `CalloutTrigger`, or `HelloWorldTrigger` from earlier units, disable them. Edit each one in Setup > Apex Triggers, deselect Is Active, and save.

### 2. How the AccountDeletion trigger works

- The trigger queries accounts whose `Id` is in `Trigger.old` and also appears in `SELECT AccountId FROM Opportunity`. The query uses `WITH USER_MODE`.
- For each matching account it calls `Trigger.oldMap.get(a.Id).addError('Cannot delete account with related opportunities.')`. This blocks the deletion and attaches that error message.

### 3. Writing the positive-case test

- Create the class with `SFDX: Create Apex Class`, using the `DefaultApexClass` template, the name `TestAccountDeletion`, and the directory `force-app/main/default/classes`.
- The class is annotated `@IsTest` and declared `private with sharing`. Its test method `TestDeleteAccountWithOneOpportunity` is also annotated `@IsTest` and is `static void`.
- The test method sets up its own data. It inserts an `Account` and then inserts an `Opportunity` linked to it through `AccountId`. The inserts use `insert as user`.
- It then calls `Database.delete(acct, false, AccessLevel.USER_MODE)` inside `Test.startTest()` and `Test.stopTest()`. The `false` argument means partial success is allowed, so no exception is thrown. The method returns a `Database.DeleteResult`.
- The test verifies the result with `Assert.isFalse(result.isSuccess())`, `Assert.isTrue(result.getErrors().size() > 0)`, and `Assert.areEqual('Cannot delete account with related opportunities.', result.getErrors()[0].getMessage())`.
- This is the positive case, because it checks the behavior the trigger was designed to produce.

### 4. Running the test

- Save the test class and open the Testing side panel from the Activity Bar.
- Search for `TestAccountDeletion`, hover over the class line, and click the run icon to run all test methods in the class.

### 5. Testing more scenarios and test data

- `TestAccountDeletion` has one test method that covers a single account record and only the positive case.
- Also test an account without opportunities, which should delete successfully, and bulk account deletions.
- Creating test data inside each test method becomes time-consuming as methods multiply. With many test methods, put data creation in a test utility class and call it from several methods. The next unit covers this.

### 6. Test.startTest and Test.stopTest

- `Test.startTest()` and `Test.stopTest()` delimit a block of code that gets a fresh set of governor limits.
- In this test, data setup uses two DML statements before the code under test runs. Putting only the code under test inside the block isolates the setup's limit usage from the test's, so you can check that your code stays within governor limits.
- Also use this block when testing asynchronous Apex.

### 7. Code coverage note and challenge preparation

- A known Developer Console issue stops code coverage from updating correctly when you run a subset of tests. To refresh coverage, use Test | Run All instead of Test | New Run.
- For the hands-on challenge, create a `Contact` trigger named `RestrictContactByName` that fires on `before insert, before update`.
- The trigger loops over `Trigger.New` and calls `c.AddError('The Last Name "'+c.LastName+'" is not allowed for DML')` when `c.LastName == 'INVALIDNAME'`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| `Test.startTest()` / `Test.stopTest()` | A method pair that delimits a block of code that gets a fresh set of governor limits. It isolates the code under test from the test-data setup and is also used when testing asynchronous Apex. |
| `Database.DeleteResult` | The object returned by `Database.delete()`. It reports whether the delete succeeded through `isSuccess()` and lists any errors through `getErrors()`. |
| Positive case | A test of the behavior the code was designed to produce. Here, the trigger blocks deletion of an account that has opportunities. |
| `@IsTest` | The annotation that marks a class or method as test code. |
| `addError()` | A method that attaches an error to a record or field. It prevents the DML operation from succeeding for that record. |
| Test utility class | A shared class that creates test data so that several test methods can reuse it. |
| `Assert` class | A class with methods such as `isTrue`, `isFalse` and `areEqual` that verify expected results in tests. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### AccountDeletion trigger

```apex
trigger AccountDeletion on Account (before delete) {
  // Prevent the deletion of accounts if they have related opportunities.
  for(Account a : [SELECT Id FROM Account
    WHERE Id IN (SELECT AccountId FROM Opportunity) AND
    Id IN :Trigger.old WITH USER_MODE]) {
    Trigger.oldMap.get(a.Id).addError('Cannot delete account with related opportunities.');
  }
}
```

### TestAccountDeletion test class

```apex
@IsTest
private with sharing class TestAccountDeletion {
  @IsTest
  static void TestDeleteAccountWithOneOpportunity() {
    Account acct = new Account(Name='Test Account');
    insert as user acct;
    Opportunity opp = new Opportunity(
      Name=acct.Name + ' Opportunity',
      StageName='Prospecting',
      CloseDate=System.today().addMonths(1),
      AccountId=acct.Id);
    insert as user opp;
    Test.startTest();
      Database.DeleteResult result = Database.delete(acct, false, AccessLevel.USER_MODE);
    Test.stopTest();
    Assert.isFalse(result.isSuccess());
    Assert.isTrue(result.getErrors().size() > 0);
    Assert.areEqual('Cannot delete account with related opportunities.',
      result.getErrors()[0].getMessage());
  }
}
```

### RestrictContactByName trigger (challenge)

```apex
trigger RestrictContactByName on Contact (before insert, before update) {
  //check contacts prior to insert or update for invalid data
  for(Contact c : Trigger.New) {
    if(c.LastName == 'INVALIDNAME') {
      //invalidname is invalid
      c.AddError('The Last Name "'+c.LastName+'" is not allowed for DML');
    }
  }
}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what `AccountDeletion` does and which event it uses.
- [ ] I can write a test class with `@IsTest` that sets up an account and an opportunity.
- [ ] I can explain why the test uses `Database.delete` with `allOrNone` false and a `Database.DeleteResult`.
- [ ] I can write assertions for `isSuccess()`, the error count, and the error message.
- [ ] I can explain what `Test.startTest()` and `Test.stopTest()` do.
- [ ] I can run all test methods in a class from the Testing side panel.
- [ ] I know to add tests for accounts without opportunities and for bulk deletes.
- [ ] I know when to use a test utility class.
- [ ] I know to use Test | Run All to refresh code coverage in the Developer Console.
- [ ] I can create the `RestrictContactByName` trigger for the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does the `AccountDeletion` trigger do?

- [ ] A. Deletes related opportunities when an account is deleted
- [x] **B. Prevents deletion of an account that has related opportunities** ✅
- [ ] C. Prevents creation of accounts without opportunities
- [ ] D. Sends an email when an account is deleted

**Answer:** B

> [!TIP]
>
> **Why:** It is a `before delete` trigger on `Account`. It calls `addError` on accounts that have related opportunities, which blocks their deletion.

### Question 2

Why does the test call `Database.delete(acct, false, AccessLevel.USER_MODE)` instead of a `delete` statement?

- [ ] A. The `delete` statement cannot run in tests
- [x] **B. With `allOrNone` set to false, no exception is thrown and the `DeleteResult` can be inspected for errors** ✅
- [ ] C. `Database.delete` bypasses triggers
- [ ] D. It gives the test more governor limits

**Answer:** B

> [!TIP]
>
> **Why:** Passing `false` for `allOrNone` makes failures come back in the `Database.DeleteResult` instead of as an exception. The test can then assert on `isSuccess()` and the error message. Triggers still fire.

### Question 3

What does the `Test.startTest()` / `Test.stopTest()` block give you?

- [x] **A. A fresh set of governor limits for the enclosed code** ✅
- [ ] B. Automatic code coverage
- [ ] C. Permission to skip test data setup
- [ ] D. Rollback of the trigger

**Answer:** A

> [!TIP]
>
> **Why:** The enclosed code gets a fresh set of governor limits. This isolates the limit usage of the data setup from the code under test.

### Question 4

Which assertions does the test make after the delete?

- [x] **A. `isSuccess()` is false** ✅
- [x] **B. `getErrors().size()` is greater than 0** ✅
- [x] **C. The first error message equals 'Cannot delete account with related opportunities.'** ✅
- [ ] D. The account still has zero opportunities

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The test asserts a failed result, at least one error, and the exact error message. It makes no assertion about the opportunity count.

### Question 5

Which additional scenarios should you test beyond this positive case?

- [x] **A. Deleting an account without opportunities** ✅
- [x] **B. Bulk account deletions** ✅
- [ ] C. Neither, because one test is enough
- [ ] D. Only deleting opportunities

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit says to test more scenarios, including deleting an account with no opportunities and bulk deletions, so the trigger works in all cases.

### Question 6

How can you avoid repeating test-data setup across many test methods?

- [x] **A. Put data creation in a test utility class and call it from the test methods** ✅
- [ ] B. Copy the code into every method
- [ ] C. Use production data
- [ ] D. Disable the trigger

**Answer:** A

> [!TIP]
>
> **Why:** A test utility class centralizes data creation so many test methods can reuse it. The next unit covers this.

### Question 7

A Developer Console issue affects code coverage when you run a subset of tests. What should you use to update coverage correctly?

- [ ] A. Test | New Run
- [x] **B. Test | Run All** ✅
- [ ] C. Test | Always Run Asynchronously
- [ ] D. Restart Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to use Test | Run All rather than Test | New Run to refresh coverage results.

### Question 8

In which events does the `RestrictContactByName` trigger fire?

- [ ] A. after insert, after update
- [x] **B. before insert, before update** ✅
- [ ] C. before delete
- [ ] D. before insert only

**Answer:** B

> [!TIP]
>
> **Why:** It is declared `on Contact (before insert, before update)`. It rejects any contact whose `LastName` is 'INVALIDNAME'.

### Question 9

Besides isolating setup limits, when else should you use `Test.startTest()` and `Test.stopTest()`?

- [x] **A. When testing asynchronous Apex** ✅
- [ ] B. When testing Visualforce markup only
- [ ] C. Never; they are optional for all code
- [ ] D. When creating custom objects

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to use this block when testing asynchronous Apex.

### Question 10

How do you run all test methods in `TestAccountDeletion` in the Web Console?

- [x] **A. Open the Testing side panel, search for the class, and click the run icon on the class line** ✅
- [ ] B. Run the trigger from Setup
- [ ] C. Use Data Loader
- [ ] D. Execute anonymous `AccountDeletion`

**Answer:** A

> [!TIP]
>
> **Why:** Open the Testing side panel from the Activity Bar, search for `TestAccountDeletion`, then hover over the class line and click the run icon.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A, B, C |
| 5 | A, B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Test Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_triggers)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Apex Testing**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Apex Unit Tests**](../01-get-started-with-apex-unit-tests/README.md) · [↪️ Next **3️⃣ Create Test Data for Apex Tests**](../03-create-test-data-for-apex-tests/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
