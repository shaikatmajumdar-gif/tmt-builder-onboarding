# Get Started with Agentforce 360 Architecture

> [!NOTE]
>
> Section 1 of 4 · Module [Analyze Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture) · original page: [Get Started with Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/get-started-with-agentforce-360-architecture)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce 360 works under the hood, so you can move from the value pitch (the why) to the technical conversation (the how). It covers the five attributes of an agent, the tech stack (conversational AI, LLMs, RAG and the Agentforce Reasoning Engine), the iceberg effect that explains why DIY AI projects fail, and the action loop an agent runs on every request. It also touches on implementation pathways (employee-facing vs customer-facing agents), the security-first approach, and the Salesforce advantage of being pre-wired into the ecosystem. Learning objectives: describe the key components and architecture of Agentforce, explain how it works and its core functions, capture and analyze customer requirements through technical discovery, and map customer needs to Agentforce technical capabilities.

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [↪️ Next **2️⃣ Explore Key Components of Agentforce 360**](../02-explore-key-components-of-agentforce-360/README.md)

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

### 1. Why architecture matters

- Level 1 (Learn How to Sell Agentforce 360) is the why: value proposition, ROI, objection handling. Level 2 (this unit) is the how: architecture.
- Technical buyers need to understand the five attributes, the reasoning engine, and the cross-cloud dependencies that make Agentforce enterprise-ready.
- Strategic advantages to position: seamless integration across platforms (CRM, Slack, Tableau, partners); actionable intelligence (agents act using existing workflows, code and APIs); data-driven precision (connect agents to any enterprise data without training AI models); reliable and accurate outcomes (powered by the Reasoning Engine, grounded in trusted data and logical reasoning).
- Agentforce is described as a digital teammate: software that can reason and act, not just generate text.

### 2. 5 attributes of an agent

- Role: what is the agent responsible for?
- Data: what does it know?
- Actions: what can it do?
- Guardrails: how does it stay safe and trusted?
- Channels: where does it work?

### 3. Tech stack under the hood

- Conversational AI: understands plain English; no coding required to tell it what to do.
- Large Language Models (LLMs): the engine that generates human-like responses and handles diverse tasks flexibly.
- Retrieval augmented generation (RAG): pulls relevant, trusted information from your proprietary data (structured and unstructured) to ensure accuracy.
- Agentforce Reasoning Engine: the brain. It classifies intent, plans steps, chooses actions, and improves over time.

### 4. Strategic edge: the iceberg effect

- Most companies obsess over the LLM, which is only the visible tip of the iceberg.
- The real power is hidden beneath the surface: data unification, security, governance, and execution architecture.
- DIY AI projects have a reported 95% failure rate because they lack the complete platform foundation Salesforce provides out of the box.

### 5. Action loop: how it thinks

- Listen: conversational AI interprets the request.
- Reason: with Agent Script, agents can execute a deliberate, rule-based first step upfront, configured by the builder and not improvised by the LLM. This enhances the Reasoning Engine and doesn't bypass it. The ReAct loop (Reason, Act, Observe) remains the engine behind every action that follows.
- Plan: the system maps the best sequence of actions.
- Act: automation executes the plan across connected systems.
- Respond: the agent provides intelligent feedback.
- Learn: the system captures insights that can be analyzed to make improvements.

### 6. Implementation, security and Salesforce advantage

- Employee-facing agents: internal workforce automation, productivity tools, process automation and internal knowledge management.
- Customer-facing agents: service automation, customer engagement and public-facing interactions. Salesforce provides dedicated guides for each path.
- Security-first approach: the security best practices guide covers data access controls, prompt injection prevention and compliance frameworks.
- Unlike standalone AI tools that sit on an island, Agentforce is pre-wired into the Salesforce ecosystem, accessing data and triggering workflows without complex custom coding.
- Further resources: Agentforce Builder and Agent Script 201 slides, Road to Dreamforce Episode 7 video, ProServ Agentforce Readiness Guide, Agentforce Library.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | Salesforce's digital teammate platform: software that can reason and act, not just generate text. |
| Role | Agent attribute describing what the agent is responsible for. |
| Guardrails | Agent attribute describing how the agent stays safe and trusted. |
| Channels | Agent attribute describing where the agent works. |
| LLM | Large language model; generates human-like responses and handles diverse tasks flexibly. |
| RAG | Retrieval augmented generation; pulls relevant, trusted structured and unstructured proprietary data to ground responses. |
| Agentforce Reasoning Engine | The brain of Agentforce; classifies intent, plans steps, chooses actions and improves over time. |
| Agent Script | Lets builders configure a deliberate, rule-based first step that runs upfront rather than being improvised by the LLM; it enhances the Reasoning Engine. |
| ReAct loop | Reason, Act, Observe; the engine behind every action following the Agent Script step. |
| Iceberg effect | The idea that the LLM is only the visible tip; the real value lies in data unification, security, governance and execution architecture. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the five attributes of an agent: Role, Data, Actions, Guardrails, Channels.
- [ ] I can describe the four tech stack components: Conversational AI, LLMs, RAG and the Reasoning Engine.
- [ ] I can explain the iceberg effect and the reported 95% DIY AI failure rate.
- [ ] I can list the action loop in order: Listen, Reason, Plan, Act, Respond, Learn.
- [ ] I can explain how Agent Script relates to the Reasoning Engine and the ReAct loop.
- [ ] I can distinguish employee-facing from customer-facing implementation pathways.
- [ ] I can name the security topics: data access controls, prompt injection prevention and compliance frameworks.
- [ ] I can explain the Salesforce advantage of being pre-wired into the ecosystem.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What represents the majority of value in an agentic AI system?

