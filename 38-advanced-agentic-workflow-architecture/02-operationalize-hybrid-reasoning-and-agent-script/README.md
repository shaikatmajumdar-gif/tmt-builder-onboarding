# Operationalize Hybrid Reasoning and Agent Script

> [!NOTE]
>
> Section 2 of 4 · Module [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture) · original page: [Operationalize Hybrid Reasoning and Agent Script](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/operationalize-hybrid-reasoning-and-agent-script)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to move from fragile, prompt-only agents ("doom-prompting") to a compiled agent graph that combines LLM reasoning with deterministic business rules, using Agent Script in Agentforce 360. You learn where to use non-deterministic versus deterministic logic, how to manage state with variables, how to prevent parameter drift by binding action outputs to inputs, how to gate transitions, how to hydrate reasoning by running actions first, how to keep business logic in actions, how to test with simulation mode and tracing, and how to avoid common pitfalls such as variable scope, latency and missing context.

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **1️⃣ Get Your Demo Org and Slide Template**](../01-get-your-demo-org-and-slide-template/README.md) · [↪️ Next **3️⃣ Explore Advanced Context Engineering for Unstructured Data**](../03-explore-advanced-context-engineering-for-unstructured-data/README.md)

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

### 1. Beyond the prompt: the agent graph

- Relying only on natural language instructions leads to doom-prompting: a cycle of constant instruction tweaking for consistency that never arrives.
- Advanced value comes from a compiled, customized graph that marries LLM intelligence with deterministic execution of business rules.
- Operationalizing hybrid reasoning is how you move from a reactive chat to autonomous action.

### 2. Deterministic vs. non-deterministic logic

- Hybrid reasoning means controlling what the agent knows and is allowed to decide.
- Non-deterministic logic is text sent to the LLM: interpreting varied user intent, summarizing messy history, creative generation.
- Deterministic logic is mandatory for identity verification, multi-step compliance and actions with serious side effects such as payment processing.
- Deterministic logic in Agent Script is managed by the Atlas Reasoning Engine, not the LLM.

### 3. Agent Script syntax and state

- Agent Script is the expression language giving programmatic control over a digital workforce. It bridges the natural language Canvas view (business users) and the Script view (developers).
- Patterns are reusable architectural blueprints or techniques for common challenges; see the Agentforce Agent Script Patterns Developer Guide.
- Use variables to store the agent's current state instead of relying on the LLM context window. Example: `set @variables.LoyaltyTier = "Pronto One"` keeps the tier known even if conversation context is refreshed.

### 4. Parameter drift and explicit context variables

- Parameter drift is a statistical error where, with several similar values (such as three order IDs), the Atlas Reasoning Engine picks the wrong one, e.g. refunding the wrong order.
- Fix: define a context variable (e.g. `Session_Current_Order_ID`), have upstream Action A save its result to it, and require that variable as the input of downstream Action B.
- Hard-wiring output to input removes the agent's freedom to guess.
- Automatic guardrail: if a downstream action runs before the required variable is populated, the action fails.
- Security: this protects against prompt injection, because the system only accepts the data in the locked variable even if the user says to use a different ID.

### 5. Deterministic transitions and gating

- Using a transition to `@subagent.escalate` inside an if block bypasses the classification engine, reducing latency and giving high-value users immediate human support.
- Wire transfer example: a global bank processing over 10,000 daily transfers sets a variable to true when a wire transfer is necessary, then a deterministic gate transitions the agent.
- Pattern: `if @variables.wire_transfer == True:` then `transition to @subagent.escalate`.
- The agent can reason and adapt without violating core business rules.

### 6. Hydrate reasoning with actions inside

- Run actions before the reasoning instructions execute, fetch critical data (such as an order summary) and inject it into the instructions.
- This context engineering gives the Atlas Reasoning Engine the exact facts so it decides correctly on the first turn.
- The Planner Service (the planner) is part of the Atlas Reasoning Engine; it supports reasoning and orchestration, generates and executes multi-step plans, and maintains contextual information.

### 7. Bind, don't guess; the action owns the decision

- Never rely on the LLM to remember an output from one step and type it into the next; bind steps with context variables.
- The Anchor (the ID) is strictly bound to a context variable (e.g. `Session_Current_Id`) so the planner never chooses.
- The Context (the record) is provided as an SObject or JSON string so the LLM can answer questions (e.g. the case status is new).
- Business logic should live in the action, not the agent. Code (Apex or Flow) is deterministic (input A always gives output B); an LLM is probabilistic.
- Best practice: send a customer ID to an action that queries data, applies logic and returns one result (e.g. `IsOverdue: true`) rather than having the agent read 50 raw invoices. This enables unit tests as proof and simpler compliance audits.

