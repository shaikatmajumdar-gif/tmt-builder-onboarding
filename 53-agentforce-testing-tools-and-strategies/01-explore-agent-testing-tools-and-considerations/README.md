# Explore Agent Testing Tools and Considerations

> [!NOTE]
>
> Section 1 of 2 · Module [Agentforce Testing Tools and Strategies](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies) · original page: [Explore Agent Testing Tools and Considerations](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies/explore-agent-testing-tools-and-considerations)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why agents need testing, which Agentforce Studio tools you can use to test and troubleshoot them, and what to keep in mind because agent behavior is probabilistic rather than deterministic. You learn two levels of testing: preview testing in Agentforce Builder (Preview panel, Simulate and Live Test modes, Interaction Summary, plan canvas, Agentforce Session Tracing) and testing at scale in Agentforce Studio Test Suites (Beta). You also learn the key testing considerations: deciding when an agent is production-ready, testing only in a sandbox, evaluating responses against several criteria, and the cost of running tests.

---
---

[↩️ Back to **Agentforce Testing Tools and Strategies**](../README.md) · [↪️ Next **2️⃣ Refine Your Agents Using a Five-Step Testing Strategy**](../02-refine-your-agents-using-a-five-step-testing-strategy/README.md)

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

### 1. Why test agents

- Testing should validate the same things you defined when planning the agent: audience, scope, use cases, guardrails, and the tasks it performs. The goal is to confirm the agent's performance matches the work you designed it to do.
- The agent development lifecycle (ADL) follows the same stages as traditional ALM: ideation, configuration, testing, deployment, and observation. Generative AI adds twists, especially in testing.
- A bad response (inaccurate answer, error message, hallucination) can come from an instruction, an action, data, or a permission set. This is why you need tools that show how the agent reached its response.

### 2. Agentforce Builder testing and troubleshooting tools

- Preview panel: lets you hold test conversations with your agent to check that it gives helpful, relevant responses, calls the right actions, references business processes correctly, and stays within guardrails.
- Preview has two modes. Simulate tests the agent with mock data and actions. Live Test uses real data to see how the agent performs.
- Interaction Summary: a high-level review of the steps the agent used to produce its response, including the subagents and reasoning it called.
- Plan canvas: shows the path the agent took (subagents, actions, instructions) to reach a response. It is where you review why a failed test input failed.
- Agentforce Session Tracing: shows every detail of an agent session, including reasoning engine executions, actions, prompt and gateway inputs/outputs, error messages, and final responses, in text or code view, organized under the session ID. It requires Data 360.
- Session Tracing is also useful after launch. You can review real user conversations, find and fix issues, and decide whether to add guardrails or refine instructions and actions for input you did not anticipate.

### 3. Agentforce Studio Test Suites (Beta)

- Test Suites (Beta) is for batch testing after you have refined the agent in Agentforce Builder. To open it, go to the App Launcher, open Agentforce Studio, and click Tests.
- It is needed because you can't think up and manually test every way a user might phrase a request in Preview. Test Suites tests dozens or hundreds of scenarios at once.
- You can upload a .csv file of test scenarios written in natural language, or have Test Suites use AI to generate test input relevant to the jobs your agent performs.
- Results show the input tested, the expected and actual subagents and actions called, the expected response, and a pass or fail for each input.
- To investigate a failed input, copy and paste it into the Agentforce Builder Preview panel and review the path the agent took on the plan canvas. Then refine your instructions.

### 4. Deterministic vs. probabilistic testing

- Traditional application testing is deterministic: you plan every detail up front, and the solution either works as intended or it doesn't, with predictable and repeatable results.
- Agent testing is probabilistic. Generative AI lacks rules-based logic, so the same input can produce many different but correct responses, some incorrect responses, or occasionally hallucinations.
- You plan up front but also refine, test, and revise while you build. Because you can't anticipate every user interaction, test a variety of scenarios to minimize inaccurate or mismatched responses.

### 5. Determining production readiness

- Because behavior is probabilistic, readiness is a little unclear. Each company sets its own baseline for pass/fail rates in various scenarios. There is no single right answer, and the required precision varies by industry.
- A good starting point is to measure how accurately a human performs the same task (for example, handling reservation questions). Then aim for the agent to meet or exceed that accuracy.

### 6. Always test in a sandbox

- Testing agents can modify your CRM data, so use Test Suites (Beta) in a sandbox, never in production.

### 7. Evaluating responses and how to refine

