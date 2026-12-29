# Refine Your Agents Using a Five-Step Testing Strategy

> [!NOTE]
>
> Section 2 of 2 · Module [Agentforce Testing Tools and Strategies](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies) · original page: [Refine Your Agents Using a Five-Step Testing Strategy](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies/refine-your-agents-using-a-five-step-testing-strategy)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why you need a testing strategy before you test an Agentforce agent, and walks through the five-step AI Agent Testing Loop. The loop covers identifying test scenarios and creating test data, setting evaluation parameters, running tests, validating results with a human, and reviewing results to iterate. It applies after you have manually tested and refined the agent in Agentforce Builder. The unit also explains why you must retest agents as data, permissions and business processes change. The running example is the Coral Cloud Service agent. The quiz scenario is Maria at Global Stay Resorts.

---
---

[↩️ Back to **Agentforce Testing Tools and Strategies**](../README.md) · [⬅️ Previous **1️⃣ Explore Agent Testing Tools and Considerations**](../01-explore-agent-testing-tools-and-considerations/README.md)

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

### 1. Why follow a testing strategy

- Agent testing is the foundation for releasing reliable and trustworthy agents.
- Users can engage with an agent in many ways, so there are many variables. A strategy helps you cover them instead of testing ad hoc.
- This strategy applies after you have manually tested in the Preview panel and refined the agent in Agentforce Builder.
- The AI Agent Testing Loop is the step-by-step strategy. You create test scenarios, select evaluation metrics and run automated tests. Then you validate the results and use the feedback to refine the agent's accuracy and performance.

### 2. Step 1: Identify test scenarios and create test data

- Batch test in Test Suites (Beta). You can write your own natural-language scenarios and upload them, or click Create test suite to have AI generate test cases from the agent's metadata and the data it's permitted to access.
- To find good scenarios, review the agent's subagents in Agentforce Builder, including the Classification Description and Scope fields, and each instruction. Then write or generate inputs that test against those details.
- Example scenarios for the Experience Management subagent: 'Tell me about the ___ experience', 'Do you have any bookings for the ___ experience in July?', 'I need to change my booking', 'I'd like to confirm my booking'.
- A good set of test inputs has three attributes. Volume means enough cases to cover scenarios and edge cases. Diversity means a wide range of inputs and contexts, including out-of-scope inputs and inputs that challenge guardrails. Quality means well-defined, accurate cases aligned with the agent's objectives.
- Test Suites (Beta) uses .csv files to hold test scenarios. You can create your own, or download AI-generated tests and use them as is or edit them.
- Recommended approach: start by generating 10 or 20 scenarios, download the .csv and review it against the agent's parameters. Revise and add scenarios to match expected user input. As performance improves, generate larger batches.

### 3. Step 2: Set evaluation parameters

- The New Test workflow guides you through four screens. You give basic information such as the test name and the agent to test. You can optionally include context variables that simulate user or conversation context. You also choose how Test Suites (Beta) evaluates the agent's performance and quality.
- It's a good idea to test all of the evaluation criteria options so you know the agent is reliable and performing well.
- After you click Generate Test Cases, you see a list of tests matching your criteria. If you uploaded your own .csv, those tests appear in the list.
- Each test case validates how the agent processes an utterance. It includes the Utterance (the input query), the Expected Subagent (the subagent the agent should evaluate), the Expected Actions (the actions it should execute) and the Expected Response (the desired result in plain language).

### 4. Step 3: Run the tests and evaluate results

- After completing the New Test workflow, click Run Test Suite.
- Review the results for the actual Agent Response and for each evaluation criterion you selected.

### 5. Step 4: Validate your results

- Automated tests tell you whether cases passed or failed, but a human should review the responses.
- Human review checks that responses align with how users engage with the agent and how the agent should respond. It also checks that they aren't toxic or unwanted.
- It can catch missed subtleties such as tone mismatches or context-specific inaccuracies.

### 6. Step 5: Review your results and iterate

- Testing is iterative. Use the results to refine subagents, actions and instructions until you reach an acceptable level of accuracy.
- Testing can also reveal outdated data the agent has access to, or permissions that need adjusting.

### 7. Retest your agents

- Agents and businesses evolve, so retest for continued accuracy and trust.
- Factors that can affect performance: changes to the data the agent uses, permissions, updates to subagents, actions or prompts, and changes to related product features or business processes.
- Continued testing helps the agent stay relevant as business goals change.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AI Agent Testing Loop | The five-step strategy for testing and fine-tuning agents: identify scenarios and create test data, set evaluation parameters, run tests and evaluate results, validate results, then review and iterate. |
| Test Suites (Beta) | The Agentforce Studio tool for batch testing an agent. It uses .csv files of test scenarios and can use AI to generate test cases. |
| Utterance | The input query sent to the agent in a test case. |
| Expected Subagent | The subagent the agent should evaluate for a given utterance. |
| Expected Actions | The actions the agent should execute for a given utterance. |
| Expected Response | The desired result of a test case, described in plain language. |
| Context variables | Optional settings in the New Test workflow that simulate information about the user or conversation context. |
| Volume, Diversity, Quality | The three attributes of a good set of test inputs: enough cases, a wide range of inputs including out-of-scope ones, and well-defined, relevant cases. |
| Classification Description and Scope | Subagent fields in Agentforce Builder that describe what the agent should handle. Review them when designing test scenarios. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why a testing strategy matters before testing.
- [ ] List the five steps of the AI Agent Testing Loop in order.
- [ ] Name the three attributes of a good test input set: volume, diversity, quality.
- [ ] Recall that Test Suites (Beta) uses .csv files and can generate cases with AI via Create test suite.
- [ ] Recall the recommendation to start with 10 or 20 generated scenarios.
- [ ] List the four parts of a test case: Utterance, Expected Subagent, Expected Actions, Expected Response.
- [ ] Describe the four-screen New Test workflow and the role of context variables.
- [ ] Explain why human validation is needed after automated results.
- [ ] List what to refine during iteration: subagents, actions and instructions. Note that testing can also expose outdated data or permission issues.
- [ ] List the factors that call for retesting.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Based on the quiz scenario, what is the most important reason for Maria to adopt a comprehensive testing strategy before a full launch?

