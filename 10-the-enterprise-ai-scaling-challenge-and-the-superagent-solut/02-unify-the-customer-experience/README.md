# Unify the Customer Experience

> [!NOTE]
>
> Section 2 of 3 · Module [The Enterprise AI Scaling Challenge and the Superagent Solution](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution) · original page: [Unify the Customer Experience](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/unify-the-customer-experience)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce multi-agent orchestration removes agent sprawl by putting one superagent in front of a team of specialized agents. You learn why fragmented agents frustrate users (multiple sites, multiple logins), how the single front-door provides shared context and a single authentication, how the two roles (superagent and specialized agent) split responsibilities, and the win-win-win value for end-users, businesses and IT. The running example is a shopper returning a jacket ordered online.

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [⬅️ Previous **1️⃣ Learn the Pitfalls of Scaling AI**](../01-learn-the-pitfalls-of-scaling-ai/README.md) · [↪️ Next **3️⃣ Resolve Context Loss with Floating Context**](../03-resolve-context-loss-with-floating-context/README.md)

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

### 1. Stop the Agent Sprawl

- Agent sprawl is a fragmented maze of separate agents and portals where value is trapped and customers are frustrated.
- Example: a shopper returning a jacket must look up the order on the shop site, re-authenticate on a returns portal, and log in again to a loyalty and rewards hub to protect their points. Three sites, three logins, one frustrated customer who may just call.
- Agentforce multi-agent orchestration solves this by deploying one agent across all channels that orchestrates a team of specialized agents behind the scenes.
- The multi-agent architecture sits on the back end, so the customer never has to navigate to find the right agent and gets accurate, relevant responses.

### 2. The Single Front-Door

- The single front-door is the primary point of contact for the user and knows how to best accomplish complex tasks across the enterprise.
- Shared context: the primary agent retains user history and context, so customers never repeat themselves when working across channels.
- No more re-authentication: because there is one interface, users don't need to log in multiple times to talk to different departments.
- Relevant and accurate responses: superagents coordinate specialized agents that deliver better domain-specific answers.

### 3. The Roles in a Unified Architecture

- Superagent (primary): the central intelligence and single point of contact. It maintains context and delegates sub-tasks. Example: a website agent that fields a shopper's request to return a jacket.
- Specialized agent (delegate): a domain-specific expert that receives tasks from the superagent to execute distinct workflows.
- In the jacket example, a returns agent initiates the exchange, a shopping agent looks up the original order, and a loyalty agent ensures points are protected. The superagent triggers each one without the customer re-authenticating.

### 4. The Win-Win-Win

- For the user: faster resolutions. They never repeat themselves or juggle different chat windows for different departments.
- The learning objectives also name businesses and IT as beneficiaries of the unified interface, alongside end-users.
- The next unit covers how to make sure the agent doesn't forget who the customer is halfway through a conversation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent sprawl | A fragmented set of separate agents and portals that forces users to navigate and re-authenticate repeatedly, trapping value and frustrating customers. |
| Agentforce multi-agent orchestration | An approach that deploys one agent across all channels and orchestrates a team of specialized agents behind the scenes. |
| Single front-door | The one primary point of contact for the user, which knows how to accomplish complex tasks across the enterprise. |
| Superagent (primary) | The central intelligence and single point of contact; maintains context and delegates sub-tasks. |
| Specialized agent (delegate) | A domain-specific expert that receives tasks from the superagent and executes distinct workflows. |
| Shared context | User history and context retained by the primary agent so customers don't repeat themselves across channels. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define agent sprawl and give the jacket-return example.
- [ ] I can explain how a single front-door removes repeated authentication.
- [ ] I can describe shared context and why it matters.
- [ ] I can distinguish the superagent (primary) from a specialized agent (delegate).
- [ ] I can name the agents in the jacket example and their tasks.
- [ ] I can articulate the win-win-win value for users, businesses and IT.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A customer contacts a retailer’s website agent to return a jacket. The website agent silently coordinates with a returns agent, a shopping agent, and a loyalty agent—all without the customer re-authenticating. Which role does the website agent fulfill in this architecture?

- [ ] A. A specialized agent, executing the specific return workflow on behalf of the user
- [ ] B. An agent delegate, receiving a task from a higher-level orchestrator and processing it independently
- [x] **C. A superagent (primary orchestrator), maintaining context and delegating sub-tasks to domain specialists** ✅
- [ ] D. An agent QA lead, verifying that each subagent response meets quality thresholds before delivery.

**Answer:** C

