# Build: Translate Business Objectives into Reality with the Agent Builder

> [!NOTE]
>
> Section 3 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Build: Translate Business Objectives into Reality with the Agent Builder](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/build-translate-business-objectives-into-reality-with-the-agent-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the build phase of the Agent Development Lifecycle (ADLC). The agent builder turns the strategic blueprint into a working agent. Instead of coaxing a large language model (LLM) with clever wording, the builder uses deterministic logic written in Agent Script. This produces the deterministic sandwich architecture. The builder also uses context engineering: subagents, actions and instructions, grounded in Salesforce metadata and RAG. These give the agent precise boundaries. The unit ends by pointing to the next phase, where the agent tester looks for failures before customers use the agent.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **2️⃣ Plan: Define Measurable Success Criteria with the Chief AI Officer**](../02-plan-define-measurable-success-criteria-with-the-chief-ai-of/README.md) · [↪️ Next **4️⃣ Test: Validate Edge Cases and Scenario Reliability with the Agent Tester**](../04-test-validate-edge-cases-and-scenario-reliability-with-the-a/README.md)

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

### 1. Learning objectives

- Explain how the agent builder uses Agent Script to implement the deterministic sandwich architecture.
- Describe how context engineering replaces prompt engineering to give agents precise boundaries without starting from scratch.

### 2. Construct the agentic brain with deterministic logic

- The build phase is where the strategic blueprint becomes a working reality.
- The agent builder implements the agent's core functionality and ensures high technical quality.
- The builder uses deterministic logic to define exactly how the agent behaves. It does not coax a model with clever wording.
- The agent therefore follows a predictable path. It does not rely on the probabilistic nature of a standalone LLM.
- This shift from coaxing to engineering turns a basic chatbot into a system that can run complex business processes with precision.

### 3. The deterministic sandwich and Agent Script

- Agent Script is a standardized, open-sourced language for defining the agent's brain. It moves builders beyond vibe-coding.
- In the deterministic sandwich, hard-coded Agent Script rails are the bread. They surround and control the probabilistic reasoning of the LLM, which is the filling.
- The architecture makes the agent follow a strict path for high-stakes business logic.

### 4. Guardrails through subagents, actions and context engineering

- The builder configures subagents, actions and instructions to give the agent precise boundaries.
- Context engineering is the technical successor to prompt engineering.
- It is grounded by Salesforce metadata and by unstructured data through RAG. The agent understands business intent and does not start as a blank-slate experiment.
- This prevents the agent from wandering into irrelevant tasks or accessing unauthorized data.
- Connecting the agent to business systems through flows and APIs lets it do real work, such as updating a shipping address or processing a return with total accuracy.
- These configurations are the agent's rules of engagement. They keep every interaction within the company's safety and compliance standards.
- A built agent is not necessarily a reliable one. The agent tester examines potential failures next, before any customer interacts with the agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Build phase | The ADLC phase where the strategic blueprint becomes a working agent. The agent builder implements the core functionality. |
| Agent builder | The role responsible for implementing the agent's core functionality and ensuring high technical quality. |
| Agent Script | A standardized, open-sourced language for defining the agent's brain with deterministic logic. |
| Deterministic sandwich | An architecture where hard-coded Agent Script rails (the bread) surround and control the LLM's probabilistic reasoning (the filling). |
| Context engineering | The technical successor to prompt engineering. It designs subagents, instructions and actions grounded in Salesforce metadata and RAG to give the agent precise boundaries. |
| RAG | Retrieval-augmented generation. It grounds the agent in unstructured data. |
| Subagents | Configured units that, with actions and instructions, set the agent's boundaries. |
| Vibe-coding | Coaxing a model with clever wording and hoping for the right behavior. Agent Script replaces it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define the deterministic sandwich: Agent Script rails are the bread and LLM reasoning is the filling.
- [ ] I can explain what Agent Script is and why it replaces vibe-coding.
- [ ] I can say how context engineering differs from prompt engineering.
- [ ] I know context is grounded in Salesforce metadata and RAG over unstructured data.
- [ ] I can explain the role of subagents, actions and instructions as guardrails.
- [ ] I know flows and APIs connect the agent to business systems.
- [ ] I know the agent tester comes next to find failures before customers use the agent.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the deterministic sandwich architecture, and why is it used during the build phase?

- [ ] A. A two-layer model where the LLM handles the outer logic and inner reasoning to maximize conversational flexibility
- [ ] B. A deployment pattern where the agent alternates between deterministic and probabilistic outputs based on user sentiment
- [x] **C. An architecture where hard-coded Agent Script rails surround and control the LLM’s probabilistic reasoning, ensuring predictable outcomes for high-stakes business logic** ✅
- [ ] D. A testing framework where the agent QA lead sandwiches manual reviews between two rounds of AI-assisted test generation

**Answer:** C

