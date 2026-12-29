# View Test Results

> [!NOTE]
>
> Section 4 of 4 · Module [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing) · original page: [View Test Results](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/view-test-results)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows you how to open and read the results of an Agentforce test run in Agentforce Studio. It then shows how to troubleshoot a failed test by manually trying the same utterance in Agentforce Builder. It closes with the benefits of repeated testing, including positive and negative test criteria and test-driven development (TDD) for agents. The example continues from the previous unit's test suite, `Generated Test Agentforce v1`, run against the Einstein Copilot or Agentforce (Default) agent.

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **3️⃣ Use AI to Generate Tests**](../03-use-ai-to-generate-tests/README.md)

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

### 1. Viewing test results in Agentforce Studio

- Navigation: App Launcher, then search for and select Agentforce Studio, then select Tests, then select the test suite (for example, Generated Test Agentforce v1), then select Run History.
- Run History shows the Status, Results, and Run By for each time the test suite is run.
- Select the Started On time of a run to open its results.
- The Test Results section has these columns: Scenario, Success Criteria, Success Criteria Evaluation, and Agent Conversation. The unit's text spells the first column 'Scenaria'.
- Clicking View Session opens the Agent Conversation panel. It shows the conversations and responses for the test.
- Results are available in a Preview version and a JSON version.
- Actual Actions in the results are the actions the agent actually ran. Compare them with the Expected Action in the test criteria.

### 2. Troubleshooting with Agentforce Builder

- Agentforce Builder lets you manually test an utterance in the Conversation Preview. This is a form of manual testing.
- Manual testing shows the subagents, actions, and responses the agent chooses, so you can dig into why a test failed.
- To open it: from Setup, search Agentforce Agents in Quick Find, open the dropdown for the agent, and select Open in Builder.
- Example utterance: `Please update the email address for Ilsa Galgey to new_email@example.com.` The agent might ask you to confirm. Click Confirm or enter Yes.
- The center screen shows Session Started, User Prompt, Subagent Selected, and so on. Action Launched shows the Identify Record by Name (`IdentifyRecordByName`) action was called.
- In the example, the Expected Action criteria expected three actions, and the test failed because of the wrong expectation.

### 3. Options after a failed test

- Option 1: change the test's Expected Action to just `IdentifyRecordByName` and `ExtractFieldsAndValuesFromUserInput`.
- Option 2: change the test utterance if it was supposed to invoke both actions.
- Changing the utterance and checking Actual Actions in the results lets you iterate: change the test, rerun it, and verify the agent does what is expected.
- Option 3: treat the result as a negative test. Add another test with the positive criteria so that the criteria is still covered.
- The more tests and different test criteria you have, the higher the confidence and trust in the agent.

### 4. Agentforce testing benefits

- Detailed positive and negative test criteria build and maintain confidence and trust in your agents among users and customers.
- Repeated test runs let you quickly find out whether changes to an agent hurt outcomes.
- You can write the testing criteria first, run the tests, and then build the new functionality until the tests pass. This is test-driven development (TDD).
- Resource: Salesforce Help, Batch Test with Agentforce Testing Center.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Studio | The area, opened from the App Launcher, where you find Tests, test suites, and run history. |
| Run History | A test suite view showing the Status, Results, and Run By for each run. |
| Success Criteria Evaluation | A Test Results column showing how the result was evaluated against the success criteria. |
| View Session | An option that opens the Agent Conversation panel with the conversation and responses for a test, in Preview or JSON. |
| Actual Actions | The actions the agent actually ran for a test utterance. Compare them with the Expected Action. |
| Agentforce Builder | The tool where you open an agent and use Conversation Preview to manually test utterances. |
| Conversation Preview | The panel in Agentforce Builder where you enter utterances to see the subagent, actions, and responses. |
| Negative test | A test that checks for a result that should not happen. It is added alongside a positive test. |
| Test-driven development (TDD) | Creating test criteria first, then building functionality until the tests pass. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can navigate to Run History for a test suite in Agentforce Studio.
- [ ] I can name the Test Results columns and explain View Session, Preview, and JSON.
- [ ] I know Actual Actions are the actions the agent ran.
- [ ] I can open an agent in Agentforce Builder and manually test an utterance in Conversation Preview.
- [ ] I can explain the three options for handling a failed test.
- [ ] I can explain positive and negative tests and TDD for agents.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which part of the test results does Actual Actions represent?

