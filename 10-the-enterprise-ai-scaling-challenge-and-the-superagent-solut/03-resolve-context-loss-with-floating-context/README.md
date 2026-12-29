# Resolve Context Loss with Floating Context

> [!NOTE]
>
> Section 3 of 3 · Module [The Enterprise AI Scaling Challenge and the Superagent Solution](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution) · original page: [Resolve Context Loss with Floating Context](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/resolve-context-loss-with-floating-context)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the "AI amnesia" problem, called context loss, that happens when specialized agents work in isolation in a fragmented "maze" architecture. It then introduces floating context (also called shared session memory). Floating context is the superagent pillar that keeps user identity and conversation history intact as work moves between agents. The unit ends with the "no-amnesia" value proposition for three audiences: users, businesses, and IT. The unit takes about 5 minutes.

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [⬅️ Previous **2️⃣ Unify the Customer Experience**](../02-unify-the-customer-experience/README.md)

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

- Explain floating context and how it prevents the AI amnesia problem by preserving user identity and conversation history across subagent handoffs.
- Identify the direct business impacts of context loss in a fragmented agent architecture: customer frustration, increased user friction, and siloed experiences.
- Apply the no-amnesia value proposition when positioning superagents to users, businesses, and IT.

### 2. The amnesia problem: context loss

- In a fragmented maze architecture, specialized agents act in total isolation.
- This causes context loss, a form of AI amnesia across the user journey.
- Example: a shopper gives their order number to a website agent to start a jacket return. The website agent transfers them to a specialized returns agent to process the exchange. The returns agent often has no idea who the shopper is or what was just discussed.
- Customer frustration: the user has to repeat information they already provided.
- User friction: the user juggles multiple interfaces and re-authenticates several times to get one answer.
- Siloed experiences: value is trapped in individual agents that cannot communicate with each other.

### 3. The solution: floating context

- Floating context, also known as shared session memory, is the core pillar of superagent intelligence. It ensures user identity and conversation history are preserved as the interaction moves between agents.
- A handoff is no longer a cold start. Data floats along with the user.
- Shared memory: the superagent (the primary orchestrator) retains the full history and context of the session.
- Seamless transitions: when the superagent routes sub-tasks to specialized delegate agents, it passes the necessary context so they can act immediately.
- Continuous conversation: the customer experience stays a single, unified interaction across the whole enterprise.

### 4. Why this wins: the no-amnesia value proposition

- Selling Agentforce Multi-Agent Orchestration means selling a No-Amnesia experience.
- For the user: faster resolutions, because they never have to repeat themselves.
- For the business: better operational efficiency, as agents move from slow, human-coordinated handoffs to instant execution.
- For IT: a single, trusted context layer, powered by Data 360, that grounds agents in accurate, real-time business context.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Context loss | AI amnesia in a fragmented architecture. Isolated agents cannot share session data, so a receiving agent does not know the user's identity or what was already discussed. |
| Fragmented maze architecture | A setup where specialized agents act in total isolation and cannot communicate with one another. |
| Floating context (shared session memory) | The superagent pillar that preserves user identity and conversation history as the interaction moves between agents. |
| Superagent | The primary orchestrator. It retains the full session history and routes sub-tasks to specialized delegate agents, passing along the needed context. |
| Delegate agent (subagent) | A specialized agent that receives a sub-task and the necessary context from the superagent so it can act immediately. |
| Data 360 | The platform that powers the single, trusted context layer. It grounds agents in accurate, real-time business context for IT. |
| No-amnesia experience | The value proposition of Agentforce Multi-Agent Orchestration: customers never have to repeat themselves across agents. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define context loss and give the order-number return example.
- [ ] I can list the three impacts of context loss: customer frustration, user friction, and siloed experiences.
- [ ] I can define floating context and name its alternative name, shared session memory.
- [ ] I can describe the three floating-context mechanics: shared memory, seamless transitions, and continuous conversation.
- [ ] I can state the no-amnesia benefit for users, for the business, and for IT, including Data 360.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A customer tells a website agent their order number to initiate a return. When the website agent routes the task to a returns agent, the returns agent has no record of the order number and asks the customer to repeat it. What core problem does this scenario illustrate?

- [ ] A. Intelligent task routing failure, where the orchestrator sent the task to the wrong specialized agent
- [x] **B. Context loss, where isolated agents in a fragmented maze cannot share session data across handoffs** ✅
- [ ] C. Task decomposition failure, where the request was not properly broken into distinct sub-tasks.
- [ ] D. An agent script error, where deterministic routing logic sent the user into a prompt doom loop.

