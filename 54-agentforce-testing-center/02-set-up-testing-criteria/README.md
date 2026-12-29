# Set Up Testing Criteria

> [!NOTE]
>
> Section 2 of 4 · Module [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing) · original page: [Set Up Testing Criteria](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/set-up-testing-criteria)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to prepare test criteria for an Agentforce agent in the Agentforce Testing Center. You learn why you test (to reach an acceptable level of risk), the difference between positive and negative testing, how to set up a Developer Edition org with Agentforce Testing Center, how to turn on Agentforce, which permissions are needed, how to download the CSV testing template, what each column means, and how to create and save a test suite. The hands-on challenge is worth 500 points.

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **1️⃣ Trust Your Agents**](../01-trust-your-agents/README.md) · [↪️ Next **3️⃣ Use AI to Generate Tests**](../03-use-ai-to-generate-tests/README.md)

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

### 1. What to test

- Testing aims to achieve an acceptable level of risk for your agent.
- After manual testing in Agentforce Builder and updating instructions, subagents, actions, filters and guardrails, you store tests in the Agentforce Testing Center so you can run them repeatedly.
- Customers, hackers and sometimes employees may ask unexpected questions or try to get around restrictions or manipulate the model's output. Add these scenarios to your tests.
- Positive testing checks valid, expected input and behavior. Negative testing checks invalid or unexpected input and confirms the agent still responds correctly. Using both makes a more robust test suite.
- Example: for an email input, test a correct email (positive) and an incorrect email (negative), and check that the right response is returned in each case.

### 2. Org setup and turning on Agentforce

- Use the special free Developer Edition org that contains Agentforce Testing Center and sample data. It is designed for this badge and might not work for others.
- Sign up with an active email and a unique username that looks like an email address (it need not be a real mailbox). Verify via the activation email, then set your password and challenge question.
- Connect the org to Trailhead from the Challenge section: click the org name, then Connect Org, log in, click Allow, then click Yes! Save it.
- To turn on Agentforce: Setup, then Einstein Setup, and verify Einstein is On (if it is already On, turn it Off and back On). Refresh the browser. Then open Salesforce Go, search for Agentforce (Default), select Set Up, then Get Started, then Turn On.
- Once Agentforce is enabled, the Agentforce Testing Center is available.

### 3. Permissions

- To use Agentforce (Default), users need the Access Agentforce Default Agent permission set group, or be an admin with the Customize Application permission.
- Users who previously accessed Agentforce (Default) with only Modify Metadata no longer have access.
- Legacy Testing Center in Setup needs either: Manage AI Agents AND the required permissions for your agent type AND System Admin profile; or Customize Application AND System Admin profile.
- The new Testing Center in Agentforce Studio supports non-admin users. Add Manage Agentforce Grids AND Manage Agentforce Testing to an existing permission set. No System Administrator profile is required.

### 4. Getting the testing template

- From Setup, use Quick Find to open Testing Center and click New Test Suite.
- Select an agent (Einstein Copilot or Agentforce (Default)), enter a test name such as template, and click Next.
- Open the Upload Test Cases tab and click the CSV template link to download testing_template.csv.
- Close the New Test Suite without saving, because you only needed the template.
- Open the CSV in a text editor. Each line is a test case and the top row is the header naming the columns.

### 5. Parts of test criteria (CSV columns)

- Conversation History: optional prior messages as JSON with role (user or agent) and message.
- Utterance: the question or request the agent receives, for example Summarize account Acme.
- Expected Subagent: the subagent the utterance should trigger. Use the API name, not the label (for example OOTBSingleRecordSummary).
- Expected Actions: a list in brackets, with each action in single quotes separated by commas, for example ['IdentifyRecordByName', 'SummarizeRecord']. Use API names, not labels. One or more actions can be used.
- Expected Response: a description of what the response should cover, for example summary of Account details are shown.
- The only required columns are Utterance and at least one other column. Empty values are treated as failures.
- Include utterances for both positive and negative results, with appropriate subagents, actions and responses.

### 6. Running your tests

- Running tests consumes requests and credits.
- Testing agents can modify CRM data, so use the Testing Center only in a sandbox environment.
- Steps: Setup, then Testing Center, then New Test Suite. Pick the agent (each test runs against only one agent). Enter a name such as Test Agentforce v1 and a natural-language description. Click Next.
- Test Conditions lets you specify Context Variables the agent uses when it needs input values. Skip them if not needed and click Next.
- On the Upload Test Cases tab choose Upload File and select the CSV, then click Next and Save.
- Use versions and specific test names so tests are easy to tell apart.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Testing Center | The tool in Setup where you store, upload and repeatedly run test cases against an agent. |
| Positive testing | Testing valid, expected input and behavior. |
| Negative testing | Testing invalid, unexpected or wrong input to confirm the agent responds correctly. |
| Utterance | A question or request that the agent can receive. |
| Expected Subagent | The API name of the subagent that an utterance should trigger. |
| Expected Actions | A bracketed list of action API names, each in single quotes and separated by commas, that the agent should use. |
| Expected Response | A description of what the agent's response should cover. |
| Conversation History | Optional JSON of earlier user and agent messages that provides context for the utterance. |
| Context Variables | Input values specified in Test Conditions that agents use when they need them during tests. |
| testing_template.csv | The CSV template downloaded from the New Test Suite Upload Test Cases tab, showing the columns and example test cases. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Expected Actions list format

```text
['IdentifyRecordByName', 'SummarizeRecord']
```

