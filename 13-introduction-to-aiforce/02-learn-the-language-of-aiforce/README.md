# Learn the Language of AIforce

> [!NOTE]
>
> Section 2 of 5 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360) · original page: [Learn the Language of AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/learn-the-language-of-headless-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit builds the shared vocabulary behind Salesforce AIforce (also referred to in the source as Headless 360). It explains what going headless means, how APIs, MCP, platform-hosted MCP servers, the Salesforce CLI, IDEs and ADLC Skills let developers and agents reach Salesforce from anywhere, and the agent concepts you will hear in customer conversations: deterministic vs probabilistic behavior, skills, A2A and orchestration. It also walks through the five systems of the Agentic Enterprise Architecture: Context (Data 360), Record (Customer 360), Agency (Agentforce), Insight (Tableau) and Engagement (Slack). The unit takes about 25 minutes.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **1️⃣ Discover What Headless Means for Your Customers**](../01-discover-what-headless-means-for-your-customers/README.md) · [↪️ Next **3️⃣ Understand the Customer Challenges AIforce Addresses**](../03-understand-the-customer-challenges-aiforce-addresses/README.md)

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

### 1. Core terms: Headless, APIs and MCP

- Headless means decoupling the Salesforce backend intelligence (data, logic and APIs) from any fixed UI or screen. Salesforce can then be used from a custom app, a chat tool, a developer IDE or an AI agent without the standard Salesforce interface.
- Simple version: Salesforce capabilities are no longer tied to a single front door. They are accessible from anywhere.
- APIs work like waiters in a restaurant. The app or agent makes a request, the API takes it to the system (the kitchen) and returns the result. In AIforce, any app, agent or tool can use APIs to request data, trigger workflows or take action without opening the Salesforce UI.
- MCP (Model Context Protocol) is the open standard that lets any AI agent call Salesforce tools. It works like a universal plug. Agents do not need custom one-off integrations, because MCP gives a standard way to connect, call tools, query data and take action.
- Platform-Hosted MCP Servers are Salesforce-managed servers that expose your Salesforce APIs, data and logic as tools any AI agent can call. There is no integration code to write and no servers to stand up, and all Salesforce trust controls are enforced automatically on every call.
- The key differentiator of hosted MCP servers is that Salesforce runs the infrastructure and enforces trust automatically. For customers, this is the difference between a months-long integration project and being up and running in days.

### 2. Developer tools: CLI, IDE and ADLC Skills

- The Salesforce CLI is a developer tool for working with Salesforce from a terminal. You can create, deploy and manage Salesforce components without a browser. With AIforce, CLI capabilities are expanding to support agentic development workflows.
- An IDE is where developers write, test and deploy code. Examples are Agentforce Vibes IDE, VS Code, Cursor and Windsurf. Developers do not need to leave their preferred IDE, because they connect to Salesforce through MCP Servers and ADLC Skills.
- ADLC (Agent Development Lifecycle) Skills are open-source skills that enable coding agents, such as Claude Code or Cursor, to build, test and observe Agentforce agents directly from any IDE.
- The three core ADLC skills are Develop (build Agentforce agents from any IDE), Test (validate agent behavior without leaving your tools) and Observe (monitor and optimize agent performance).
- No Salesforce login is required. Developers get enterprise safety and Salesforce frameworks built in without specialized platform expertise.

### 3. Agent concepts: deterministic, probabilistic, skills, A2A, orchestration

- Deterministic agents behave like a traditional workflow. They follow a defined, predictable path, and the same input always gives the same output (like a calculator: 2+2 is always 4).
- Probabilistic agents use AI reasoning to decide what to do. They handle ambiguity and variation, but outputs may differ by context (like a weather report: a 95% chance of rain).
- AIforce supports both. ADLC Skills help developers build agents that combine deterministic reliability with probabilistic flexibility.
- Skills are the specific tasks an agent is trained to perform, such as looking up orders, processing refunds, sending emails and pulling reports. They are like the tools on a Swiss Army knife, and the agent selects the right one for the job.
- A2A (agent to agent) is one agent handing work directly to another agent automatically, with no human intermediary. The result is a single seamless workflow.
- Orchestration coordinates multiple agents and systems to complete a complex task, like a conductor leading an orchestra. AIforce provides built-in cross-product orchestration across Service Cloud, Sales Cloud, Data 360 and external systems, without custom glue code.

### 4. The systems of the Agentic Enterprise