- [ ] A. To minimize the cost of future updates to the agent.
- [ ] B. To ensure the agent can handle an exhaustive list of known error messages.
- [x] **C. To account for the wide range of unpredictable ways users might interact with the agent.** ✅
- [ ] D. To provide a historical record of all development iterations.

**Answer:** C

> [!TIP]
>
> **Why:** The unit says there are many variables in how users engage with an agent, so a strategy is needed to cover that range. Cost savings, error-message lists and historical records are not the stated purpose.

### Question 2

After running a batch test in Test Suites (Beta) for the Global Stay Resorts agent, Maria sees several failed tests. According to the five-step strategy, what is the next logical step Maria should take to address these failures and further improve the agent?

- [ ] A. Immediately redeploy the agent to the production environment.
- [ ] B. Skip to the final iteration step, assuming the issue is minor.
- [x] **C. Review the test results and perform human validation to understand why the tests failed.** ✅
- [ ] D. Automatically generate a new set of test cases without reviewing the current failures.

**Answer:** C

> [!TIP]
>
> **Why:** After running tests (Step 3), Step 4 is to validate the results with human review. Only then do you iterate in Step 5. Redeploying, skipping steps or ignoring the failures defeats the purpose of the strategy.

### Question 3

Which option lists the five steps of the AI Agent Testing Loop in the correct order?

- [ ] A. Set evaluation parameters; identify scenarios; run tests; iterate; validate
- [x] **B. Identify scenarios and create test data; set evaluation parameters; run tests and evaluate; validate results; review and iterate** ✅
- [ ] C. Run tests; identify scenarios; validate; set parameters; iterate
- [ ] D. Identify scenarios; run tests; set evaluation parameters; iterate; validate

**Answer:** B

> [!TIP]
>
> **Why:** The order is: identify scenarios and create test data, set evaluation parameters, run tests and evaluate results, validate results, then review results and iterate.

### Question 4

Which of these are attributes of a good set of test inputs?

- [x] **A. Volume** ✅
- [x] **B. Diversity** ✅
- [x] **C. Quality** ✅
- [ ] D. Secrecy

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names volume (enough cases for coverage and edge cases), diversity (varied inputs, including out-of-scope ones and ones that challenge guardrails) and quality (well-defined, relevant cases). Secrecy is not an attribute.

### Question 5

What file format does Test Suites (Beta) use to hold test scenarios?

- [ ] A. .json
- [ ] B. .xml
- [x] **C. .csv** ✅
- [ ] D. .xlsx

**Answer:** C

> [!TIP]
>
> **Why:** Test Suites (Beta) uses .csv files. You can write your own or download AI-generated ones, then use them as is or edit them.

### Question 6

What does a test case's Expected Actions field contain?

- [ ] A. The input query sent to the agent
- [x] **B. The related actions the agent should execute** ✅
- [ ] C. The desired result in plain language
- [ ] D. The subagent the agent should evaluate

**Answer:** B

> [!TIP]
>
> **Why:** Expected Actions are the actions the agent should execute. The input query is the Utterance, the desired result is the Expected Response, and the subagent is the Expected Subagent.

### Question 7

What is the recommended way to begin generating test scenarios with AI in Test Suites (Beta)?

- [ ] A. Generate thousands of scenarios at once
- [x] **B. Generate 10 or 20 scenarios, then download and review the .csv against the agent's parameters** ✅
- [ ] C. Skip generation and test only in the Preview panel
- [ ] D. Generate one scenario per subagent and stop

**Answer:** B

> [!TIP]
>
> **Why:** Starting with 10 or 20 saves time and lets you revise and add scenarios. As the agent improves, you can generate larger batches.

### Question 8

Why is human validation needed even though automated tests report pass or fail?

- [ ] A. Automated tests cannot be run more than once
- [x] **B. A human can catch toxic or unwanted output, tone mismatches and context-specific inaccuracies** ✅
- [ ] C. Human validation replaces the need to iterate
- [ ] D. Pass or fail results are never shown

**Answer:** B

> [!TIP]
>
> **Why:** Human review confirms responses fit how users engage with the agent and how it should respond. It can also catch subtleties that automated pass/fail results miss.

### Question 9

Which of these can trigger the need to retest an agent?

- [x] **A. Changes to the data the agent uses** ✅
- [x] **B. Changes to permissions** ✅
- [x] **C. Updates to subagents, actions or prompts** ✅
- [x] **D. Changes to related business processes** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All of these can affect agent performance. Retesting keeps the agent accurate and trusted as the business evolves.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Refine Your Agents Using a Five-Step Testing Strategy](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies/refine-your-agents-using-a-five-step-testing-strategy)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Tools and Strategies**](../README.md) · [⬅️ Previous **1️⃣ Explore Agent Testing Tools and Considerations**](../01-explore-agent-testing-tools-and-considerations/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
