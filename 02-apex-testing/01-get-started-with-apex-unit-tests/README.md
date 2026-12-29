# Get Started with Apex Unit Tests

> [!NOTE]
>
> Section 1 of 3 · Module [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) · original page: [Get Started with Apex Unit Tests](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Apex testing framework. You learn why Apex unit tests matter (quality, regression protection, and the deployment requirement), how to write a test class and test methods with `@IsTest`, how to use `Assert` methods, and how to run tests and read results in Web Console. You also learn how to raise code coverage by testing every branch, how to group test classes into a test suite, and how test data behaves (rolled back, isolated from org data unless `SeeAllData=true`). The unit ends with a hands-on challenge that uses a `VerifyDate` class.

---
---

[↩️ Back to **Apex Testing**](../README.md) · [↪️ Next **2️⃣ Test Apex Triggers**](../02-test-apex-triggers/README.md)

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

### 1. Why Apex unit tests matter

- The Apex testing framework lets you write and run tests for Apex classes and triggers.
- Tests confirm that classes and triggers work as expected.
- Tests form a suite of regression tests you can rerun whenever code changes, so updates don't break existing functionality.
- Tests are required to deploy Apex to production or distribute it to customers in packages.
- Apex code can only be written in a sandbox or developer org, not in production. It is deployed to production from a sandbox.
- Good tests deliver higher-quality apps to production users and increase package subscribers' trust.

### 2. Code coverage requirement

- Before deploying or packaging code, at least 75% of Apex code must be covered by tests, and all those tests must pass.
- Each trigger must also have some coverage.
- Don't write tests only to hit 75%. Test common use cases, including positive and negative cases, and bulk and single-record processing.
- Aim for the highest coverage possible. 75% is the minimum.

### 3. Test class and method syntax

- Test classes are annotated with `@IsTest`. They can be `private` or `public`. Use `private` for pure unit-test classes.
- Public test classes are typically used for test data factory classes.
- Classes annotated with `@IsTest` must be top-level classes.
- Test methods are also annotated with `@IsTest`. Method visibility (public or private) doesn't matter, because the framework can always access them.
- `@IsTest` can take multiple modifiers in parentheses, separated by spaces, such as `@IsTest(seeAllData=true)`.
- Test classes annotated with `@IsTest` don't count against the 6 MB Apex code limit per org.

### 4. The TemperatureConverter example and assertions

- `TemperatureConverter.FahrenheitToCelsius(Decimal fh)` computes `(fh - 32) * 5/9` and returns the result with `setScale(2)`.
- `TemperatureConverterTest` has test methods for a warm temperature (70 gives 21.11), the freezing point (32 gives 0), the boiling point (212 gives 100) and a negative temperature (-10 gives -23.33).
- `Assert.areEqual(expected, actual)` takes the expected value first and the actual value second. An optional third string parameter describes the comparison and is logged if the assertion fails.
- A failed assertion throws a fatal `AssertException` that can't be caught. The message looks like `System.AssertException: Assertion Failed: Boiling point temperature is not expected.: Expected: 0, Actual: 100.00`.
- If one test fails, the test run reports it, for example one out of four tests failed.
- Passing `null` to `FahrenheitToCelsius()` throws a `System.NullPointerException`. You can handle it by returning `null` for invalid input and adding a test for that behavior.
- Good tests also cover boundary values (minimum and maximum), positive and negative numbers, and invalid parameter values.

### 5. Running tests and viewing coverage in Web Console

- Before running tests, enable the Salesforcedx-vscode-apex-testing: Retrieve-test-code-coverage setting.
- Open the Testing side panel, search for the test class, then hover over it and click the run icon to run all its test methods.
- Passing tests show green checkmarks. Results are also written as JSON and Markdown files in `.sfdx/tools/testresults/apex`.
- Code coverage is generated automatically after a run. Rerun tests whenever you change Apex code to refresh coverage.
- Enable Highlight Apex Code Coverage while a class file is open to see covered (green) and uncovered (red) lines.

### 6. Increasing code coverage

- One test method can give full coverage for a simple class, but you should still test varied inputs.
- A common cause of less than 100% coverage is not exercising every branch of conditional code (`if`/`else`).
- In `TaskUtil.getTaskPriority()`, a test passing only `'NY'` gives 75% coverage, with six covered lines and two uncovered lines.
- The invalid-input branch (blank or longer than 2 characters, returns `null`) and the `'CA'` branch (returns `'High'`) need their own tests. After adding `testTaskHighPriority()` and `testTaskPriorityInvalid()`, coverage reaches 100%.
- The `==` operator compares strings case-insensitively, so `'ca'` equals `'CA'`.
- `Assert.isNull()` verifies a null result.

### 7. Test suites

- A test suite is a collection of Apex test classes that you run together, for example before a deployment or a Salesforce release.
- In Web Console, use the Command Palette (`SFDX: Create Apex Test Suite`), name the suite and pick the test classes. The example suite `TempConverterTaskUtilSuite` contains `TaskUtilTest` and `TemperatureConverterTest`.
- Run the suite from the Testing side panel by hovering over the suite name and clicking run.

### 8. Creating test data

- Records created in test methods aren't committed to the database. They're rolled back when the test finishes, so no cleanup is needed.
- By default, tests can't see pre-existing org data, except setup and metadata objects such as `User` or `Profile`. Create your own test data to make tests robust.
- To access org data (not a best practice), annotate the method with `@IsTest(SeeAllData=true)`.
- No separate database is used for tests, so unique-constraint fields can still cause errors when you insert duplicate records.

### 9. Test limitations (Tell Me More)

- Test methods don't send emails.
- Test methods can't make callouts to external services. Use mock callouts instead.
- SOSL searches in tests return empty results. Use `Test.setFixedSearchResults()` to define the records to return.
- You can run Apex tests with the Salesforce Apex Extension for Visual Studio Code.

### 10. Hands-on challenge preparation

- Create an Apex class named `VerifyDate` with the provided code.
- `CheckDates(date1, date2)` returns `date2` if it is within 30 days after `date1`. Otherwise it returns the last day of `date1`'s month.
- The private helpers are `DateWithin30Days` (false if `date2 < date1` or `date2 >= date1 + 30`) and `SetEndOfMonthDate`.
- Passing the challenge earns +500 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| @IsTest | Annotation that marks a top-level class or a method as containing test code. It accepts modifiers such as `seeAllData=true`. |
| Code coverage | The percentage of Apex code lines executed by tests. At least 75% is required for deployment or packaging, and all tests must pass. |
| Assert.areEqual | Method that compares an expected value (first parameter) with an actual value (second parameter), with an optional message as a third parameter. |
| AssertException | Fatal exception, which can't be caught, thrown when an assertion fails. |
| Test suite | A collection of Apex test classes that you run together. |
| SeeAllData=true | `@IsTest` modifier that gives a test access to pre-existing org data. Not a best practice. |
| Regression tests | Tests rerun after code changes to make sure existing functionality still works. |
| Boundary conditions | The minimum and maximum values a method can handle. Tests should include them. |
| Test.setFixedSearchResults() | Method that defines the records a SOSL search returns in a test, since SOSL returns empty results in tests by default. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Basic test class structure

```apex
@IsTest
private with sharing class MyTestClass {
  @IsTest static void myTest() {
    // code_block
  }
}
```

### TemperatureConverter and a test method

```apex
public with sharing class TemperatureConverter {
  public static Decimal FahrenheitToCelsius(Decimal fh) {
    Decimal cs = (fh - 32) * 5/9;
    return cs.setScale(2);
  }
}

@IsTest
private with sharing class TemperatureConverterTest {
  @IsTest static void testBoilingPoint() {
    Decimal celsius = TemperatureConverter.FahrenheitToCelsius(212);
    Assert.areEqual(100, celsius, 'Boiling point temperature is not expected.');
  }
}
```

### Covering all branches of TaskUtil

```apex
@IsTest
private with sharing class TaskUtilTest {
  @IsTest
  static void testTaskPriority() {
    String pri = TaskUtil.getTaskPriority('NY');
    Assert.areEqual('Normal', pri);
  }
  @IsTest
  static void testTaskHighPriority() {
    String pri = TaskUtil.getTaskPriority('CA');
    Assert.areEqual('High', pri);
  }
  @IsTest
  static void testTaskPriorityInvalid() {
    String pri = TaskUtil.getTaskPriority('Montana');
    Assert.isNull(pri);
  }
}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the minimum percentage of Apex code that must be covered by tests to deploy to production or package?

- [ ] A. 50%
- [x] **B. 75%** ✅
- [ ] C. 90%
- [ ] D. 100%

**Answer:** B

> [!TIP]
>
> **Why:** At least 75% of Apex code must be covered, and all the tests must pass. Each trigger must also have some coverage.

### Question 2

Which statements about test classes annotated with `@IsTest` are true?

- [x] **A. They must be top-level classes.** ✅
- [x] **B. They can be declared private or public.** ✅
- [ ] C. They count toward the 6 MB Apex code limit.
- [x] **D. Test method visibility (public or private) doesn't matter.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** `@IsTest` classes must be top-level and can be private or public. The framework can always access test methods. Test classes don't count toward the 6 MB limit.

### Question 3

In `Assert.areEqual(100, celsius, 'msg')`, what is the role of the third parameter?

- [ ] A. The expected value
- [ ] B. The actual value
- [x] **C. A message logged if the assertion fails** ✅
- [ ] D. The tolerance of the comparison

**Answer:** C

> [!TIP]
>
> **Why:** The first parameter is the expected value and the second is the actual value. The optional third string describes the comparison and is logged on failure.

### Question 4

What happens when an assertion fails in a test method?

- [ ] A. A catchable exception is thrown and the test continues
- [x] **B. A fatal `AssertException` that can't be caught is thrown and the test fails** ✅
- [ ] C. The failure is ignored but logged
- [ ] D. All other test methods in the class are skipped

**Answer:** B

> [!TIP]
>
> **Why:** A failed assertion throws an `AssertException`, which is fatal and can't be caught. The test run reports that test as failed, for example 1 of 4.

### Question 5

A test for `TaskUtil.getTaskPriority()` passes only `'NY'` and gives 75% coverage. What do you add to reach 100%?

- [ ] A. Another test with `'NY'`
- [x] **B. Tests passing `'CA'` and an invalid state such as `'Montana'`** ✅
- [ ] C. `@IsTest(SeeAllData=true)`
- [ ] D. A test suite

**Answer:** B

> [!TIP]
>
> **Why:** The uncovered lines are the invalid-input return and the `'CA'` branch. Tests that exercise those branches cover them.

### Question 6

What happens to records created in a test method?

- [ ] A. They're committed to the database
- [x] **B. They're rolled back when the test finishes** ✅
- [ ] C. They stay until manually deleted
- [ ] D. They're stored in a separate test database

**Answer:** B

> [!TIP]
>
> **Why:** Records created in tests are rolled back when the test finishes. No separate database is used, which is why unique-constraint fields can still cause errors.

### Question 7

By default, which data can an Apex test access?

- [ ] A. All data in the org
- [ ] B. Only data created by the current user
- [x] **C. Only data it creates itself, plus setup and metadata objects such as `User` and `Profile`** ✅
- [ ] D. No data at all

**Answer:** C

> [!TIP]
>
> **Why:** Tests are isolated from org data by default. Use `@IsTest(SeeAllData=true)` to access it, though that is not a best practice.

### Question 8

Which of these is true about test methods?

- [ ] A. They can send emails
- [ ] B. They can make real callouts to external services
- [x] **C. SOSL searches return empty results unless `Test.setFixedSearchResults()` is used** ✅
- [ ] D. They can only run in production

**Answer:** C

> [!TIP]
>
> **Why:** Test methods don't send emails and can't make callouts (use mocks). SOSL returns empty results unless fixed results are set.

### Question 9

What is a test suite?

- [ ] A. A single test method with several assertions
- [x] **B. A collection of Apex test classes that you run together** ✅
- [ ] C. A report of code coverage
- [ ] D. A package for the AppExchange

**Answer:** B

> [!TIP]
>
> **Why:** A test suite groups test classes so you can run them together without running every test in the org.

### Question 10

What does passing `null` to `FahrenheitToCelsius()` do in the original class?

- [ ] A. Returns 0
- [ ] B. Returns null
- [x] **C. Throws a `System.NullPointerException`** ✅
- [ ] D. Throws a compile error

**Answer:** C

> [!TIP]
>
> **Why:** The runtime dereferences the null parameter when evaluating the formula, so it throws a `System.NullPointerException`. You can add a null check that returns `null` and test it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, D |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | C |
| 9 | B |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Apex Unit Tests](https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Apex Testing**](../README.md) · [↪️ Next **2️⃣ Test Apex Triggers**](../02-test-apex-triggers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
