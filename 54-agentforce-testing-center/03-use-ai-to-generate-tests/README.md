# Use AI to Generate Tests

> [!NOTE]
>
> Section 3 of 4 · Module [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing) · original page: [Use AI to Generate Tests](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/use-ai-to-generate-tests)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use AI in Agentforce Studio Tests to generate synthetic test cases (interactions) from an agent's subagents and actions, then run them as a batch to see which subagents and actions the agent chooses. You learn what makes a good test dataset (volume, diversity, quality), the steps to create a generated test suite, and the cautions about credits and CRM data. The unit ends with a hands-on challenge worth 500 points in your Developer Edition org.

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **2️⃣ Set Up Testing Criteria**](../02-set-up-testing-criteria/README.md) · [↪️ Next **4️⃣ View Test Results**](../04-view-test-results/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Why generate tests with AI

- Manually creating a diverse, scalable set of test scenarios is time-consuming and complex.
- Agentforce Studio Tests can use AI to generate hundreds of synthetic interactions based on the agent's subagents and actions, which are used as test cases.
- The tests run automatically in parallel, so you can see what subagents and actions the agent chooses.
- You then iterate by adjusting agent instructions and guardrails. This saves time compared with manually testing many conversation variations and gets you to a more trusted agent faster.

### 2. Three quality attributes of a good test dataset

- Volume: enough test cases to give comprehensive coverage of different scenarios and edge cases.
- Diversity: a wide range of inputs, contexts and variations, to test the agent's adaptability across real-world use cases.
- Quality: well-defined, accurate and relevant test cases that align with the agent's objectives.

### 3. Important cautions

- Running tests consumes requests and credits (see Considerations for Testing Center).
- Testing agents can modify CRM data, so use the Agentforce Testing Center only in a sandbox environment.
- For the challenge, use the special Developer Edition org created in the previous unit.

### 4. Steps for batch testing with generated cases

- From the App Launcher, search for and select Agentforce Studio, then click Tests.
- Click New Test Suite and select Agent, then choose Einstein Copilot or Agentforce (Default).
- Test Name: `Generated Test Agentforce v1`. Description: `Test cases for Agentforce to verify account summaries and details`. Click Next.
- Select Generate Test Cases.
- Test Focus: describe realistic customer inquiries about their user account, orders and general product questions. This is also where you can define how many cases are positive and negative to create diversity.
- Number of Test Cases: leave at 3. Generate Test Cases From: leave all checked. Customer Personas: select Default Persona. Click Next.
- Click Generate Test Cases and wait. You may need to refresh the browser because generation can take a while.
- Click Run Test.
- After the tests are created, you can download them to check the agent is doing what you want and fine-tune the agent as needed. The next unit covers results and troubleshooting in Agentforce Builder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Studio Tests | The area in Agentforce Studio where you create test suites, generate test cases with AI and run them. |
| Synthetic interactions | AI-generated sample customer conversations, based on the agent's subagents and actions, used as test cases. |
| Batch testing | Running many test cases automatically, in parallel, to see which subagents and actions the agent selects. |
| Test Focus | A field where you describe the kind of inquiries to generate, including the mix of positive and negative cases. |
| Customer persona | A profile (for example Default Persona) used when generating test cases to represent the customer asking. |
| Volume, diversity, quality | The three attributes of a good test case dataset. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why AI-generated tests save time over manual testing
- [ ] Recall volume, diversity and quality
- [ ] List the steps from App Launcher to Run Test
- [ ] Know where to set positive/negative mix (Test Focus)
- [ ] Remember tests use credits and can change CRM data, so use a sandbox
- [ ] Know that the challenge uses the Developer Edition org from the previous unit and is worth 500 points

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are the three quality attributes of a good test case dataset?

- [x] **A. Volume, Diversity, Quality** ✅
- [ ] B. Speed, Cost, Security
- [ ] C. Volume, Latency, Persona
- [ ] D. Diversity, Governance, Cost

**Answer:** A

> [!TIP]
>
> **Why:** The unit names volume (coverage), diversity (varied inputs and contexts) and quality (accurate, relevant cases aligned with objectives).

### Question 2

What are AI-generated test cases based on in Agentforce Studio Tests?

- [x] **A. The agent's subagents and actions** ✅
- [ ] B. Only the org's Apex classes
- [ ] C. Only past customer cases
- [ ] D. Only the agent's name and description

**Answer:** A

> [!TIP]
>
> **Why:** The AI generates synthetic interactions based on the agent's subagents and actions.

### Question 3

Where would you define the ratio of positive to negative test cases?

- [ ] A. Test Name
- [x] **B. Test Focus** ✅
- [ ] C. Customer Personas
- [ ] D. Description

**Answer:** B

> [!TIP]
>
> **Why:** The Test Focus field is where you can also define how many cases are positive and negative to add diversity.

### Question 4

Which precautions apply when running agent tests? (Select all that apply.)

- [x] **A. Running tests consumes requests and credits** ✅
- [x] **B. Testing agents can modify CRM data, so use a sandbox** ✅
- [ ] C. Tests never affect data
- [ ] D. Tests run for free

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit warns that tests consume requests and credits and can modify CRM data, so use a sandbox.

### Question 5

How do the generated tests run?

- [ ] A. One at a time manually
- [x] **B. Automatically in parallel** ✅
- [ ] C. Only overnight
- [ ] D. Only through Apex

**Answer:** B

> [!TIP]
>
> **Why:** The tests run automatically in parallel to show which subagents and actions the agent chooses.

### Question 6

In the hands-on steps, what is the default Number of Test Cases you leave in place?

- [ ] A. 1
- [x] **B. 3** ✅
- [ ] C. 10
- [ ] D. 100

**Answer:** B

> [!TIP]
>
> **Why:** The instructions say to leave Number of Test Cases at 3.

### Question 7

What is the correct order of the final steps?

- [ ] A. Run Test, then Generate Test Cases
- [x] **B. Generate Test Cases, wait (refresh if needed), then Run Test** ✅
- [ ] C. Select Persona, then Run Test, then Generate
- [ ] D. Download results, then Generate

**Answer:** B

> [!TIP]
>
> **Why:** You click Generate Test Cases, wait for generation (possibly refreshing the browser), and then click Run Test.

### Question 8

After test results show problems, what does the unit suggest you do?

- [ ] A. Delete the agent
- [x] **B. Iterate by adjusting agent instructions and guardrails** ✅
- [ ] C. Disable all subagents
- [ ] D. Ignore it until deployment

**Answer:** B

> [!TIP]
>
> **Why:** You iterate by adjusting instructions and guardrails, and fine-tune the agent as needed.

### Question 9

Where do you start to create a generated test suite?

- [ ] A. Setup > Flows
- [x] **B. App Launcher > Agentforce Studio > Tests > New Test Suite** ✅
- [ ] C. Developer Console
- [ ] D. Data Loader

**Answer:** B

> [!TIP]
>
> **Why:** Open Agentforce Studio from the App Launcher, click Tests, then New Test Suite and select Agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | B |
| 4 | A, B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use AI to Generate Tests](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/use-ai-to-generate-tests)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **2️⃣ Set Up Testing Criteria**](../02-set-up-testing-criteria/README.md) · [↪️ Next **4️⃣ View Test Results**](../04-view-test-results/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