### 8. Troubleshooting: simulate vs. live test

- Simulation mode previews conversations using LLM-generated mock data for actions (flows, Apex, APIs), so it tests the Agent Graph without changing real org data.
- Tracing gives granular trace data to visualize reasoning steps in real time for debugging and performance tuning before customers use the agent.
- Simulation handles about 80% of validation but cannot fully simulate external API responses needing live authentication (OAuth), complex Apex governor limits, or real-time MuleSoft orchestrations.
- Test those in a sandbox with data parity to production.

### 9. Common Agent Script pitfalls

- Variable scope: if an agent forgets a customer tier between topics, declare variables at the agent level; topic-level variables reset when the user leaves the topic.
- Performance bottlenecks: if users see delays of 10 seconds or more, move complex Apex or Flow logic to asynchronous execution.
- Reasoning without context: if the agent asks clarifying questions for data already in Salesforce, use the Fetch Data Before Reasoning pattern to pre-fetch context.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Doom-prompting | A cycle of constantly tweaking natural language instructions to get consistency that never arrives. |
| Agent Script | The expression language giving programmatic control over agents, spanning the Canvas view and the Script view. |
| Atlas Reasoning Engine | The engine that manages deterministic logic in Agent Script and orchestrates reasoning; includes the Planner Service. |
| Planner Service | Part of the Atlas Reasoning Engine that generates and executes multi-step plans and maintains context. |
| Parameter drift | A statistical error where the engine picks the wrong one of several similar values, causing actions to run with incorrect data. |
| Context variable | A variable storing data (such as an order ID) that binds one action's output to another's input. |
| Pattern | A reusable architectural blueprint or technique for solving common agent-building challenges. |
| Deterministic gate | A strict logic check in Agent Script (such as an if block) controlling transitions regardless of LLM judgment. |
| Simulation mode | A preview mode using LLM-generated mock data for actions, without changing real org data. |
| Tracing | Granular trace data that visualizes reasoning steps in real time. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Deterministic gate for wire transfers

```text
if @variables.wire_transfer == True:
    transition to @subagent.escalate
```

### Storing state in a variable

