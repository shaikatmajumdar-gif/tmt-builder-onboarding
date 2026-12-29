# Create Test Data for Apex Tests

> [!NOTE]
>
> Section 3 of 3 · Module [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) · original page: [Create Test Data for Apex Tests](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to create reusable test data for Apex tests by using a test utility class. You build a `TestDataFactory` class with a method that creates accounts and related opportunities. You then refactor the `TestAccountDeletion` test class to call it. You also add tests for different conditions (an account with no opportunities, and bulk operations on 200 records). Finally, you run all test methods in the class from the Testing side panel and check that all four pass.

---
---

[↩️ Back to **Apex Testing**](../README.md) · [⬅️ Previous **2️⃣ Test Apex Triggers**](../02-test-apex-triggers/README.md)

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

### 1. Test utility classes

- A test utility class holds methods that test methods call to do useful tasks, such as setting up test data.
- `TestDataFactory` is a `public` class annotated with `@IsTest`, so it can be accessed only from a running test.
- Test utility classes are excluded from the org's code size limit.
- Putting data setup in a utility class makes it reusable across many test classes and keeps test methods short.

### 2. Creating the TestDataFactory class

- In the Web Console, open the Command Palette with Ctrl+Shift+P (Windows) or Cmd+Shift+P (macOS) and run `SFDX: Create Apex Class`.
- Choose the `DefaultApexClass` template, name the class `TestDataFactory`, and save it in `force-app/main/default/classes`.
- The class declares `public with sharing class TestDataFactory` with the `@IsTest` annotation.
- The static method `createAccountsWithOpps(Integer numAccts, Integer numOppsPerAcct)` creates `numAccts` accounts named `TestAccount0`, `TestAccount1`, and so on. It inserts them with `insert as user`.
- For each account it builds `numOppsPerAcct` opportunities with `Name`, `StageName='Prospecting'`, `CloseDate=System.today().addMonths(1)` and `AccountId` set to the parent account. A nested loop creates them.
- The total number of opportunities is `numOppsPerAcct * numAccts`.
- DML is done outside the loops: one insert for all accounts and one insert for all opportunities. This is the bulk-safe pattern.
- The method returns the list of new accounts, not the opportunities. You can still get the opportunities with a SOQL query that uses the Account-Opportunity relationship.

### 3. Calling utility methods from a test

- Replace inline data creation with `Account[] accts = TestDataFactory.createAccountsWithOpps(1,1);`, which returns one account with one opportunity.
- Wrap the action under test in `Test.startTest()` and `Test.stopTest()`.
- `Database.delete(accts[0], false, AccessLevel.USER_MODE)` returns a `Database.DeleteResult`. The `false` value (`allOrNone`) means a failure doesn't throw an exception.
- Verify the outcome with `Assert.isFalse(result.isSuccess())`, `Assert.isTrue(result.getErrors().size() > 0)` and `Assert.areEqual('Cannot delete account with related opportunities.', result.getErrors()[0].getMessage())`.

### 4. Testing different conditions

- One test method isn't enough. Test positive and negative cases, and single and bulk records.
- `TestDeleteAccountWithOneOpportunity` uses `createAccountsWithOpps(1,1)` and expects the deletion to fail.
- `TestDeleteAccountWithNoOpportunities` uses `createAccountsWithOpps(1,0)` and expects the deletion to succeed.
- `TestDeleteBulkAccountsWithOneOpportunity` uses `createAccountsWithOpps(200,1)`, deletes the whole list, and loops over the `Database.DeleteResult[]` to check that every deletion failed with the error message.
- `TestDeleteBulkAccountsWithNoOpportunities` uses `createAccountsWithOpps(200,0)` and checks that every deletion succeeded.
- 200 is the batch size a trigger processes at once, so it is a good bulk test size.

### 5. Running all test methods

- In the Web Console, click the Testing icon in the Activity Bar to open the Testing side panel.
- Search for `TestAccountDeletion`, hover over the class line, and click the run icon to run all of its test methods.
- Check the Test Results panel. All four tests should pass.
- The unit's challenge is worth 500 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Test utility class | An `@IsTest` class whose methods are called by test methods to perform tasks such as creating test data. It is excluded from the org's code size limit. |
| `TestDataFactory` | The name of the test utility class built in this unit. It contains `createAccountsWithOpps()`. |
| `@IsTest` | Annotation that marks a class or method as test code. A class marked with it can be accessed only from a running test. |
| `Database.DeleteResult` | The result of a `Database.delete` call. It offers `isSuccess()` and `getErrors()`. |
| `Test.startTest()` / `Test.stopTest()` | Methods that mark the section of the test where the code under test runs. That code gets a fresh set of governor limits. |
| Bulk testing | Testing with many records (such as 200) to check that code handles batches correctly. |
| `AccessLevel.USER_MODE` | Runs the operation with the current user's permissions, field-level security and sharing. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### TestDataFactory utility class

```apex
@IsTest
public with sharing class TestDataFactory {
  public static List<Account> createAccountsWithOpps(Integer numAccts, Integer numOppsPerAcct) {
    List<Account> accts = new List<Account>();
    for(Integer i=0;i<numAccts;i++) {
      accts.add(new Account(Name='TestAccount' + i));
    }
    insert as user accts;
    List<Opportunity> opps = new List<Opportunity>();
    for(Integer j=0;j<numAccts;j++) {
      Account acct = accts[j];
      for(Integer k=0;k<numOppsPerAcct;k++) {
        opps.add(new Opportunity(Name=acct.Name + ' Opportunity ' + k,
          StageName='Prospecting',
          CloseDate=System.today().addMonths(1),
          AccountId=acct.Id));
      }
    }
    insert as user opps;
    return accts;
  }
}
```

### Single-record test using the factory

```apex
@IsTest
static void TestDeleteAccountWithOneOpportunity() {
  Account[] accts = TestDataFactory.createAccountsWithOpps(1,1);
  Test.startTest();
    Database.DeleteResult result = Database.delete(accts[0], false, AccessLevel.USER_MODE);
  Test.stopTest();
  Assert.isFalse(result.isSuccess());
  Assert.isTrue(result.getErrors().size() > 0);
  Assert.areEqual('Cannot delete account with related opportunities.',
    result.getErrors()[0].getMessage());
}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what a test utility class is and why it is annotated `@IsTest`.
- [ ] I know test utility classes are excluded from the org's code size limit.
- [ ] I can describe the parameters and return value of `createAccountsWithOpps()`.
- [ ] I know why DML is called outside loops.
- [ ] I can write a test that uses the factory, `Test.startTest()`/`Test.stopTest()` and `Assert` methods.
- [ ] I can list the four test scenarios (single or bulk, with or without opportunities).
- [ ] I know how to run all tests in a class from the Testing side panel.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the characteristics of the `TestDataFactory` class in this unit?

- [x] **A. It is a public class annotated with `@IsTest` that can be accessed only from a running test** ✅
- [ ] B. It is a global class that runs in production triggers
- [ ] C. It counts against the org's code size limit
- [ ] D. It must be created in the Setup UI only

**Answer:** A

> [!TIP]
>
> **Why:** The class is `public` and annotated `@IsTest`, so only running tests can access it. Test utility classes are excluded from the org's code size limit, so the third option is wrong.

### Question 2

What does `TestDataFactory.createAccountsWithOpps(1,0)` do?

- [x] **A. Creates one account with no opportunities** ✅
- [ ] B. Creates no accounts and one opportunity
- [ ] C. Creates one account with one opportunity
- [ ] D. Throws an exception

**Answer:** A

> [!TIP]
>
> **Why:** The first parameter is the number of accounts and the second is the number of opportunities per account, so (1,0) gives one account and no opportunities.

### Question 3

How many opportunities does `createAccountsWithOpps(200,1)` create in total?

- [ ] A. 1
- [x] **B. 200** ✅
- [ ] C. 201
- [ ] D. 40,000

**Answer:** B

> [!TIP]
>
> **Why:** The total is `numOppsPerAcct * numAccts`, which is 1 * 200 = 200.

### Question 4

Why are the `insert` statements placed outside the loops in the factory method?

- [x] **A. To insert all records in one DML call and avoid governor limit problems** ✅
- [ ] B. Because DML can't run inside loops in test classes
- [ ] C. So the records are not committed
- [ ] D. To make the method return opportunities

**Answer:** A

> [!TIP]
>
> **Why:** Collecting records in a list and calling DML once is efficient and bulk-safe. Calling DML inside a loop risks hitting the DML statement limit.

### Question 5

What does `createAccountsWithOpps` return?

- [x] **A. A list of the new accounts** ✅
- [ ] B. A list of the new opportunities
- [ ] C. A map of accounts to opportunities
- [ ] D. Nothing (void)

**Answer:** A

> [!TIP]
>
> **Why:** It returns the list of new accounts. You can query the related opportunities with SOQL.

### Question 6

Which test methods does the final `TestAccountDeletion` class contain?

- [x] **A. Single account with one opportunity** ✅
- [x] **B. Single account with no opportunities** ✅
- [x] **C. Bulk accounts (200) with one opportunity each** ✅
- [x] **D. Bulk accounts (200) with no opportunities** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The updated class has four methods, one for each combination of single or bulk records, with or without opportunities.

### Question 7

In the bulk test where each account has an opportunity, what should each `Database.DeleteResult` show?

- [x] **A. `isSuccess()` is false and the error message is 'Cannot delete account with related opportunities.'** ✅
- [ ] B. `isSuccess()` is true
- [ ] C. No errors
- [ ] D. An empty result list

**Answer:** A

> [!TIP]
>
> **Why:** The trigger blocks deletion of accounts that have opportunities. Every result in the loop should therefore fail with that message.

### Question 8

Why is `false` passed as the second argument in `Database.delete(accts[0], false, AccessLevel.USER_MODE)`?

- [x] **A. It allows partial success, so failures come back as results and don't throw exceptions** ✅
- [ ] B. It disables the trigger
- [ ] C. It runs the delete in system mode
- [ ] D. It skips assertions

**Answer:** A

> [!TIP]
>
> **Why:** The `allOrNone` parameter set to false means errors are reported in the `DeleteResult` objects instead of throwing an exception. `AccessLevel.USER_MODE` is what sets user mode, and the trigger still runs.

### Question 9

How do you run all test methods in `TestAccountDeletion` in the Web Console?

- [x] **A. Open the Testing panel from the Activity Bar, search for the class, and click the run icon on the class line** ✅
- [ ] B. Run `SFDX: Create Apex Class`
- [ ] C. Deploy to production
- [ ] D. Call `Test.runAll()`

**Answer:** A

> [!TIP]
>
> **Why:** The Testing side panel lists test classes. Clicking the run icon next to the class runs all of its methods, and the results appear in the Test Results panel.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A, B, C, D |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Test Data for Apex Tests](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Apex Testing**](../README.md) · [⬅️ Previous **2️⃣ Test Apex Triggers**](../02-test-apex-triggers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
