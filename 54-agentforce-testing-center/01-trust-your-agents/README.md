# Trust Your Agents

> [!NOTE]
>
> Section 1 of 4 · Module [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing) · original page: [Trust Your Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/trust-your-agents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why testing is the foundation of trust for Agentforce agents and how the Agentforce Testing Center helps you test them. It covers the challenges of testing generative AI (nondeterminism, lack of scalability in manual testing, safety and ethics, and no standards), the difference between manual testing in Agentforce Builder and automated batch testing in the Agentforce Testing Center, how to deploy tested agents to production, and the cost, security and limit considerations to keep in mind. The unit takes about 5 minutes. It notes that the new agent builder became generally available in February 2026, and that this badge uses the legacy builder for the second unit and the new builder for the third and fourth.

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [↪️ Next **2️⃣ Set Up Testing Criteria**](../02-set-up-testing-criteria/README.md)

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

### 1. Why testing matters for trust

- Trust is Salesforce's number one value, and testing is one of the best ways to ensure it. Apex tests run automatically with every deployment, unit tests check that each unit works as expected, and flows are tested too.
- Admins should make testing a cornerstone of their work. They can test new processes in a dedicated sandbox, run user acceptance tests (UAT) with large groups of users, deploy to production once verified, and then monitor.
- Agents built with Agentforce need the same testing discipline as the rest of the org.

### 2. Challenges of testing agentic AI

- Gen AI is nondeterministic. It can produce different outputs for the same input on different runs, so there may be no single right answer to test against.
- Manual testing is not scalable, because Gen AI output is subjective and has to be reviewed by hand.
- Safety and ethical concerns: generative AI can produce harmful or unintended outputs.
- Lack of standards: generative AI is new and there are no existing standards to follow.
- The Agentforce Testing Center is designed to help overcome these challenges.

### 3. Agentforce Testing Center

- It helps you roll out trusted AI agents in a secure, repeatable way, and testing in it is a critical step in building trust.
- It offers no-code testing tools.
- Testing takes place in properly configured sandboxes, which isolate testing from the production environment. Sandboxes now have access to Data 360 and Agentforce so agentic testing can happen there.
- You can add more tests over time as agents are updated or given more actions, so agents keep working as the business changes and grows.

### 4. Manual testing

- Agentforce Builder supports manual testing and troubleshooting while you build and update an agent.
- Use the Conversation Preview in the builder to ask the agent a question, view the response, and see how it was created.
- It is good for troubleshooting and for verifying that the correct processes are called for the questions asked.
- Its drawbacks: it takes a long time, it is hard to cover every possible scenario, and tests are difficult and time-consuming to repeat.

### 5. Automated testing

- The Agentforce Testing Center runs automated batch testing, which reduces testing time and lets you test large numbers of user inputs.
- An utterance is a user input or question, such as 'Show me all the open opportunities for the ACME account.' There is one utterance per test execution.
- Combining multiple utterances with expected responses builds a batch of tests. You can reuse the tests and add to them as needed.
- It supports performance testing by running a large series of tests at one time in a test environment.
- It can use AI to generate hundreds of dynamic interactions.
- Tests run automatically and in parallel, to show which subagents and actions the agent chooses.
- After reviewing the results, you manually test and troubleshoot in Agentforce Builder to adjust instructions and guardrails as needed.

### 6. Deploying with confidence

- Once testing is done, you can deploy the agent to production without disrupting your business or corrupting customer data.
- Migrate changes with the tool you already use, such as Change Sets, DevOps Center, or the Salesforce CLI, which now supports Data 360 and Agentforce.

### 7. Concerns and limits

- Cost: manual or automated tests consume requests and credits just as customers using the agent do, even in a sandbox. The cost of not testing can be much higher.
- Security: testing agents can modify CRM data, so use the Agentforce Testing Center and Agentforce Builder tests only in a sandbox.
- Limits: you can currently run up to 10 test jobs at once in a 10-hour time frame, with up to 1000 test cases per test.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Testing Center | A no-code tool for automated batch testing of Agentforce agents in sandboxes, so agents can be rolled out in a secure, repeatable way. |
| Agentforce Builder | The tool used to build agents. It supports manual testing and troubleshooting through the Conversation Preview. |
| Conversation Preview | A feature in Agentforce Builder where you ask the agent questions and see the response and how it was produced. |
| Utterance | A user input or question sent to an agent, for example 'Show me all the open opportunities for the ACME account.' There is one per test execution. |
| Batch testing | Running many utterances with expected responses together, automatically and in parallel, and reusing them over time. |
| Performance testing | Running a large series of tests at one time in a test environment. |
| Nondeterministic | Producing different outputs for the same input on different runs, as generative AI does. |
| User acceptance testing (UAT) | Testing with large groups of users to confirm a new process works before deploying to production. |
| Sandbox | An environment isolated from production where agents can be tested safely. Sandboxes now have access to Data 360 and Agentforce. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why testing underpins trust at Salesforce.
- [ ] I can list the four challenges of testing agentic AI.
- [ ] I can describe what the Agentforce Testing Center does and why it uses sandboxes.
- [ ] I can compare manual testing in Agentforce Builder with automated batch testing.
- [ ] I can define an utterance and explain how batches of tests are built.
- [ ] I can describe performance testing.
- [ ] I can name the tools for deploying tested agents to production.
- [ ] I can state the cost, security and limit considerations, including 10 test jobs in 10 hours and 1000 test cases per test.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which option best describes performance testing?

- [ ] A. Its tests cover only a specific unit of functionality.
- [ ] B. It runs the same test over and over again.
- [x] **C. It runs many tests at one time.** ✅
- [ ] D. It takes longer than manual testing.

**Answer:** C

> [!TIP]
>
> **Why:** Performance testing in the Agentforce Testing Center runs a large series of tests at one time in a test environment. Testing only one unit of functionality describes unit tests. Repeating one test is not its purpose. It is faster than manual testing, not slower.

### Question 2

Which tool is best when manual testing and troubleshooting an agent?

- [x] **A. Agentforce Builder** ✅
- [ ] B. Agentforce Testing Center
- [ ] C. Test Builder
- [ ] D. Acceptance Test Center

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Builder has the Conversation Preview, where you ask the agent questions and see how responses are created. The Agentforce Testing Center is for automated batch testing. Test Builder and Acceptance Test Center are not tools described in this unit.

### Question 3

Which of the following are challenges of testing agentic AI named in this unit? (Select all that apply.)

- [x] **A. Gen AI is nondeterministic** ✅
- [x] **B. Manual testing is not scalable** ✅
- [x] **C. Safety and ethical concerns** ✅
- [x] **D. Lack of standards** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are listed challenges: nondeterministic output, non-scalable manual testing, possible harmful or unintended outputs, and no existing standards.

### Question 4

What is an utterance in the Agentforce Testing Center?

- [x] **A. A user input or question sent to the agent, with one per test execution** ✅
- [ ] B. A sandbox configuration
- [ ] C. A guardrail applied to an action
- [ ] D. A report of test results

**Answer:** A

> [!TIP]
>
> **Why:** An utterance is a user input or question, such as 'Show me all the open opportunities for the ACME account.' Each test execution uses one.

### Question 5

Why should agent testing be done in a sandbox?

- [ ] A. Sandboxes are free of credit consumption
- [x] **B. Testing agents can modify CRM data, and sandboxes isolate testing from production** ✅
- [ ] C. Agentforce does not run in production
- [ ] D. Sandboxes remove test job limits

**Answer:** B

> [!TIP]
>
> **Why:** Testing can modify CRM data, so tests belong in an isolated sandbox. Tests still consume requests and credits there, and limits still apply.

### Question 6

Which are the current limits for the Agentforce Testing Center?

- [x] **A. Up to 10 test jobs at once in a 10-hour time frame, and up to 1000 test cases per test** ✅
- [ ] B. Up to 100 test jobs per day and 10 test cases per test
- [ ] C. Unlimited test jobs and up to 1000 test cases per test
- [ ] D. Up to 1 test job per hour and 500 test cases per test

**Answer:** A

> [!TIP]
>
> **Why:** The unit states you can run up to 10 test jobs at once in a 10-hour time frame and have up to 1000 test cases per test.

### Question 7

Which are drawbacks of manual testing in Agentforce Builder? (Select all that apply.)

- [x] **A. It takes a long time** ✅
- [x] **B. It is hard to cover all possible scenarios** ✅
- [x] **C. It is hard and time-consuming to repeat tests** ✅
- [ ] D. It cannot show how a response was created

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Manual testing is slow, cannot easily cover every scenario, and is hard to repeat. It can show how a response was created through the Conversation Preview, so the last option is wrong.

### Question 8

Do tests run in a sandbox consume requests and credits?

- [ ] A. No, sandbox tests are free
- [ ] B. Only automated tests consume credits
- [x] **C. Yes, manual or automated tests consume them the same as customers using the agent** ✅
- [ ] D. Only tests run in production consume them

**Answer:** C

> [!TIP]
>
> **Why:** Running tests, manually or automatically, consumes requests and credits the same as customers using the agent, even in a sandbox. The cost of not testing can be much higher.

### Question 9

Which tools can you use to migrate tested agent changes to production?

- [ ] A. Change Sets
- [ ] B. DevOps Center
- [ ] C. Salesforce CLI
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** You can use whatever tool you already use, such as Change Sets, DevOps Center, or the Salesforce CLI, which now supports Data 360 and Agentforce.

### Question 10

What do you do after reviewing automated test results from the Agentforce Testing Center?

- [ ] A. Deploy immediately without changes
- [x] **B. Manually test and troubleshoot in Agentforce Builder to adjust instructions and guardrails as needed** ✅
- [ ] C. Delete the tests
- [ ] D. Rerun tests in production

**Answer:** B

> [!TIP]
>
> **Why:** Automated results show which subagents and actions the agent chose. You then troubleshoot manually in Agentforce Builder and adjust instructions and guardrails.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | A, B, C, D |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | C |
| 9 | D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Trust Your Agents](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing/trust-your-agents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Center**](../README.md) · [↪️ Next **2️⃣ Set Up Testing Criteria**](../02-set-up-testing-criteria/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