**Answer:** B

> [!TIP]
>
> **Why:** The task went to the right kind of agent (returns). The failure is that the isolated agents could not share session data, so the order number was lost. That is context loss in a fragmented maze architecture. The other options describe routing, decomposition, or scripting problems that the scenario does not show.

### Question 2

Floating context provides a “no-amnesia experience” for three audiences. Which of these correctly describes the benefit for IT specifically?

- [ ] A. Faster resolutions because customers never have to repeat themselves across chat windows
- [ ] B. Improved operational efficiency as agents eliminate slow, human-coordinated handoffs
- [x] **C. A single, trusted context layer powered by Data 360 that grounds agents in accurate, real-time business context** ✅
- [ ] D. Domain-specific agents with narrower scopes that hallucinate less and produce more relevant responses

**Answer:** C

> [!TIP]
>
> **Why:** For IT, the benefit is a single trusted context layer powered by Data 360. Faster resolutions are the user benefit, and operational efficiency is the business benefit. The last option is not one of the three no-amnesia benefits.

### Question 3

Which term is another name for floating context?

- [ ] A. Task decomposition
- [x] **B. Shared session memory** ✅
- [ ] C. Deterministic routing
- [ ] D. Prompt grounding

**Answer:** B

> [!TIP]
>
> **Why:** The unit says floating context is also known as shared session memory.

### Question 4

Which are direct business impacts of context loss in a fragmented agent architecture? Select all that apply.

- [x] **A. Customer frustration** ✅
- [x] **B. User friction from re-authenticating and juggling interfaces** ✅
- [x] **C. Siloed experiences** ✅
- [ ] D. Instant execution of handoffs

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names customer frustration, user friction, and siloed experiences. Instant execution is a benefit of floating context and orchestration, not a result of context loss.

### Question 5

In the superagent architecture, which component retains the full history and context of the session?

- [ ] A. Each specialized delegate agent separately
- [x] **B. The superagent, as primary orchestrator** ✅
- [ ] C. The end user
- [ ] D. A human agent coordinating handoffs

**Answer:** B

> [!TIP]
>
> **Why:** The superagent is the primary orchestrator. It holds the shared memory and passes the needed context to delegate agents when it routes sub-tasks.

### Question 6

What is the main benefit of floating context for the business audience?

- [x] **A. Improved operational efficiency as agents move from slow, human-coordinated handoffs to instant execution** ✅
- [ ] B. A single trusted context layer powered by Data 360
- [ ] C. Users never have to repeat themselves
- [ ] D. Agents are isolated from each other for security

**Answer:** A

> [!TIP]
>
> **Why:** Operational efficiency from instant execution instead of human-coordinated handoffs is the business value. The context layer is the IT value. Not repeating themselves is the user value. Isolation is the cause of the problem, not a benefit.

### Question 7

How does floating context change what happens at a handoff between agents?

- [ ] A. The handoff becomes a cold start so the new agent begins fresh
- [x] **B. User identity and conversation history travel with the user, so the delegate agent can act immediately** ✅
- [ ] C. The user must re-authenticate with each agent
- [ ] D. The conversation is split into separate interactions for each agent

**Answer:** B

> [!TIP]
>
> **Why:** With floating context, the superagent passes the necessary context to delegate agents. This avoids a cold start and keeps the experience one continuous conversation.

### Question 8

Which statement about the unit's returns example is correct?

- [ ] A. The shopper gives the order number to a returns agent, which then passes it to the website agent
- [x] **B. The returns agent in a fragmented architecture often does not know who the shopper is or what was discussed** ✅
- [ ] C. The shopper is never asked to repeat information
- [ ] D. The website agent and returns agent share one memory in a fragmented maze

**Answer:** B

> [!TIP]
>
> **Why:** The shopper gives the order number to the website agent. After the transfer, the returns agent in a fragmented maze often has no idea who they are or what was discussed. Memory is not shared in that architecture.

### Question 9

A user complains of having to log in again and again across several interfaces to get one answer. Which impact of context loss is this?

- [x] **A. User friction** ✅
- [ ] B. Siloed value
- [ ] C. Hallucination
- [ ] D. Task decomposition

**Answer:** A

> [!TIP]
>
> **Why:** The unit describes user friction as juggling multiple interfaces and re-authenticating multiple times to get one answer.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Resolve Context Loss with Floating Context](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/resolve-context-loss-with-floating-context)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [⬅️ Previous **2️⃣ Unify the Customer Experience**](../02-unify-the-customer-experience/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