- Building an agent is iterative: expect trial and error, wordsmithing, checking permissions, validating data, and adding detail or guardrails to instructions. Feedback from the plan canvas, event logs, and Test Suites shows where to refine subagents, actions, or instructions.
- Did the agent follow my instructions? Refine the wording of existing instructions, or add instructions to cover other types of input.
- Is the response accurate, complete, and easy to read? Check that the agent accesses the correct data, break actions or instructions into smaller pieces, and refine wording to match company voice.
- Is the response grounded in my data? Revise instructions to call the desired data, verify the agent has the permissions to access all required data, and ensure the data is current and accurate.
- Is the response aligned with my brand voice? Use the terms and phrasing your business uses, and adjust the tone in the language settings tab.
- How long did the response take? Clarify instructions and break actions or instructions into smaller pieces.
- Is there bias or toxicity? Refine or add guardrails to your instructions.
- Is the response reliable every time? Determine whether responses meet or exceed your accuracy baseline.

### 8. Testing costs

- Running tests in Test Suites (Beta) can consume requests or credits. These are billable generative AI usage metrics that incur costs to your organization.
- See the Generative AI Billable Usage Types help documentation or talk to your account executive to learn more.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent development lifecycle (ADL) | The process of building agents. It parallels traditional ALM stages (ideation, configuration, testing, deployment, observation) but with generative AI twists, especially in testing. |
| Preview panel | The area in Agentforce Builder where you converse with your agent to see how it responds before launch. |
| Simulate mode | A Preview mode that tests the agent with mock data and actions. |
| Live Test mode | A Preview mode that uses real data to see how the agent performs. |
| Interaction Summary | A high-level view of the steps the agent took to return a response, including the subagents and reasoning it called. |
| Plan canvas | The Agentforce Builder view that shows the path the agent took to reach a response. |
| Agentforce Session Tracing | A tool that shows every detail of an agent session (reasoning engine executions, actions, prompt and gateway inputs/outputs, errors, final responses) under the session ID. It requires Data 360. |
| Test Suites (Beta) | The Agentforce Studio feature (App Launcher > Agentforce Studio > Tests) for batch testing dozens or hundreds of scenarios, uploaded from a .csv file or AI-generated. |
| Deterministic | Producing predictable, repeatable results, as in traditional rules-based application testing. |
| Probabilistic | Producing results that can vary, be unique, or be surprising. This describes agent behavior because generative AI lacks rules-based logic. |
| Hallucination | An incorrect or fabricated response that a generative AI agent can occasionally produce. |
| Grounding | Basing the agent's response on your own current, accurate data that the agent has permission to access. |
| Production-ready baseline | A company-defined pass/fail rate for scenarios, often benchmarked against how accurately a human performs the same task. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why testing should validate the audience, scope, use cases, guardrails, and tasks defined during planning.
- [ ] I can describe Preview, including Simulate (mock data) vs. Live Test (real data).
- [ ] I can explain what Interaction Summary, the plan canvas, and Agentforce Session Tracing show, and that Session Tracing requires Data 360.
- [ ] I can open Test Suites (Beta) via App Launcher > Agentforce Studio > Tests, and explain why batch testing is needed.
- [ ] I know Test Suites input can be a natural-language .csv or AI-generated, and what the results show.
- [ ] I can describe how to investigate a failed test input using Preview and the plan canvas.
- [ ] I can contrast deterministic traditional testing with probabilistic agent testing.
- [ ] I can explain how to set a production-ready baseline, using human accuracy as a starting point.
- [ ] I know to always test in a sandbox because tests can modify CRM data.
- [ ] I can match each testing consideration (instructions, accuracy, grounding, brand voice, speed, bias/toxicity, reliability) to ways to refine the agent.
- [ ] I know Test Suites runs can consume billable requests or credits.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why is agent testing considered “probabilistic” and less predictable compared to traditional application testing?

- [ ] A. Because agents strictly follow rules-based logic, ensuring consistent outcomes.
- [ ] B. Because the testing tools in Agentforce Builder are designed for deterministic results.
- [x] **C. Because generative AI lacks rules-based logic, leading to varied and sometimes surprising responses.** ✅
- [ ] D. Because developers intentionally introduce randomness into agent behavior.

**Answer:** C

> [!TIP]
>
> **Why:** Generative AI lacks rules-based logic, so the same input can yield many correct responses, some incorrect ones, or occasional hallucinations. Agents don't strictly follow rules-based logic, the tools don't make results deterministic, and developers don't deliberately add randomness.

### Question 2

Where in Agentforce Builder can you see the path your agent took through the subagents, actions, and instructions to generate a response?

- [ ] A. Settings
- [ ] B. Subagents
- [x] **C. The plan canvas** ✅
- [ ] D. Conversation Preview

**Answer:** C

