# Scale Without Adding Complexity

> [!NOTE]
>
> Section 1 of 2 · Module [Superagent Orchestration and Interoperability Standards](https://trailhead.salesforce.com/content/employee/modules/agentforce-360-multi-agent-orchestration) · original page: [Scale Without Adding Complexity](https://trailhead.salesforce.com/content/employee/modules/agentforce-360-multi-agent-orchestration/scale-without-adding-complexity)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce multi-agent orchestration. It contrasts a standard single-task Agentforce agent, which is built for one cloud and runs a predefined workflow, with a superagent. A superagent is a general-purpose coordinator that breaks complex requests into pieces and directs a team of specialist subagents. The unit walks through the three orchestration steps: task decomposition, intelligent task routing and agent delegation. It also covers shared context, which lets customers deal with a single point of contact without repeating themselves. The aim is to scale from one agent to many without scaling complexity.

---
---

[↩️ Back to **Superagent Orchestration and Interoperability Standards**](../README.md) · [↪️ Next **2️⃣ Learn the Agent-to-Agent Interoperability Standard**](../02-learn-the-agent-to-agent-interoperability-standard/README.md)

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

### 1. Single agents vs. superagent

- Most AI today is task-centric. A standard Agentforce agent is built for a specific cloud (such as Service or Sales) and executes a predefined workflow.
- Standard agents are powerful but designed to work alone, handling one job at a time.
- A superagent is a general-purpose coordinator. It doesn't just run a script: it breaks down complex requests and directs a team of specialist agents.
- The shift is described as moving from a single expert to a fully coordinated team, with the superagent directing the right specialists at the right time.

### 2. Why multi-agent orchestration matters

- Customers need a coordinated AI workforce that collaborates across departments, Salesforce orgs and even third-party platforms, not an isolated chatbot.
- Agents work together as a unified team on complex, end-to-end workflows.
- A business can scale from one agent to many without scaling complexity. The customer deals with a single point of contact while specialists work behind the scenes.

### 3. Three core orchestration steps

- Task decomposition: when a request has multiple intents, the orchestrating agent (the superagent) splits it into distinct actions, each destined for the right specialized subagent. This avoids the slower responses that come from forcing one agent to handle everything, and lets each component focus on what it does best.
- Intelligent task routing: each task is routed to the best-fit subagent by matching the user's intent against subagent metadata and descriptions.
- Agent delegation: the orchestrating agent hands tasks to the appropriate subagents, then coordinates a unified response back to the customer. Subagents are domain-specific specialists, each with their own role, instructions and actions, that execute their work and return results.

### 4. LLM-based and deterministic routing

- Large language model-based routing is flexible by default.
- For scenarios that need precision, Agent Script enables deterministic routing via graph nodes. This removes the need for if-else instructions.
- Deterministic routing works in concert with LLM-based routing. It doesn't replace it.

### 5. Shared context

- Throughout the interaction, all agents share user history and context.
- Customers never repeat themselves, even when multiple agents collaborate behind the scenes.
- The primary agent retains the full session state, which gives a seamless, unified experience across every touchpoint.

### 6. Resources named in this unit

- A Guidebook for Agentforce Interoperability Patterns (document).
- Multi-Agent Orchestration Demo (video).
- Orchestrate Other Agents (Beta) release notes.
- Superagent Architecture Diagrams: Agent Fabric, Slackbot & Agentforce (Slack Canvas).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Standard Agentforce agent | A task-centric agent built for a specific cloud (like Service or Sales) that executes a predefined workflow and is designed to work alone. |
| Superagent | A general-purpose coordinator (the orchestrating agent) that decomposes complex requests and directs a team of specialist subagents. |
| Multi-agent orchestration | Agentforce capability that lets agents work together as a unified team on complex, end-to-end workflows, so a business can scale without scaling complexity. |
| Subagent | A domain-specific specialist with its own role, instructions and actions that executes assigned work and returns results. |
| Task decomposition | Breaking a multi-intent request into distinct actions, each destined for the right specialized subagent. |
| Intelligent task routing | Sending each task to the best-fit subagent by matching user intent against subagent metadata and descriptions. |
| Agent delegation | The orchestrating agent hands tasks to subagents and coordinates a unified response back to the customer. |
| Agent Script | Capability that enables deterministic routing via graph nodes, without if-else instructions, alongside LLM-based routing. |
| Shared context | User history and session state shared by all agents, retained by the primary agent, so customers never repeat themselves. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can contrast a standard single-task Agentforce agent with a superagent.
- [ ] I can name and explain the three orchestration steps: task decomposition, intelligent task routing and agent delegation.
- [ ] I can explain how routing uses subagent metadata and descriptions.
- [ ] I know Agent Script gives deterministic routing via graph nodes and works alongside LLM-based routing.
- [ ] I can describe how shared context lets customers avoid repeating themselves.
- [ ] I can explain how businesses scale agents without scaling complexity.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does a superagent differ from a standard single-task Agentforce agent?

- [ ] A. A superagent is limited to one cloud (like Service or Sales), while a standard agent can span departments.
- [x] **B. A superagent acts as a general-purpose coordinator that decomposes requests and directs a team of specialist agents, while a standard agent is designed to work alone on a single task.** ✅
- [ ] C. A superagent uses only deterministic script logic, while a standard agent relies entirely on LLM-based routing.
- [ ] D. A superagent eliminates the need for subagents by combining all domain expertise into a single model.

**Answer:** B

> [!TIP]
>
> **Why:** A superagent is a general-purpose coordinator that breaks down complex requests and directs specialist subagents. A standard agent is built for one cloud and works alone on a predefined workflow. The other options reverse that relationship, invent a deterministic-only claim, or say subagents are eliminated. Subagents are in fact central to orchestration.

### Question 2

When LLM-based routing needs to be replaced with precise, predictable task routing, which Agentforce capability enables deterministic routing via graph nodes?

- [ ] A. Floating Context
- [ ] B. Agent Delegation
- [x] **C. Agent Script** ✅
- [ ] D. Task Decomposition

**Answer:** C

> [!TIP]
>
> **Why:** Agent Script enables deterministic routing via graph nodes, so if-else instructions aren't needed. Agent Delegation is the handoff step and Task Decomposition is the splitting step. Floating Context isn't a capability described in this unit.

### Question 3

Which are the three core steps of the orchestration process?

- [x] **A. Task decomposition, intelligent task routing, agent delegation** ✅
- [ ] B. Data ingestion, model training, deployment
- [ ] C. Task routing, grounding, escalation
- [ ] D. Authentication, decomposition, reporting

**Answer:** A

> [!TIP]
>
> **Why:** The unit names task decomposition, intelligent task routing and agent delegation as the three core steps.

### Question 4

What does task decomposition do?

- [ ] A. It merges several subagents into one agent.
- [x] **B. It breaks a multi-intent request into distinct actions, each destined for the right specialized subagent.** ✅
- [ ] C. It deletes unused subagents.
- [ ] D. It stores user history for later sessions.

**Answer:** B

> [!TIP]
>
> **Why:** The orchestrating agent splits a request with multiple intents into distinct actions so each subagent can focus on what it does best. This avoids the slower responses of a single agent doing everything.

### Question 5

By default, how does intelligent task routing choose a subagent?

- [x] **A. By matching the user's intent against subagent metadata and descriptions** ✅
- [ ] B. By picking subagents at random
- [ ] C. By always using the first subagent created
- [ ] D. By asking the customer which subagent to use

**Answer:** A

> [!TIP]
>
> **Why:** Routing is LLM-based by default and matches the user's intent against subagent metadata and descriptions to find the best fit.

### Question 6

What is the purpose of shared context in multi-agent orchestration?

- [x] **A. It lets customers avoid repeating themselves, since all agents share user history and the primary agent retains full session state.** ✅
- [ ] B. It forces each subagent to use the same actions.
- [ ] C. It replaces the need for task routing.
- [ ] D. It limits collaboration to a single cloud.

**Answer:** A

> [!TIP]
>
> **Why:** Shared context gives a seamless, unified experience across all agents, so customers never repeat themselves even when multiple agents collaborate.

### Question 7

Which statements about subagents are true? (Select all that apply.)

- [x] **A. They are domain-specific specialists.** ✅
- [x] **B. Each has its own role, instructions and actions.** ✅
- [x] **C. They execute assigned work and return results.** ✅
- [ ] D. They are the single point of contact that the customer must choose between.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Subagents are specialists with their own role, instructions and actions that return results to the orchestrating agent. The customer interacts with a single point of contact and doesn't pick among subagents.

### Question 8

What business benefit does multi-agent orchestration promise?

- [x] **A. Scaling from one agent to many without scaling complexity** ✅
- [ ] B. Removing the need for any human oversight
- [ ] C. Restricting AI to one department
- [ ] D. Replacing Salesforce orgs with third-party platforms

**Answer:** A

> [!TIP]
>
> **Why:** Customers interact with a single point of contact while a coordinated team of specialists works behind the scenes. That lets a business scale agents without scaling complexity.

### Question 9

How does deterministic routing via Agent Script relate to LLM-based routing?

- [ ] A. It completely replaces LLM-based routing in all cases.
- [x] **B. It works in concert with LLM-based routing, for scenarios requiring precision.** ✅
- [ ] C. It is only used for task decomposition.
- [ ] D. It requires if-else instructions in every agent.

**Answer:** B

> [!TIP]
>
> **Why:** LLM-based routing stays flexible by default. Agent Script graph nodes add deterministic routing where precision is needed, working alongside LLM routing and removing the need for if-else instructions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Scale Without Adding Complexity](https://trailhead.salesforce.com/content/employee/modules/agentforce-360-multi-agent-orchestration/scale-without-adding-complexity)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superagent Orchestration and Interoperability Standards**](../README.md) · [↪️ Next **2️⃣ Learn the Agent-to-Agent Interoperability Standard**](../02-learn-the-agent-to-agent-interoperability-standard/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