> [!TIP]
>
> **Why:** The hard-coded Agent Script rails are the bread. They surround and control the LLM's probabilistic reasoning, which is the filling. This keeps high-stakes logic predictable. The other options describe things that don't exist in the unit: LLM-controlled outer logic, sentiment-based alternation, or a testing framework.

### Question 2

How does context engineering differ from prompt engineering in the build phase of the ADLC?

- [ ] A. Prompt engineering configures subagents and API connections; context engineering writes natural language instructions for the LLM.
- [ ] B. Context engineering focuses on shortening conversation turns; prompt engineering focuses on expanding the LLM's topic coverage.
- [x] **C. Context engineering designs a system of subagents, instructions, rules, and actions grounded in Salesforce metadata and RAG, giving the agent precise boundaries rather than relying on clever wording.** ✅
- [ ] D. Prompt engineering uses the Salesforce catalog to map metadata; context engineering replaces the catalog with unstructured data from external sources.

**Answer:** C

> [!TIP]
>
> **Why:** Context engineering is the successor to prompt engineering. It builds a grounded system of subagents, instructions and actions with precise boundaries. The first option swaps the two definitions. The other two invent differences.

### Question 3

In the deterministic sandwich, what does the 'filling' represent?

- [ ] A. The hard-coded Agent Script rails
- [x] **B. The probabilistic reasoning of the LLM** ✅
- [ ] C. The Salesforce metadata
- [ ] D. The agent tester's test cases

**Answer:** B

> [!TIP]
>
> **Why:** The LLM's probabilistic reasoning is the filling. The Agent Script rails are the bread that surrounds and controls it.

### Question 4

What is Agent Script?

- [ ] A. A proprietary, closed testing tool
- [x] **B. A standardized, open-sourced language for defining the agent's brain** ✅
- [ ] C. A prompt template library for coaxing the LLM
- [ ] D. A reporting dashboard for agent performance

**Answer:** B

> [!TIP]
>
> **Why:** Agent Script is a standardized, open-sourced language that lets builders define the agent's behavior deterministically.

### Question 5

Which are benefits of building with deterministic logic instead of relying on a standalone LLM? (Select all that apply.)

- [x] **A. The agent follows a predictable path** ✅
- [x] **B. High-stakes business logic follows a strict path** ✅
- [ ] C. The agent can be steered by clever wording alone
- [x] **D. A basic chatbot becomes a system that executes complex business processes with precision** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Deterministic logic gives predictability, strict paths for high-stakes logic and precise execution of business processes. Relying on clever wording alone is the coaxing approach that the build phase moves away from.

### Question 6

Context engineering is grounded by which of the following? (Select all that apply.)

- [x] **A. Salesforce metadata** ✅
- [x] **B. Unstructured data through RAG** ✅
- [ ] C. Random web content with no controls
- [ ] D. A blank-slate experiment

**Answer:** A, B

> [!TIP]
>
> **Why:** Context engineering is grounded by Salesforce metadata and by unstructured data through RAG. This means the agent doesn't start from a blank slate.

### Question 7

How does the agent builder give the agent the ability to do real work, such as updating a shipping address or processing a return?

- [x] **A. By connecting it to business systems through flows and APIs** ✅
- [ ] B. By lengthening the prompt
- [ ] C. By letting the LLM improvise the steps
- [ ] D. By removing all subagents

**Answer:** A

> [!TIP]
>
> **Why:** Connecting the agent to business systems through flows and APIs lets it complete tasks accurately. Prompt length and improvisation don't provide that capability.

### Question 8

What do subagents, actions and instructions achieve together?

- [x] **A. They prevent the agent from wandering into irrelevant tasks or accessing unauthorized data, keeping it within safety and compliance standards** ✅
- [ ] B. They replace the need for testing
- [ ] C. They make the LLM fully probabilistic
- [ ] D. They remove the need for Agent Script

**Answer:** A

> [!TIP]
>
> **Why:** These configurations are the agent's rules of engagement and set its boundaries. They don't replace testing. The agent tester still checks for failures next.

### Question 9

Why is a built agent not necessarily a reliable agent, according to the unit?

- [x] **A. Because the agent tester must still identify potential failures before any customer interacts with the system** ✅
- [ ] B. Because Agent Script is unreliable
- [ ] C. Because deterministic logic cannot be tested
- [ ] D. Because RAG is optional

**Answer:** A

> [!TIP]
>
> **Why:** Building is a milestone, but reliability under pressure has to be checked. The agent tester does this next, before customers interact with the agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, B, D |
| 6 | A, B |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build: Translate Business Objectives into Reality with the Agent Builder](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/build-translate-business-objectives-into-reality-with-the-agent-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **2️⃣ Plan: Define Measurable Success Criteria with the Chief AI Officer**](../02-plan-define-measurable-success-criteria-with-the-chief-ai-of/README.md) · [↪️ Next **4️⃣ Test: Validate Edge Cases and Scenario Reliability with the Agent Tester**](../04-test-validate-edge-cases-and-scenario-reliability-with-the-a/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
