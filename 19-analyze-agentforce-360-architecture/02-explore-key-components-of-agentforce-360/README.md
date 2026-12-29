# Explore Key Components of Agentforce 360

> [!NOTE]
>
> Section 2 of 4 · Module [Analyze Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture) · original page: [Explore Key Components of Agentforce 360](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/explore-key-components-of-agentforce-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the building blocks of an Agentforce 360 agent. It covers the five essential ingredients (Role, Data, Actions, Guardrails, Channels), how subagents and instructions organize an agent's expertise, how Agentforce Builder in Agentforce Studio lets you build agents with low code, how the Agentforce Reasoning Engine decides what to do, the two kinds of actions (Standard and Custom), and the built-in guardrails that keep agents safe and controllable. It takes about 5 minutes and leads into technical discovery.

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce 360 Architecture**](../01-get-started-with-agentforce-360-architecture/README.md) · [↪️ Next **3️⃣ Conduct Technical Discovery and Requirement Gathering**](../03-conduct-technical-discovery-and-requirement-gathering/README.md)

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

### 1. 5 Essential Ingredients

- Every functional agent needs five core components. If one is missing, you have a script, not an agent.
- Role: the agent's job description.
- Data: what the agent knows. A trusted knowledge foundation gives it context.
- Actions: what the agent can actually do, meaning the tasks it performs.
- Guardrails: how the agent stays safe. Boundaries keep it operating safely and accurately.
- Channels: where the agent lives. You choose Slack, web, mobile, or CRM.

### 2. Organizing Intelligence: Subagents and Instructions

- Subagents are the expertise. A subagent is a container of specialized knowledge, actions and logic that keeps the agent focused. Example: a Case Management subagent holds everything needed to solve a support ticket.
- Instructions are the playbook. They are natural language guidelines that tell the agent how to behave.
- Instructions can include conditional logic written in plain English, such as 'If the customer is a VIP, escalate immediately.'

### 3. Agent Builder: The Low-Code Studio

- Agentforce Builder is a visual, conversational interface in Agentforce Studio. You describe what you want and the builder configures it. The pitch for non-technical buyers is: if you can write a document, you can build an agent.
- To open it, search for Agentforce Studio in the App Launcher.
- Canvas experience: you write instructions naturally. AI helps structure the logic and insert variables, using shortcuts like @ and /.
- Dual views: you can toggle between Canvas view (natural language authoring) and Script view (technical precision). Both work on the same underlying Agent Script, which bridges business users and developers.

### 4. The Brain: Agentforce Reasoning Engine

- The Reasoning Engine is the differentiator. It doesn't just match keywords. It is the decision-making system that plans sequences of actions.
- Topic Classification asks what the user is actually asking for.
- Action Planning asks what logical sequence of steps will solve the request.
- Context Management asks what information the agent already has and what it still needs.
- Bring Your Own LLM is available for specific prompt-based actions. The Reasoning Agent relies on the trusted OpenAI engine protected by the Trust Layer.

### 5. Actions: Standard vs Custom

- An agent is defined by what it can execute. There are two paths.
- Standard Actions (speed) are prebuilt and cover common CRM operations: get record details, update records, summarize data.
- Custom Actions (power) let you reuse your existing Salesforce investment. They can connect to Flows, Apex, APIs (external systems), and Prompt Templates.
- Custom Actions can also be registered as Model Context Protocol (MCP) tools. This is Generally Available with a first-party MCP server and headless registration, so any external agent or IDE can call Agentforce actions directly without a UI.

### 6. Safety First: Built-In Guardrails

- Enterprise customers care most about control. Every component operates within Salesforce's safety system.
- Einstein Trust Layer protects data privacy and security.
- Prompt Defense prevents injection attacks and manipulation.
- Boundaries define clearly what an agent can't do.
- Audit Trail provides a complete log of every decision and action.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Role | The agent's job description, one of the five essential ingredients. |
| Subagent | A container of specialized knowledge, actions and logic for one area of expertise, such as Case Management. |
| Instructions | Natural language guidelines, including conditional logic, that tell the agent how to behave. |
| Agentforce Builder | A visual, conversational low-code interface in Agentforce Studio for building agents. |
| Agent Script | The underlying definition shared by Canvas view and Script view in Agentforce Builder. |
| Reasoning Engine | The decision-making system that classifies topics, plans actions and manages context. |
| Standard Actions | Prebuilt actions for common CRM operations such as getting record details, updating records and summarizing data. |
| Custom Actions | Actions that connect agents to Flows, Apex, APIs, Prompt Templates or MCP tools. |
| Model Context Protocol (MCP) | A protocol through which agent actions are registered as tools so external agents or IDEs can call them. |
| Einstein Trust Layer | Safety layer that protects data privacy and security. |
| Prompt Defense | Protection against injection attacks and manipulation. |
| Audit Trail | A complete log of every decision and action. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the five essential ingredients: Role, Data, Actions, Guardrails, Channels.
- [ ] Explain subagents (expertise) versus instructions (playbook).
- [ ] Say how to reach Agentforce Builder and describe Canvas versus Script view.
- [ ] Name the three Reasoning Engine capabilities.
- [ ] Contrast Standard Actions (speed) with Custom Actions (power) and list Custom Action targets.
- [ ] Describe MCP tool registration.
- [ ] List the four built-in guardrails: Einstein Trust Layer, Prompt Defense, Boundaries, Audit Trail.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the two distinct paths for defining what an agent can execute in Agentforce?