- AIforce is powered by the Salesforce Agentic Enterprise Architecture. Together its systems let data, logic and AI be decoupled from a traditional screen and deployed securely to any surface.
- System of Context is Data 360. It is the data foundation that makes agent actions reliable. With AIforce, unified data becomes trusted context for any agent or tool, not just those built inside Salesforce. It unifies structured and unstructured data without moving or duplicating it.
- System of Record is Customer 360. It holds the institutional knowledge of how a business runs: 27 years of proven workflows, approvals, rules and processes. With AIforce, this becomes trusted business logic available to any agent, not just Agentforce agents. Agents acting within it inherit that knowledge instead of starting from zero.
- System of Agency is Agentforce. This is where agents are built, deployed and governed at scale, combining AI reasoning with deterministic execution. With AIforce, governance becomes trusted execution that extends to any agent, whether built on Agentforce, a third-party platform or any model.
- System of Insight is Tableau. It turns data into governed understanding, with consistent metrics, definitions and measures for every human and agent. With AIforce, that understanding is accessible on any surface, not just inside a Tableau dashboard.
- System of Engagement is Slack. It is the conversational interface where people direct agents, review outputs and approve actions. With AIforce, it becomes a trusted human-in-the-loop on any surface (Slack, Teams, voice). It plays two roles: it holds the conversational record (context, history, intent) and it keeps humans in control by letting them approve agent actions and redirect work.

### 5. Resources

- Slack channel: #ask-headless-360.
- Documents: Headless Toolkit First Call Deck and Headless 360 Objection Handling & FAQ.
- Website: Agentforce Vibes IDE.
- The unit includes videos from Patrick Stokes on AIforce and headless architecture, and from David Balilies (Field CTO Platform) on 13 agentic terms.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless | Decoupling Salesforce backend intelligence (data, logic, APIs) from any fixed UI or screen, so it can be used from anywhere. |
| API | Application Programming Interface. It lets an app, agent or tool request data, trigger workflows or take action in Salesforce without the UI (like a waiter between you and the kitchen). |
| MCP (Model Context Protocol) | An open standard that lets any AI agent connect to and call Salesforce tools, like a universal plug. |
| Platform-Hosted MCP Server | A Salesforce-managed server that exposes Salesforce APIs, data and logic as tools for any AI agent. It needs no integration code, and trust controls are enforced on every call. |
| Salesforce CLI | A command-line developer tool for creating, deploying and managing Salesforce components without a browser. |
| IDE | Integrated Development Environment, such as Agentforce Vibes IDE, VS Code, Cursor or Windsurf, where developers write, test and deploy code. |
| ADLC Skills | Open-source skills (Develop, Test, Observe) that let coding agents build, test and observe Agentforce agents from any IDE. |
| Deterministic | Predictable behavior in which the same input always produces the same output, like a workflow or calculator. |
| Probabilistic | AI-reasoning-based behavior that handles ambiguity but may produce different outputs depending on context. |
| Skills | Specific tasks an agent is trained to perform, such as looking up orders or processing refunds. |
| A2A | Agent to agent. One agent hands work directly to another with no human intermediary. |
| Orchestration | Coordinating multiple agents and systems to complete a complex task in the right order and at the right time. |
| System of Context | Data 360, the unified data foundation that gives agents trusted context. |
| System of Record | Customer 360, the trusted business logic and institutional knowledge of how a business runs. |
| System of Agency | Agentforce, where agents are built, deployed and governed at scale. |
| System of Insight | Tableau, which provides governed understanding of what data means. |
| System of Engagement | Slack, the conversational interface for human-in-the-loop work and the conversational record. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define Headless in one sentence.
- [ ] I can explain APIs, MCP and platform-hosted MCP servers and why hosted servers cut integration time.
- [ ] I can describe the Salesforce CLI and IDEs and how developers use them with AIforce.
- [ ] I can name the three ADLC Skills (Develop, Test, Observe) and say that no Salesforce login is required.
- [ ] I can contrast deterministic and probabilistic agents with an example of each.
- [ ] I can define skills, A2A and orchestration.
- [ ] I can match each system to its product: Context (Data 360), Record (Customer 360), Agency (Agentforce), Insight (Tableau), Engagement (Slack).
- [ ] I can explain Slack's two roles in a headless architecture.
- [ ] I know where to find the resources: #ask-headless-360, the First Call Deck, the Objection Handling & FAQ and Agentforce Vibes IDE.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does Headless mean in the context of Salesforce?

- [ ] A. Building integrations without using APIs
- [ ] B. Running an AI model that does not require customer data
- [ ] C. Replacing the Salesforce Platform with third-party tools
- [x] **D. Decoupling backend intelligence from any fixed UI or screen** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Headless decouples Salesforce data, logic and APIs from any fixed UI so they can be used from anywhere. It still uses APIs, still uses customer data, and does not replace the platform.