### Template CSV columns

```text
Conversation History,Utterance,Expected Subagent,Expected Actions,Expected Response
```

### Conversation History format

```json
[{"role":"user","message":"Show me all accounts"},{"role":"agent","message":"Your have account A, account B and account C."}]
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain positive versus negative testing with an example.
- [ ] I know how to turn on Agentforce in the Developer Edition org.
- [ ] I know the permissions needed for the legacy and new Testing Centers.
- [ ] I can list the steps to download testing_template.csv.
- [ ] I can name the five CSV columns and say what each is for.
- [ ] I remember that subagents and actions use API names, and the Expected Actions list format.
- [ ] I know that only Utterance plus one other column is required and that empty values fail.
- [ ] I know to run tests only in a sandbox because they use credits and can modify data.
- [ ] I can create and save a new test suite by uploading a CSV.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of testing an agent, according to this unit?

- [ ] A. To guarantee the agent never makes any mistake
- [x] **B. To achieve an acceptable level of risk for the agent** ✅
- [ ] C. To replace manual testing in Agentforce Builder
- [ ] D. To train the underlying model

**Answer:** B

> [!TIP]
>
> **Why:** The unit says testing is about reaching an acceptable level of risk. Zero errors is not realistic. The Testing Center stores tests to rerun after manual testing, and it does not replace that testing or train the model.

### Question 2

Which are examples of negative testing?

- [ ] A. Entering a valid email and checking the expected reply
- [x] **B. Entering an incorrect email and checking the correct error-type response** ✅
- [x] **C. Sending an unexpected request that tries to bypass restrictions** ✅
- [ ] D. Summarizing an existing account by name

**Answer:** B, C

> [!TIP]
>
> **Why:** Negative testing covers invalid, unexpected or wrong input, such as a bad email or attempts to get around restrictions. Valid, expected requests are positive tests.

### Question 3

How do you get the testing template CSV?

- [ ] A. Download it from Trailhead's Resources section
- [x] **B. Testing Center, then New Test Suite, then Upload Test Cases tab, then the CSV template link** ✅
- [ ] C. Export it from Agentforce Builder
- [ ] D. Create a permission set that generates it

**Answer:** B

> [!TIP]
>
> **Why:** The template is downloaded from the Upload Test Cases tab of New Test Suite. You can then close the suite without saving.

### Question 4

In the template, which value should be used for Expected Subagent and Expected Actions?

- [ ] A. The labels
- [x] **B. The API names** ✅
- [ ] C. The descriptions
- [ ] D. The record IDs

**Answer:** B

> [!TIP]
>
> **Why:** The unit stresses that the subagent and actions must be API names, not labels.

### Question 5

Which is the correct format for multiple expected actions?

- [ ] A. IdentifyRecordByName; SummarizeRecord
- [x] **B. ['IdentifyRecordByName', 'SummarizeRecord']** ✅
- [ ] C. {IdentifyRecordByName, SummarizeRecord}
- [ ] D. "IdentifyRecordByName" "SummarizeRecord"

**Answer:** B

> [!TIP]
>
> **Why:** Actions are set in a bracketed list, each in single quotes and separated by commas.

### Question 6

Which columns are required in the test CSV?

- [ ] A. All five columns
- [x] **B. Utterance and at least one other column** ✅
- [ ] C. Only Expected Response
- [ ] D. Conversation History and Utterance

**Answer:** B

> [!TIP]
>
> **Why:** Only Utterance and at least one other column are required. Empty values are treated as failures.

### Question 7

Why should you run the Testing Center only in a sandbox?

- [x] **A. Tests are not allowed in production licenses** ✅
- [x] **B. Testing agents can modify CRM data** ✅
- [ ] C. The CSV upload only works in sandboxes
- [ ] D. Sandboxes do not consume credits

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit warns that testing agents can modify CRM data, so a sandbox avoids issues. Option 0 is not stated in the unit and is incorrect, and tests still consume requests and credits.

### Question 8

Which permissions let a non-admin user work in the new Testing Center in Agentforce Studio?

- [x] **A. Manage Agentforce Grids and Manage Agentforce Testing** ✅
- [ ] B. Modify Metadata only
- [ ] C. Customize Application plus System Admin profile
- [ ] D. Manage AI Agents plus System Admin profile

**Answer:** A

> [!TIP]
>
> **Why:** The new Testing Center supports non-admins when Manage Agentforce Grids and Manage Agentforce Testing are added to a permission set. The other options belong to the legacy Testing Center or no longer grant access.

### Question 9

How many agents can a single test suite run against?

- [x] **A. Only one agent** ✅
- [ ] B. Up to two agents
- [ ] C. All agents in the org
- [ ] D. Any number chosen at upload

**Answer:** A

> [!TIP]
>
> **Why:** Each test runs against only one agent, chosen in Select an Agent.

### Question 10

In the New Test Suite flow, what is the Test Conditions step used for?

- [ ] A. Choosing the agent
- [x] **B. Specifying Context Variables the agent uses when it needs input values** ✅
- [ ] C. Selecting the CSV file
- [ ] D. Granting permissions

**Answer:** B

> [!TIP]
>
> **Why:** Test Conditions lets you specify Context Variables. It can be skipped when they are not needed, as in this unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B, C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up Testing Criteria](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/set-up-testing-criteria)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **1️⃣ Trust Your Agents**](../01-trust-your-agents/README.md) · [↪️ Next **3️⃣ Use AI to Generate Tests**](../03-use-ai-to-generate-tests/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
