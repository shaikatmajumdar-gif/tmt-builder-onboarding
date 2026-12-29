# Learn the Pitfalls of Scaling AI

> [!NOTE]
>
> Section 1 of 3 · Module [The Enterprise AI Scaling Challenge and the Superagent Solution](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution) · original page: [Learn the Pitfalls of Scaling AI](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/learn-the-pitfalls-of-scaling-ai)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why scaling AI inside an enterprise tends to fail and how Agentforce multi-agent orchestration addresses it. Organizations usually get stuck between two failed architectures: the monolithic agent (one huge agent that does everything) and the fragmented maze (many isolated agents that don't share context). Multi-agent orchestration uses a superagent as the primary orchestrator and single point of contact. The superagent coordinates specialist subagents through three pillars: task decomposition, intelligent task routing and agent delegation. The result is that you scale from one agent to many without scaling complexity. Time estimate: about 5 minutes.

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [↪️ Next **2️⃣ Unify the Customer Experience**](../02-unify-the-customer-experience/README.md)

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

- Analyze the two failed AI scaling architectures and explain the operational consequences of each.
- Explain how multi-agent orchestration resolves the monolith-versus-maze dilemma through three core pillars.
- Articulate the business value of establishing a superagent as the primary orchestrator.

### 2. What multi-agent orchestration and the superagent are

- A single agent can't solve every problem. Agentforce multi-agent orchestration lets agents work together as a unified team on complex, end-to-end workflows.
- It lets a business scale agents from one to many without scaling complexity. It does this by giving users a single point of contact: a superagent.
- A superagent is the primary orchestrator. It is the central intelligence and the user's single point of contact. It maintains conversation context, decomposes complex requests and delegates sub-tasks to domain experts (specialist subagents).

### 3. Why it matters (business value)

- Move beyond chat: replace monolithic, bloated agents with specialized subagents that reason, plan and act. Their narrow scopes and limited responsibilities mean they hallucinate less and give more relevant, accurate responses.
- Stop agent sprawl: users get one point of contact instead of a confusing maze. The orchestrator keeps shared context and user history through the whole interaction, so users never repeat themselves when tasks are delegated.
- Innovate with centralized governance: business units such as finance, legal or marketing can safely build and test their own purpose-built agents. With Agentforce observability, IT keeps clear visibility and fine-grained control over every action and decision across the agent network.
- When positioning this to customers, the superagent is the front door. A team of specialist subagents works behind the scenes to deliver a seamless customer experience.

### 4. Pitfall 1: The monolithic agent

- Organizations try to build one single, massive agent to handle every business process.
- Reality: the agent becomes bloated and extremely difficult to maintain.
- Result: it is a single point of failure, slow to update and hard to govern.

### 5. Pitfall 2: The fragmented maze

- Organizations deploy dozens of isolated, specialized agents, for example separate agents for sales, service and shipping.
- Siloed experiences: users must know exactly which agent to ask for help.
- User friction: customers juggle multiple chat windows, re-authenticate several times and navigate different digital properties.
- Context loss: isolated agents can't share data. A user who gives an order number to a sales agent must repeat it after transfer to a service agent. The agents lack floating context that persists across engagement channels.

### 6. The three core pillars of a superagent

- Task decomposition: breaks multi-step requests into distinct actions for different agents.
- Intelligent task routing: routes each task to the best-fit agent by matching intent against agent metadata.
- Agent delegation: hands tasks off to subagents and coordinates a unified customer response.
- Agents share user history and context, so customers never repeat themselves when agents collaborate behind the scenes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Multi-agent orchestration | Agentforce capability that lets multiple agents work together as a unified team on complex, end-to-end workflows, behind a single point of contact. |
| Superagent | The primary orchestrator and user's single point of contact. It keeps conversation context, decomposes requests and delegates sub-tasks to specialist subagents. |
| Subagent | A specialist agent with a narrow scope and limited responsibilities. It handles delegated tasks and hallucinates less as a result. |
| Monolithic agent | One massive agent built to handle every business process. It is hard to maintain and is a single point of failure. |
| Fragmented maze | Many isolated, specialized agents that don't share context. They cause siloed experiences, user friction and context loss. |
| Task decomposition | Pillar that breaks multi-step requests into distinct actions for different agents. |
| Intelligent task routing | Pillar that sends tasks to the best-fit agent by matching intent against metadata. |
| Agent delegation | Pillar that hands tasks off to subagents and coordinates a unified customer response. |
| Floating context | Context that persists across engagement channels. Isolated agents lack it, so users must repeat information. |
| Agent sprawl | An uncontrolled proliferation of disconnected agents that creates a confusing maze for users. |
| Agentforce observability | Gives IT clear visibility and fine-grained control over every action and decision across the agent network. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the monolithic agent pitfall and its consequences (bloated, hard to maintain, single point of failure, slow to update, hard to govern).
- [ ] I can describe the fragmented maze pitfall (siloed experiences, user friction, context loss).
- [ ] I can define a superagent and say how it differs from a subagent.
- [ ] I can name and explain the three pillars: task decomposition, intelligent task routing, agent delegation.
- [ ] I can explain the three business benefits: move beyond chat, stop agent sprawl, centralized governance.
- [ ] I know that shared context and user history mean customers never repeat themselves.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A company builds one massive AI agent to handle every business process—sales, service, billing, and logistics. Six months later, a single bug in the billing logic brings the entire system down. Which architectural pitfall does this scenario best illustrate?

- [ ] A. The fragmented maze, where isolated agents cannot share context across departments
- [x] **B. The monolithic agent pitfall, where a single bloated system becomes a single point of failure** ✅
- [ ] C. A task decomposition failure, where the superagent breaks requests into incorrect sub-tasks
- [ ] D. An intelligent routing error, where the LLM mismatches user intent to the wrong subagent

**Answer:** B

> [!TIP]
>
> **Why:** One agent handling everything is the monolithic pitfall. A bug in one area takes down the whole system because it is a single point of failure. The maze involves many isolated agents. The other two options describe orchestration pillars, and this scenario has no superagent.

### Question 2

In multi-Agent orchestration, which core pillar is responsible for matching a user’s request to the best-fit subagent based on the agent’s metadata and descriptions?

- [ ] A. Agent delegation
- [ ] B. Floating context
- [x] **C. Intelligent task routing** ✅
- [ ] D. Task decomposition

**Answer:** C

> [!TIP]
>
> **Why:** Intelligent task routing matches intent against agent metadata to find the best-fit agent. Delegation hands off the task, and decomposition splits the request. Floating context is not one of the three pillars.

### Question 3

Which of the following are consequences of the fragmented maze architecture? (Select all that apply.)

- [x] **A. Users must know which agent to ask** ✅
- [x] **B. Users re-authenticate multiple times** ✅
- [ ] C. One bug can bring down the entire system
- [x] **D. Users repeat information such as an order number after a transfer** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The maze causes siloed experiences, user friction (multiple windows and re-authentication) and context loss. A single point of failure is the monolith's problem.

### Question 4

What is the role of a superagent?

- [ ] A. It replaces all subagents with one large agent
- [x] **B. It acts as primary orchestrator and single point of contact, keeping context and delegating to specialists** ✅
- [ ] C. It only handles authentication for other agents
- [ ] D. It is a specialist agent for a single department

**Answer:** B

> [!TIP]
>
> **Why:** The superagent is the central intelligence and front door. It maintains context, decomposes requests and delegates to domain experts. It does not replace subagents.

### Question 5

Which pillar breaks a multi-step request into distinct actions for different agents?

- [x] **A. Task decomposition** ✅
- [ ] B. Intelligent task routing
- [ ] C. Agent delegation
- [ ] D. Agentforce observability

**Answer:** A

> [!TIP]
>
> **Why:** Task decomposition splits multi-step requests into distinct actions. Routing picks the agent, and delegation hands off the work. Observability is a governance capability, not a pillar.

### Question 6

Why do specialized subagents tend to give more accurate responses than a monolithic agent?

- [x] **A. They have narrow scopes and limited responsibilities, so they hallucinate less** ✅
- [ ] B. They never need context
- [ ] C. They bypass governance
- [ ] D. They use more channels

**Answer:** A

> [!TIP]
>
> **Why:** Narrow scope and limited responsibility reduce hallucination and improve relevance. The other options are not claimed, and subagents share context rather than needing none.

### Question 7

How does Agentforce observability support centralized governance?

- [x] **A. It lets IT see and finely control every action and decision across the agent network** ✅
- [ ] B. It stops business units from building agents
- [ ] C. It merges all agents into one
- [ ] D. It removes the need for a superagent

**Answer:** A

> [!TIP]
>
> **Why:** Observability gives IT visibility and fine-grained control. This lets business units like finance, legal or marketing safely build and test their own agents.

### Question 8

Which describes the monolithic agent's operational consequences?

- [x] **A. Slow to update, hard to govern, and a single point of failure** ✅
- [ ] B. Users must juggle multiple chat windows
- [ ] C. Agents lose floating context across channels
- [ ] D. Too many specialist agents exist

**Answer:** A

> [!TIP]
>
> **Why:** A bloated monolith is difficult to maintain, slow to update, hard to govern and a single point of failure. The other options describe the maze.

### Question 9

Which pillar hands off tasks to subagents and coordinates a unified customer response?

- [ ] A. Task decomposition
- [x] **B. Agent delegation** ✅
- [ ] C. Intelligent task routing
- [ ] D. Floating context

**Answer:** B

> [!TIP]
>
> **Why:** Agent delegation hands tasks to subagents and coordinates the unified response.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A, B, D |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn the Pitfalls of Scaling AI](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/learn-the-pitfalls-of-scaling-ai)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [↪️ Next **2️⃣ Unify the Customer Experience**](../02-unify-the-customer-experience/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