### Question 2

What do ADLC (Agent Development Lifecycle) Skills enable developers to do?

- [ ] A. Allow business users to design custom mobile apps
- [ ] B. Require developers to log into Salesforce to write code
- [x] **C. Enable coding agents to build and test agents directly from an IDE** ✅
- [ ] D. Replace the need for the Salesforce Trust Layer

**Answer:** C

> [!TIP]
>
> **Why:** ADLC Skills let coding agents like Claude Code or Cursor develop, test and observe Agentforce agents from any IDE. No Salesforce login is required, and they do not replace trust controls.

### Question 3

Which are the three core ADLC Skills?

- [x] **A. Develop, Test, Observe** ✅
- [ ] B. Plan, Build, Deploy
- [ ] C. Query, Update, Delete
- [ ] D. Connect, Orchestrate, Report

**Answer:** A

> [!TIP]
>
> **Why:** ADLC has Develop, Test and Observe skills.

### Question 4

What is the key differentiator of Platform-Hosted MCP Servers?

- [ ] A. Customers must write custom integration code for each agent
- [x] **B. Salesforce runs the infrastructure and trust controls are enforced automatically on every call** ✅
- [ ] C. They only work with Agentforce agents
- [ ] D. They require a Salesforce UI session

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce manages the servers, so there is no integration code or server to stand up, and trust is enforced automatically. They work with any AI agent.

### Question 5

Which statement best describes a deterministic agent?

- [ ] A. It uses AI reasoning, and its outputs vary by context
- [x] **B. It follows a defined path, so the same input always gives the same output** ✅
- [ ] C. It hands work to another agent
- [ ] D. It monitors agent performance

**Answer:** B

> [!TIP]
>
> **Why:** Deterministic behavior is like a calculator or traditional workflow. The first option describes probabilistic behavior.

### Question 6

Which system is the System of Context in the Agentic Enterprise Architecture?

- [ ] A. Customer 360
- [ ] B. Tableau
- [x] **C. Data 360** ✅
- [ ] D. Slack

**Answer:** C

> [!TIP]
>
> **Why:** Data 360 is the System of Context. Customer 360 is Record, Tableau is Insight and Slack is Engagement.

### Question 7

Which system is the System of Agency, where agents are built, deployed and governed at scale?

- [x] **A. Agentforce** ✅
- [ ] B. Slack
- [ ] C. Tableau
- [ ] D. Customer 360

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce is the System of Agency, combining AI reasoning with deterministic execution.

### Question 8

What are the two structural roles Slack plays in a headless architecture?

- [x] **A. Holding the conversational record and keeping humans in control to approve and redirect agent actions** ✅
- [ ] B. Hosting MCP servers and running the CLI
- [ ] C. Storing 27 years of business logic and building dashboards
- [ ] D. Unifying data and orchestrating agents

**Answer:** A

> [!TIP]
>
> **Why:** Slack is where the conversational record lives and where humans approve agent actions and redirect work.

### Question 9

What does A2A describe?

- [x] **A. An agent handing off work directly to another agent without a human intermediary** ✅
- [ ] B. A human approving an agent action
- [ ] C. An API connecting two databases
- [ ] D. A developer deploying from the CLI

**Answer:** A

> [!TIP]
>
> **Why:** A2A means agent to agent, with automatic handoffs creating a seamless workflow.

### Question 10

Which of the following are IDEs mentioned as places developers can connect to Salesforce via MCP Servers and ADLC Skills? Select all that apply.

- [x] **A. Agentforce Vibes IDE** ✅
- [x] **B. VS Code** ✅
- [x] **C. Cursor** ✅
- [x] **D. Windsurf** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are named as examples of IDEs developers can keep using.

### Question 11

Which system represents 27 years of proven business logic (workflows, approvals, rules, processes)?

- [x] **A. System of Record (Customer 360)** ✅
- [ ] B. System of Insight (Tableau)
- [ ] C. System of Context (Data 360)
- [ ] D. System of Engagement (Slack)

**Answer:** A

> [!TIP]
>
> **Why:** Customer 360 is the System of Record, the institutional knowledge of how a business runs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, C, D |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn the Language of AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/learn-the-language-of-headless-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **1️⃣ Discover What Headless Means for Your Customers**](../01-discover-what-headless-means-for-your-customers/README.md) · [↪️ Next **3️⃣ Understand the Customer Challenges AIforce Addresses**](../03-understand-the-customer-challenges-aiforce-addresses/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