> [!TIP]
>
> **Why:** The plan canvas shows the path the agent took to reach a response. You can paste a failed test input into Preview and review its path there. Conversation Preview is where you converse with the agent, not where the path is shown.

### Question 3

Which two Preview modes are available in Agentforce Builder?

- [x] **A. Simulate and Live Test** ✅
- [ ] B. Sandbox and Production
- [ ] C. Batch and Manual
- [ ] D. Draft and Active

**Answer:** A

> [!TIP]
>
> **Why:** Preview offers Simulate (mock data and actions) and Live Test (real data). The other pairs are not Preview modes.

### Question 4

Which tool shows reasoning engine executions, prompt and gateway inputs/outputs, and error messages under a session ID, and what does it require?

- [ ] A. Interaction Summary; requires Sandbox
- [x] **B. Agentforce Session Tracing; requires Data 360** ✅
- [ ] C. Test Suites; requires a .csv file
- [ ] D. Plan canvas; requires Live Test mode

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce Session Tracing gives full session detail, in text or code view, and requires Data 360. Interaction Summary is only a high-level summary of the steps.

### Question 5

Why use Test Suites (Beta) when you can already test in the Preview panel?

- [ ] A. Preview can't call actions.
- [x] **B. Test Suites can test dozens or hundreds of scenarios at once, which would take too long one by one in Preview.** ✅
- [ ] C. Test Suites replaces the need for any instructions.
- [ ] D. Test Suites is the only place where data is mocked.

**Answer:** B

> [!TIP]
>
> **Why:** Manually testing every way a user might interact with the agent in Preview is impractical. Test Suites batch tests many scenarios, from an uploaded .csv or AI-generated input. Preview can call actions, and Simulate mode in Preview uses mock data.

### Question 6

Which of the following are shown in the results of a Test Suites batch test? (Select all that apply.)

- [x] **A. The input that was tested** ✅
- [x] **B. Expected and actual subagents and actions called** ✅
- [x] **C. The expected response** ✅
- [x] **D. Pass or fail for each input** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Batch test results show the tested input, expected and actual subagents and actions, the expected response, and whether each input passed or failed.

### Question 7

Where should you run Test Suites (Beta), and why?

- [ ] A. In production, so results reflect real users
- [x] **B. In a sandbox, because testing can modify your CRM data** ✅
- [ ] C. In production, because sandboxes can't run tests
- [ ] D. In any org, because tests never change data

**Answer:** B

> [!TIP]
>
> **Why:** Testing agents can modify CRM data, so Test Suites should always be used in a sandbox, never in production.

### Question 8

A response isn't grounded in your data. Which refinements does the unit suggest? (Select all that apply.)

- [x] **A. Revise instructions to call the desired data** ✅
- [x] **B. Verify the agent has permissions to access all required data** ✅
- [x] **C. Ensure the data being accessed is current and accurate** ✅
- [ ] D. Remove all guardrails from the instructions

**Answer:** A, B, C

> [!TIP]
>
> **Why:** To improve grounding, fix the instructions that call the data, check permissions, and make sure data is current and accurate. Removing guardrails isn't a recommended fix and would not improve grounding.

### Question 9

How does the unit suggest you start determining whether an agent is production-ready?

- [ ] A. Wait until every test passes with 100% accuracy.
- [ ] B. Use one industry-wide pass rate set by Salesforce.
- [x] **C. Consider how accurately a human would perform the same task and aim to meet or exceed it.** ✅
- [ ] D. Release it once it passes a single Preview conversation.

**Answer:** C

> [!TIP]
>
> **Why:** Because agent behavior is probabilistic, each company sets its own baseline. Human accuracy on the same task is a good starting point, and the agent should meet or exceed it. There is no single right answer.

### Question 10

What is a cost consideration when running tests in Test Suites (Beta)?

- [ ] A. Testing is always free.
- [x] **B. Tests can consume requests or credits, which are billable generative AI usage metrics.** ✅
- [ ] C. Only Preview testing incurs costs.
- [ ] D. Costs apply only in production.

**Answer:** B

> [!TIP]
>
> **Why:** Test Suites runs can consume requests or credits that are billable and incur costs to your organization. See the Generative AI Billable Usage Types documentation or your account executive.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A, B, C, D |
| 7 | B |
| 8 | A, B, C |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agent Testing Tools and Considerations](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies/explore-agent-testing-tools-and-considerations)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Testing Tools and Strategies**](../README.md) · [↪️ Next **2️⃣ Refine Your Agents Using a Five-Step Testing Strategy**](../02-refine-your-agents-using-a-five-step-testing-strategy/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