```text
set @variables.LoyaltyTier = "Pronto One"
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain doom-prompting and why a compiled agent graph is preferred.
- [ ] Distinguish deterministic from non-deterministic logic and give examples of each.
- [ ] Describe parameter drift and the context-variable fix.
- [ ] Write the wire transfer gate with `transition to @subagent.escalate`.
- [ ] Explain hydrating reasoning by running actions before instructions.
- [ ] Explain why the action owns the decision.
- [ ] Contrast Simulation mode and tracing, and list simulation limitations.
- [ ] Recall the pitfalls: variable scope, 10-second delays, reasoning without context.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A company needs an agent to process bank transfers only after verifying a one-time password (OTP). Which configuration ensures this rule is strictly followed?

- [ ] A. Adding “Please check OTP first” to the natural language instructions
- [x] **B. Using Agent Script to create a deterministic gate that prevents transition until a verification variable is set** ✅
- [ ] C. Increasing the LLM’s creativity settings to handle various OTP formats
- [ ] D. Relying on the ReAct loop to ask for the OTP when it feels necessary

**Answer:** B

> [!TIP]
>
> **Why:** Identity verification and actions with serious side effects need deterministic logic. A gate in Agent Script blocks the transition until the variable is set. The other options leave the decision to the probabilistic LLM.

### Question 2

An architect is designing an agent that must handle multiple similar values, such as various order IDs, within a single conversation. To prevent parameter drift and ensure the agent does not process an action using the incorrect ID, which architectural best practice should be implemented?

- [ ] A. Increase the LLM context window limit to ensure the agent maintains a complete history of all mentioned order IDs.
- [x] **B. Bind the output of an upstream action to a specific context variable and require that variable as the input for the downstream action.** ✅
- [ ] C. Use natural language instructions within the Canvas view to instruct the agent to always prioritize the most recently mentioned ID.
- [ ] D. Use Simulation Mode to allow the Atlas Reasoning Engine to statistically determine the correct ID based on mock organizational data.

**Answer:** B

> [!TIP]
>
> **Why:** Hard-wiring upstream output to downstream input via a context variable removes guessing. A larger context window, instructions, or simulation with mock data still leave the choice statistical.

### Question 3

Which logic is managed by the Atlas Reasoning Engine rather than the LLM?

- [ ] A. Summarizing messy conversation history
- [x] **B. Deterministic logic in Agent Script** ✅
- [ ] C. Creative generation of replies
- [ ] D. Interpreting varied user intent

**Answer:** B

> [!TIP]
>
> **Why:** The unit states deterministic logic in Agent Script is managed by the Atlas Reasoning Engine. The other tasks are non-deterministic LLM work.

### Question 4

An agent forgets a customer's tier when moving between topics. What is the likely fix?

- [x] **A. Declare the variable at the agent level** ✅
- [ ] B. Declare the variable inside each topic
- [ ] C. Move the logic to asynchronous execution
- [ ] D. Switch to Simulation mode

**Answer:** A

> [!TIP]
>
> **Why:** Topic-level variables reset when the user leaves the topic, so variables must be declared at the agent level.

### Question 5

Which are benefits of binding an upstream action's output to a context variable required by a downstream action? (Select all that apply.)

- [x] **A. The downstream action fails if the variable is not yet populated** ✅
- [x] **B. It protects against prompt injection asking to use a different ID** ✅
- [ ] C. It lets the LLM pick the best of several IDs
- [x] **D. It removes the agent's freedom to guess** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Binding creates an automatic guardrail, resists prompt injection and removes guessing. It does not let the LLM choose; it removes that choice.

### Question 6

Why should an agent send a customer ID to an action returning `IsOverdue: true` rather than retrieve 50 raw invoices for the prompt to check?

- [ ] A. LLMs cannot read invoices
- [x] **B. The action applies deterministic logic, enabling unit tests and simpler compliance audits** ✅
- [ ] C. Flows cannot return multiple records
- [ ] D. It increases the context window

**Answer:** B

> [!TIP]
>
> **Why:** The action owns the decision: Apex or Flow is deterministic, can be unit tested, and returns a single result.

### Question 7

Which limitation applies to Simulation mode?

- [ ] A. It changes real org data
- [x] **B. It cannot fully simulate OAuth-authenticated external APIs, complex Apex governor limits or real-time MuleSoft orchestrations** ✅
- [ ] C. It cannot test the Agent Graph
- [ ] D. It provides no trace data

**Answer:** B

> [!TIP]
>
> **Why:** Simulation uses LLM-generated mock data and does not change org data; those complex integrations should be tested in a sandbox with production data parity.

### Question 8

Users experience delays of 10 seconds or more caused by complex Apex or Flow logic. What does the unit recommend?

- [x] **A. Move the logic to asynchronous execution** ✅
- [ ] B. Add more natural language instructions
- [ ] C. Declare variables at topic level
- [ ] D. Remove all variables

**Answer:** A

> [!TIP]
>
> **Why:** For performance bottlenecks, complex Apex or Flow logic should be moved to asynchronous execution.

### Question 9

An agent keeps asking clarifying questions for data that already exists in Salesforce. Which pattern helps?

- [x] **A. Fetch Data Before Reasoning** ✅
- [ ] B. Topic Transitions
- [ ] C. Doom-prompting
- [ ] D. Parameter drift

**Answer:** A

> [!TIP]
>
> **Why:** Fetch Data Before Reasoning pre-fetches context and injects it into the reasoning instructions so the agent has the facts on the first turn.

### Question 10

What does `transition to @subagent.escalate` inside an if block achieve?

- [x] **A. It bypasses the classification engine, reducing latency and giving immediate human support** ✅
- [ ] B. It asks the LLM to classify the request
- [ ] C. It resets all variables
- [ ] D. It runs Simulation mode

**Answer:** A

> [!TIP]
>
> **Why:** A deterministic transition bypasses the classification engine rather than letting the LLM guess.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A, B, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Operationalize Hybrid Reasoning and Agent Script](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/operationalize-hybrid-reasoning-and-agent-script)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **1️⃣ Get Your Demo Org and Slide Template**](../01-get-your-demo-org-and-slide-template/README.md) · [↪️ Next **3️⃣ Explore Advanced Context Engineering for Unstructured Data**](../03-explore-advanced-context-engineering-for-unstructured-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
