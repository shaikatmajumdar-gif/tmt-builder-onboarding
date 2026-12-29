# Apex Testing

> [!NOTE]
>
> Study guide for the Trailhead module [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) · 3 sections · 29 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣ Apex Triggers**](../01-apex-triggers/README.md) · [↪️ Next **3️⃣ Sales Cloud Fundamentals**](../03-sales-cloud-fundamentals/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Apex Unit Tests](01-get-started-with-apex-unit-tests/README.md) · 10 questions
   - This unit introduces the Apex testing framework. You learn why Apex unit tests matter (quality, regression protection, and the deployment requirement), how to write a test class and test methods with `@IsTest`, how to use `Assert` methods, and how to run tests and read results in Web Console. You also learn how to raise code coverage by testing every branch, how to group test classes into a test suite, and how test data behaves (rolled back, isolated from org data unless `SeeAllData=true`). The unit ends with a hands-on challenge that uses a `VerifyDate` class.
2. [2️⃣ Test Apex Triggers](02-test-apex-triggers/README.md) · 10 questions
   - This unit shows how to write and run an Apex unit test for a trigger that fires on a single record operation. You test the `AccountDeletion` trigger, a `before delete` trigger on `Account` that blocks deletion of accounts that have related opportunities. You create a test class named `TestAccountDeletion`, set up test data inside the test method, and delete the account inside a `Test.startTest()` and `Test.stopTest()` block. You then check the `Database.DeleteResult` to confirm the trigger blocked the deletion. You also run all test methods in the class from the Testing side panel. The unit ends by asking you to create the `RestrictContactByName` trigger on `Contact` for the hands-on challenge.
3. [3️⃣ Create Test Data for Apex Tests](03-create-test-data-for-apex-tests/README.md) · 9 questions
   - This unit shows how to create reusable test data for Apex tests by using a test utility class. You build a `TestDataFactory` class with a method that creates accounts and related opportunities. You then refactor the `TestAccountDeletion` test class to call it. You also add tests for different conditions (an account with no opportunities, and bulk operations on 200 records). Finally, you run all test methods in the class from the Testing side panel and check that all four pass.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Apex Unit Tests

- [ ] Explain the benefits of Apex unit tests, including regression protection and deployment requirements.
- [ ] State the 75% coverage rule, that all tests must pass, and that triggers need some coverage.
- [ ] Write a private `@IsTest` test class with `@IsTest static` test methods.
- [ ] Use `Assert.areEqual(expected, actual, message)` with the correct parameter order.
- [ ] Run tests in Web Console, enable the coverage setting and read the results.
- [ ] Find uncovered lines and add tests for every branch.
- [ ] Create and run a test suite.
- [ ] Explain test data rollback, data isolation and `SeeAllData=true`.
- [ ] List test limitations: no emails, no callouts, and empty SOSL results.
- [ ] Create the `VerifyDate` class for the challenge.

### Test Apex Triggers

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

### Create Test Data for Apex Tests

- [ ] I can explain what a test utility class is and why it is annotated `@IsTest`.
- [ ] I know test utility classes are excluded from the org's code size limit.
- [ ] I can describe the parameters and return value of `createAccountsWithOpps()`.
- [ ] I know why DML is called outside loops.
- [ ] I can write a test that uses the factory, `Test.startTest()`/`Test.stopTest()` and `Assert` methods.
- [ ] I can list the four test scenarios (single or bulk, with or without opportunities).
- [ ] I know how to run all tests in a class from the Testing side panel.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣ Apex Triggers**](../01-apex-triggers/README.md) · [↪️ Next **3️⃣ Sales Cloud Fundamentals**](../03-sales-cloud-fundamentals/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
