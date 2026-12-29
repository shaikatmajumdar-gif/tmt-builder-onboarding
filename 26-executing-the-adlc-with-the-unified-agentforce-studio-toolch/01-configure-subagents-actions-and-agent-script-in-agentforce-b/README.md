# Configure Subagents, Actions, and Agent Script in Agentforce Builder

> [!NOTE]
>
> Section 1 of 3 · Module [Executing the ADLC with the Unified Agentforce Studio Toolchain](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain) · original page: [Configure Subagents, Actions, and Agent Script in Agentforce Builder](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain/configure-subagents-actions-and-agent-script-in-agentforce-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how an agent builder uses Agentforce Builder in the Agentforce Studio toolchain to turn a plan into a trustworthy agent. You learn four ideas: subagents (specialized areas of expertise), actions (powered by platform-hosted MCP servers), the Agentforce Experience Layer (AXL, which separates agent logic from UI), and Agent Script (the deterministic rails behind the deterministic sandwich architecture for high-stakes, regulated interactions). The unit takes about 5 minutes and ends by pointing you to the Testing Center, where you check that your Agent Script rails hold up.

---
---

[↩️ Back to **Executing the ADLC with the Unified Agentforce Studio Toolchain**](../README.md) · [↪️ Next **2️⃣ Use Testing Center for AI-Assisted Test Generation and Systematic Diagnosis**](../02-use-testing-center-for-ai-assisted-test-generation-and-syste/README.md)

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

### 1. Subagents: specialized expertise

- Instead of one giant, unmanageable agent, Agentforce Builder uses subagents to create specialized areas of expertise.
- Analogy: departments in a high-end hotel (concierge, valet, housekeeping). The concierge isn't trying to park cars.
- Each subagent has its own specific instructions and data access.
- The modular approach makes the system more scalable, easier to manage and more reliable for the customer.

### 2. Actions and platform-hosted MCP servers

- A subagent without actions is just a conversationalist who can't actually help.
- Actions are powered by platform-hosted MCP servers. These expose Salesforce APIs, data, and logic as tools any AI agent can call on day one, with no integration glue to write.
- Actions let the agent move from talking to doing, for example checking the status of a refund or updating a shipping address.
- Actions connect to your authoritative data, so the agent has the grounded truth before it speaks.

### 3. Agentforce Experience Layer (AXL)

- AXL is a UI service powered by Salesforce Multi-Framework. It separates an agent's functionality from its appearance.
- You define intent once and it renders natively everywhere users work, including Slack, Teams, mobile apps and voice systems.
- Instead of describing seat choices in text, the agent can render a visual seat map for direct selection. Other examples are rebooking workflows, data layouts and decision tiles.
- The experience stays consistent and keeps conversational context, even after a user interacts with a visual element.

### 4. Agent Script and the deterministic sandwich

- Agent Script is the standardized, open-sourced language used to build the deterministic sandwich architecture from The Distinct Phases and Roles of the ADLC.
- Use it when an interaction is too high-stakes to leave to a probabilistic model.
- Scripts make the agent follow a specific sequence of logic every single time. The analogy is hard-coded train rails: the train can't detour through a field.
- This control is vital in compliance-heavy industries such as banking and healthcare.
- Customers get the flexibility of AI with the certainty of traditional software.
- Next step: the Testing Center, which uses AI to find flaws in Agent Script rails.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Subagent | A specialized area of expertise within an agent, with its own instructions and data access. |
| Action | A capability that lets an agent do things (such as check refund status or update a shipping address) using authoritative data. |
| Platform-hosted MCP server | A server that exposes Salesforce APIs, data and logic as tools any AI agent can call on day one, with no integration glue. |
| Agentforce Experience Layer (AXL) | A UI service powered by Salesforce Multi-Framework that separates agent functionality from appearance, so you define intent once and render natively across surfaces. |
| Agent Script | The standardized, open-sourced language for deterministic, predictable agent logic, used to build the deterministic sandwich architecture. |
| Deterministic sandwich architecture | An architecture that wraps probabilistic AI behavior with deterministic logic, implemented with Agent Script. |
| Agentforce Builder | The tool in the Agentforce Studio toolchain where the agent builder brings the strategic plan to life. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why subagents beat one giant agent, using the hotel analogy.
- [ ] I can state that actions are powered by platform-hosted MCP servers exposing Salesforce APIs, data and logic as tools.
- [ ] I can explain that actions ground the agent in authoritative data.
- [ ] I can describe AXL as decoupling agent logic from UI, with intent defined once and rendered natively everywhere.
- [ ] I can name AXL surfaces: Slack, Teams, mobile apps and voice systems.
- [ ] I can explain when and why to use Agent Script (high-stakes, regulated interactions, deterministic sandwich).
- [ ] I know the Testing Center comes next to test Agent Script rails.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why does Agentforce Builder use a modular subagent architecture rather than a single large agent?

- [x] **A. Each subagent has its own specific instructions and data access, which improves accuracy, reduces hallucination, and makes the system more scalable and easier to manage.** ✅
- [ ] B. Modular subagents allow the LLM to be replaced with different models for each department without rebuilding the entire system.
- [ ] C. A single large agent requires too many API calls to external systems, increasing cost and latency for the end user.
- [ ] D. A single large agent cannot be deployed across multiple surfaces, while modular subagents render natively on Slack, Teams, and mobile.

**Answer:** A

> [!TIP]
>
> **Why:** Subagents each have their own instructions and data access, like hotel departments, which makes the system more scalable, manageable and reliable. The other options claim things the unit doesn't say. Swapping LLMs, API call cost and multi-surface rendering aren't the reason for subagents. Multi-surface rendering is AXL's job.

### Question 2

Why would an agent builder choose to use Agent Script for a customer interaction in a regulated industry like banking?

- [ ] A. Agent Script allows the LLM to be more conversational and creative, improving customer satisfaction scores in compliance-sensitive contexts.
- [x] **B. Agent Script implements hard-coded logic rails that ensure the agent follows a specific, predictable sequence every time, providing the certainty required for compliance-heavy processes.** ✅
- [ ] C. Agent Script reduces the number of subagents required for complex workflows, lowering the overall cost of the deployment.
- [ ] D. Agent Script gives the agent access to external audit databases so it can verify its own responses against regulatory standards in real time.

**Answer:** B

> [!TIP]
>
> **Why:** Agent Script gives deterministic, rail-like logic that runs the same sequence every time, which compliance-heavy industries need. It doesn't aim to make the LLM more creative, reduce subagents, or connect to audit databases.

### Question 3

What do platform-hosted MCP servers provide to agent actions?

- [x] **A. Salesforce APIs, data, and logic exposed as tools any AI agent can call on day one** ✅
- [ ] B. A visual seat map renderer for Slack and Teams
- [ ] C. A deterministic scripting language for compliance
- [ ] D. A way to replace subagents with one large agent

**Answer:** A

> [!TIP]
>
> **Why:** Actions are powered by platform-hosted MCP servers, which expose Salesforce APIs, data and logic as tools with no integration glue. Rendering is AXL and deterministic logic is Agent Script.

### Question 4

What does the Agentforce Experience Layer (AXL) do?

- [x] **A. It separates an agent's functionality from its appearance so intent is defined once and rendered natively across surfaces** ✅
- [ ] B. It enforces a fixed sequence of logic in every conversation
- [ ] C. It hosts MCP servers that expose Salesforce APIs
- [ ] D. It splits an agent into specialized departments

**Answer:** A

> [!TIP]
>
> **Why:** AXL is a UI service powered by Salesforce Multi-Framework that decouples agent logic from UI. Fixed sequences are Agent Script, MCP servers power actions, and departments are subagents.

### Question 5

Which are surfaces where an experience built once with AXL can render?

- [x] **A. Slack** ✅
- [x] **B. Teams** ✅
- [x] **C. Mobile apps** ✅
- [x] **D. Voice systems** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit says you build once and it renders everywhere your people work, from Slack and Teams to mobile apps and voice systems.

### Question 6

What is the hotel analogy for subagents meant to show?

- [x] **A. Each subagent handles its own specialty, like a concierge, valet or housekeeping, and doesn't take on others' tasks** ✅
- [ ] B. All subagents share identical instructions
- [ ] C. Subagents must run in a fixed order
- [ ] D. Subagents replace actions

**Answer:** A

> [!TIP]
>
> **Why:** Each subagent has its own instructions and data access, so the concierge isn't trying to park cars.

### Question 7

A subagent has instructions but no actions. What is the best description of it?

- [x] **A. A conversationalist who can't actually help by doing things** ✅
- [ ] B. A fully deterministic agent
- [ ] C. An agent that renders visual components
- [ ] D. An agent that can call any Salesforce API

**Answer:** A

> [!TIP]
>
> **Why:** Actions let the agent move from talking to doing, such as checking refund status. Without them the subagent can only converse.

### Question 8

Which statements about Agent Script are true?

- [x] **A. It is the standardized, open-sourced language used to build the deterministic sandwich architecture** ✅
- [x] **B. It ensures the agent follows a specific sequence of logic every time** ✅
- [ ] C. It is meant for low-stakes interactions where unpredictability is preferred
- [x] **D. It is likened to hard-coded rails of a train system** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Agent Script is for high-stakes interactions that are too risky for a probabilistic model. It provides train-like rails, so the claim about preferring unpredictability is wrong.

### Question 9

What is the next step after building with Agent Script, according to the unit?

- [x] **A. Use the Testing Center, where AI helps find flaws in the agent** ✅
- [ ] B. Rewrite the agent as one large subagent
- [ ] C. Remove all actions
- [ ] D. Publish to Slack without testing

**Answer:** A

> [!TIP]
>
> **Why:** The unit closes by asking how you know the rails will hold up and points to the Testing Center.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A, B, C, D |
| 6 | A |
| 7 | A |
| 8 | A, B, D |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure Subagents, Actions, and Agent Script in Agentforce Builder](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain/configure-subagents-actions-and-agent-script-in-agentforce-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Executing the ADLC with the Unified Agentforce Studio Toolchain**](../README.md) · [↪️ Next **2️⃣ Use Testing Center for AI-Assisted Test Generation and Systematic Diagnosis**](../02-use-testing-center-for-ai-assisted-test-generation-and-syste/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