> [!TIP]
>
> **Why:** The website agent is the single point of contact that keeps context and delegates sub-tasks, which defines the superagent (primary). Specialized agents and delegates receive tasks rather than issuing them. A QA lead role isn't one of the two roles in the architecture.

### Question 2

What’s the primary reason a unified front-door interface eliminates the need for multiple re-authentications in a multi-agent architecture?

- [ ] A. Each specialized agent stores its own encrypted copy of the user’s credentials for faster access.
- [ ] B. The LLM predicts the user’s identity based on their conversation history and auto-fills login fields.
- [x] **C. There’s a single interface that serves as the point of contact, so the user only authenticates once.** ✅
- [ ] D. Specialized agents bypass authentication entirely when they receive a delegated task from the orchestrator.

**Answer:** C

> [!TIP]
>
> **Why:** Because there is one interface acting as the point of contact, the user authenticates only once. The other options describe credential copies, identity prediction or bypassing authentication, none of which the unit describes.

### Question 3

What is agent sprawl?

- [x] **A. A fragmented maze of separate agents where value is trapped and customers are frustrated** ✅
- [ ] B. Adding specialized agents behind a single superagent
- [ ] C. Deploying one agent across all channels
- [ ] D. A method of retaining user context across channels

**Answer:** A

> [!TIP]
>
> **Why:** Agent sprawl is the fragmented maze of separate agents and portals. The other options describe the solution (orchestration, single front-door, shared context).

### Question 4

Which are responsibilities of the superagent? (Select all that apply.)

- [x] **A. Acting as the single point of contact** ✅
- [x] **B. Maintaining context** ✅
- [x] **C. Delegating sub-tasks** ✅
- [ ] D. Executing distinct domain-specific workflows as a delegate

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The superagent is the central intelligence that is the single contact point, maintains context and delegates. Executing distinct workflows is the specialized agent's job.

### Question 5

In the jacket-return example, which agent looks up the original order?

- [ ] A. Returns agent
- [x] **B. Shopping agent** ✅
- [ ] C. Loyalty agent
- [ ] D. Website agent

**Answer:** B

> [!TIP]
>
> **Why:** The shopping agent looks up the original order. The returns agent initiates the exchange, the loyalty agent protects points, and the website agent is the superagent.

### Question 6

What does the loyalty agent do in the example?

- [ ] A. Initiates the exchange
- [ ] B. Fields the shopper's request on the website
- [x] **C. Ensures the shopper's points are protected** ✅
- [ ] D. Looks up the original order

**Answer:** C

> [!TIP]
>
> **Why:** The loyalty agent ensures the shopper's points are protected; other tasks belong to the returns agent, the superagent and the shopping agent respectively.

### Question 7

Which benefit does the unit give for the end user of the unified interface?

- [x] **A. Faster resolutions without repeating themselves or juggling chat windows** ✅
- [ ] B. Needing to choose the right department agent first
- [ ] C. Separate logins for greater security per department
- [ ] D. Manually transferring context between agents

**Answer:** A

> [!TIP]
>
> **Why:** Users get faster resolutions and never repeat themselves or juggle different chat windows. The other options reintroduce the friction the front-door removes.

### Question 8

Why does the primary agent retain user history and context?

- [x] **A. So customers never repeat themselves when working across channels** ✅
- [ ] B. So specialized agents can store the user's credentials
- [ ] C. So the customer can choose which specialized agent to contact
- [ ] D. So separate portals can be kept for each department

**Answer:** A

> [!TIP]
>
> **Why:** Shared context means customers don't need to repeat themselves across channels. The other options are not described in the unit and contradict the unified approach.

### Question 9

Where does the multi-agent architecture sit relative to the customer?

- [x] **A. On the back end, so the customer never has to find the right agent** ✅
- [ ] B. On the front end, where the customer picks a specialist
- [ ] C. In a separate returns portal
- [ ] D. In the loyalty hub only

**Answer:** A

> [!TIP]
>
> **Why:** The unit says the multi-agent architecture is created on the back end so customers never navigate to find the right agent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Unify the Customer Experience](https://trailhead.salesforce.com/content/employee/modules/the-enterprise-ai-scaling-challenge-and-the-superagent-solution/unify-the-customer-experience)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Enterprise AI Scaling Challenge and the Superagent Solution**](../README.md) · [⬅️ Previous **1️⃣ Learn the Pitfalls of Scaling AI**](../01-learn-the-pitfalls-of-scaling-ai/README.md) · [↪️ Next **3️⃣ Resolve Context Loss with Floating Context**](../03-resolve-context-loss-with-floating-context/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