- [ ] A. The expected action
- [ ] B. Pass or fail if the actual action matched
- [x] **C. The actions the agent ran** ✅
- [ ] D. The subagent the agent chose

**Answer:** C

> [!TIP]
>
> **Why:** Actual Actions lists the actions the agent really ran. The expected action is a separate test criterion. Pass or fail is the evaluation result. The subagent is shown separately, as Subagent Selected.

### Question 2

Agentforce Builder allows for conducting which type of testing?

- [x] **A. Manual testing** ✅
- [ ] B. Single action testing
- [ ] C. Batch testing
- [ ] D. Single subagent testing

**Answer:** A

> [!TIP]
>
> **Why:** The unit says that using Conversation Preview in Agentforce Builder is a form of manual testing. Batch testing is done with test suites in Agentforce Studio.

### Question 3

Where do you find the run history of a test suite?

- [ ] A. Setup, then Flows
- [x] **B. Agentforce Studio, then Tests, then the test suite, then Run History** ✅
- [ ] C. Agentforce Builder, then Conversation Preview
- [ ] D. Developer Console

**Answer:** B

> [!TIP]
>
> **Why:** Run History is in the test suite within Agentforce Studio, under Tests.

### Question 4

What does Run History show for each run of a test suite?

- [x] **A. Status, Results, and Run By** ✅
- [ ] B. Only the pass percentage
- [ ] C. Only the utterance
- [ ] D. The agent's source code

**Answer:** A

> [!TIP]
>
> **Why:** Run History shows the Status, Results, and Run By for each run.

### Question 5

Which are columns in the Test Results section?

- [x] **A. Scenario** ✅
- [x] **B. Success Criteria** ✅
- [x] **C. Success Criteria Evaluation** ✅
- [x] **D. Agent Conversation** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The Test Results section displays all four columns.

### Question 6

What does clicking View Session do?

- [ ] A. Deletes the test run
- [x] **B. Opens the Agent Conversation panel with the conversations and responses, in Preview and JSON versions** ✅
- [ ] C. Reruns the test suite
- [ ] D. Opens Setup

**Answer:** B

> [!TIP]
>
> **Why:** View Session opens the Agent Conversation panel. It offers Preview and JSON versions of the results.

### Question 7

In the example, the test failed because Expected Action listed three actions, but the agent called only `IdentifyRecordByName` and `ExtractFieldsAndValuesFromUserInput`. What was the cause?

- [ ] A. The agent was broken
- [x] **B. The wrong expectation in the test** ✅
- [ ] C. The agent could not find the record
- [ ] D. A permission error

**Answer:** B

> [!TIP]
>
> **Why:** The unit states the failure is due to the wrong expectation. You can change the Expected Action or the utterance.

### Question 8

Which are valid ways to handle the failed test in the example?

- [x] **A. Change Expected Action to just the two actions that ran** ✅
- [x] **B. Change the utterance if it was supposed to invoke all the expected actions** ✅
- [x] **C. Add a positive test and use the existing one as a negative test** ✅
- [ ] D. Delete the agent

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists these three options. Deleting the agent is not suggested.

### Question 9

What is test-driven development (TDD) for agents?

- [ ] A. Building the agent, then never testing it
- [x] **B. Creating test criteria first, running the tests, then building functionality until they pass** ✅
- [ ] C. Testing only in production
- [ ] D. Using only manual tests

**Answer:** B

> [!TIP]
>
> **Why:** With TDD you write the tests first and then build the agent functionality to make them pass.

### Question 10

Why do repeated test runs help?

- [ ] A. They remove the need for test criteria
- [x] **B. They show quickly whether changes to an agent hurt outcomes** ✅
- [ ] C. They make the agent faster
- [ ] D. They automatically fix failures

**Answer:** B

> [!TIP]
>
> **Why:** Repeated runs let you quickly spot a negative impact from changes to your agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A, B, C, D |
| 6 | B |
| 7 | B |
| 8 | A, B, C |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [View Test Results](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/view-test-results)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [⬅️ Previous **3️⃣ Use AI to Generate Tests**](../03-use-ai-to-generate-tests/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