- [ ] A. The large language model selection
- [ ] B. The user interface and prompt design
- [x] **C. The platform foundation—data unification, security, governance, and execution architecture** ✅
- [ ] D. The number of AI models deployed

**Answer:** C

> [!TIP]
>
> **Why:** The iceberg effect: the LLM is only the visible tip. The real power is the platform foundation beneath it: data unification, security, governance and execution architecture. The other options focus on visible or superficial elements.

### Question 2

Which are the five attributes of an agent?

- [x] **A. Role, Data, Actions, Guardrails, Channels** ✅
- [ ] B. Role, Prompts, Models, Reports, Channels
- [ ] C. Data, Actions, Dashboards, Guardrails, Licenses
- [ ] D. Role, Data, Triggers, Flows, Channels

**Answer:** A

> [!TIP]
>
> **Why:** An agent needs a Role (responsibility), Data (what it knows), Actions (what it can do), Guardrails (safety and trust) and Channels (where it works).

### Question 3

Which attribute answers the question 'How does it stay safe and trusted?'

- [ ] A. Role
- [ ] B. Data
- [x] **C. Guardrails** ✅
- [ ] D. Channels

**Answer:** C

> [!TIP]
>
> **Why:** Guardrails keep the agent safe and trusted. Role is responsibility, Data is knowledge, Channels is where it works.

### Question 4

What does RAG do in the Agentforce tech stack?

- [x] **A. Pulls relevant, trusted information from proprietary structured and unstructured data to ensure accuracy** ✅
- [ ] B. Generates human-like responses on its own
- [ ] C. Classifies intent and plans steps
- [ ] D. Translates plain English into code for the user

**Answer:** A

> [!TIP]
>
> **Why:** Retrieval augmented generation grounds responses in your trusted data. Generating text is the LLM's job, and intent classification and planning belong to the Reasoning Engine.

### Question 5

Which component is described as the 'brain' that classifies intent, plans steps, chooses actions and improves over time?

- [ ] A. Conversational AI
- [x] **B. Agentforce Reasoning Engine** ✅
- [ ] C. RAG
- [ ] D. The LLM

**Answer:** B

> [!TIP]
>
> **Why:** The Agentforce Reasoning Engine is the brain. Conversational AI understands plain English, RAG retrieves data and the LLM generates responses.

### Question 6

What is the order of the Agentforce action loop?

- [x] **A. Listen, Reason, Plan, Act, Respond, Learn** ✅
- [ ] B. Plan, Listen, Act, Reason, Learn, Respond
- [ ] C. Listen, Plan, Reason, Respond, Act, Learn
- [ ] D. Reason, Listen, Act, Plan, Respond, Learn

**Answer:** A

> [!TIP]
>
> **Why:** The loop is Listen, Reason, Plan, Act, Respond, Learn.

### Question 7

How does Agent Script relate to the Agentforce Reasoning Engine?

- [ ] A. It replaces and bypasses the Reasoning Engine
- [x] **B. It enables a deliberate, rule-based first step configured by the builder and enhances the Reasoning Engine** ✅
- [ ] C. It is only used to train the LLM
- [ ] D. It removes the need for the ReAct loop

**Answer:** B

> [!TIP]
>
> **Why:** Agent Script lets builders configure a rule-based first step rather than leaving it to the LLM. It enhances but doesn't bypass the Reasoning Engine, and the ReAct loop (Reason, Act, Observe) remains behind every action that follows.

### Question 8

Which statements about the iceberg effect and DIY AI are correct? (Select all that apply.)

- [x] **A. The LLM is the visible tip of the iceberg** ✅
- [x] **B. Hidden beneath are data unification, security, governance and execution architecture** ✅
- [x] **C. DIY AI projects have a reported 95% failure rate because they lack the full platform foundation** ✅
- [ ] D. Choosing the biggest LLM guarantees success

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three statements come directly from the unit. The last is wrong because the LLM alone isn't what drives value.

### Question 9

Which topics does the security best practices guide cover?

- [x] **A. Data access controls, prompt injection prevention and compliance frameworks** ✅
- [ ] B. Pricing and licensing only
- [ ] C. UI color themes
- [ ] D. Logo design

**Answer:** A

> [!TIP]
>
> **Why:** The security-first approach covers data access controls, prompt injection prevention and compliance frameworks.

### Question 10

Why is Agentforce described as different from standalone AI tools?

- [x] **A. It is pre-wired into the Salesforce ecosystem and speaks CRM fluently, accessing data and triggering workflows without complex custom coding** ✅
- [ ] B. It requires custom coding for every integration
- [ ] C. It runs only on the LLM with no data grounding
- [ ] D. It sits on an island for security

**Answer:** A

> [!TIP]
>
> **Why:** Standalone AI tools sit on an island; Agentforce is pre-wired into Salesforce, so it can access data and trigger workflows without complex custom code.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A, B, C |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/get-started-with-agentforce-360-architecture)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [↪️ Next **2️⃣ Explore Key Components of Agentforce 360**](../02-explore-key-components-of-agentforce-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