- [x] **A. Standard Actions that are prebuilt for common CRM operations, and Custom Actions that connect to Flows, Apex, APIs, and Prompt Templates** ✅
- [ ] B. Topic-based Actions that organize knowledge containers, and Instruction-based Actions that provide behavioral guidelines
- [ ] C. Canvas Actions that use natural language authoring, and Script Actions that require technical coding expertise
- [ ] D. Reasoning Actions that plan sequences of steps, and Classification Actions that interpret user requests

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce offers Standard Actions (prebuilt, for common CRM operations) and Custom Actions (Flows, Apex, APIs, Prompt Templates). The other options mix up subagents, instructions, builder views and Reasoning Engine functions, which are not action types.

### Question 2

Which of the following are the five essential ingredients of an agent?

- [x] **A. Role, Data, Actions, Guardrails, Channels** ✅
- [ ] B. Role, Topics, Flows, Apex, Channels
- [ ] C. Data, Prompts, Reports, Guardrails, Dashboards
- [ ] D. Subagents, Instructions, Actions, Audit Trail, Canvas

**Answer:** A

> [!TIP]
>
> **Why:** The five ingredients are Role, Data, Actions, Guardrails and Channels. The others are real concepts but not the five ingredients.

### Question 3

What is a subagent?

- [x] **A. A container of specialized knowledge, actions and logic that keeps the agent focused** ✅
- [ ] B. A log of every decision the agent makes
- [ ] C. A prebuilt CRM action
- [ ] D. A channel such as Slack

**Answer:** A

> [!TIP]
>
> **Why:** A subagent is a container of specialized expertise, such as Case Management. The audit trail is the log, and Slack is a channel.

### Question 4

Which statement best describes instructions?

- [x] **A. Natural language guidelines that tell the agent how to behave and can include conditional logic** ✅
- [ ] B. Compiled Apex classes that run agent logic
- [ ] C. Prebuilt actions for updating records
- [ ] D. Encryption rules for data

**Answer:** A

> [!TIP]
>
> **Why:** Instructions are the playbook, written in natural language, e.g. 'If the customer is a VIP, escalate immediately.'

### Question 5

How do you access Agentforce Builder?

- [x] **A. Search for Agentforce Studio in the App Launcher** ✅
- [ ] B. Open Flow Builder and choose Agents
- [ ] C. Use Setup > Apex Classes
- [ ] D. Install it from AppExchange

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Builder is in Agentforce Studio, which you find by searching the App Launcher.

### Question 6

Which are true about Canvas view and Script view in Agentforce Builder?

- [x] **A. Canvas view is for natural language authoring** ✅
- [x] **B. Script view is for technical precision** ✅
- [x] **C. Both work on the same underlying Agent Script** ✅
- [ ] D. They are separate agents that must be synchronized manually

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The two views are toggles over the same Agent Script, bridging business users and developers. They are not separate agents.

### Question 7

Which three capabilities make up what the Reasoning Engine does?

- [x] **A. Topic Classification, Action Planning, Context Management** ✅
- [ ] B. Keyword Matching, Data Deletion, Reporting
- [ ] C. Prompt Defense, Audit Trail, Boundaries
- [ ] D. Canvas, Script, Variables

**Answer:** A

> [!TIP]
>
> **Why:** The Reasoning Engine classifies topics, plans action sequences and manages context. It does not just match keywords. The third option lists guardrails.

### Question 8

Which of the following can Custom Actions connect to?

- [x] **A. Flows** ✅
- [x] **B. Apex** ✅
- [x] **C. External systems via APIs** ✅
- [x] **D. Prompt Templates** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Custom Actions reuse existing investment through Flows, Apex, APIs and Prompt Templates. Agent actions can also be registered as MCP tools.

### Question 9

What does the Audit Trail provide?

- [x] **A. A complete log of every decision and action** ✅
- [ ] B. Protection against injection attacks
- [ ] C. A definition of what the agent can't do
- [ ] D. Encryption of data in transit only

**Answer:** A

> [!TIP]
>
> **Why:** The Audit Trail logs every decision and action. Prompt Defense handles injection attacks, and Boundaries define what the agent can't do.

### Question 10

What does registering agent actions as MCP tools allow?

- [x] **A. Any external agent or IDE can call Agentforce actions directly without a UI** ✅
- [ ] B. Agents can only be used inside Slack
- [ ] C. Actions are limited to standard CRM operations
- [ ] D. The Trust Layer is disabled

**Answer:** A

> [!TIP]
>
> **Why:** MCP is Generally Available with a first-party MCP server and headless registration, letting external agents or IDEs call Agentforce actions directly.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A, B, C |
| 7 | A |
| 8 | A, B, C, D |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Key Components of Agentforce 360](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/explore-key-components-of-agentforce-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce 360 Architecture**](../01-get-started-with-agentforce-360-architecture/README.md) · [↪️ Next **3️⃣ Conduct Technical Discovery and Requirement Gathering**](../03-conduct-technical-discovery-and-requirement-gathering/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
