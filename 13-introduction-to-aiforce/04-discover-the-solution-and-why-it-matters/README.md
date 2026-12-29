# Discover the Solution and Why It Matters

> [!NOTE]
>
> Section 4 of 5 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360) · original page: [Discover the Solution and Why It Matters](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/discover-the-solution-and-why-it-matters)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what AIforce is and why it matters when you talk to customers and partners. AIforce is not a new product. It is an architectural shift that opens the Salesforce platform to any agent, any IDE and any surface. Competitors offer a DIY kit or proprietary gateway. Salesforce offers a managed service built on an open standard, with the Salesforce Trust Layer enforcing security on every action. The unit covers three core capabilities, how coding agents like Claude Code fit in, the agent development lifecycle (ADLC), value by persona, cross-cloud MCPs, the impact on data infrastructure (Data 360) and apps, what is GA versus coming, and how to handle common objections. Use the tables and lists below for quick revision.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **3️⃣ Understand the Customer Challenges AIforce Addresses**](../03-understand-the-customer-challenges-aiforce-addresses/README.md) · [↪️ Next **5️⃣ Navigate AIforce Pricing Conversations**](../05-navigate-aiforce-pricing-conversations/README.md)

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

### 1. The differentiator: managed service vs DIY kit

- AIforce is not a new product. It is a fundamental architectural shift that opens the Salesforce platform to any agent, any IDE and any surface.
- Competitors often hand customers a DIY kit or proprietary gateway, so customers must build and maintain the integrations between their agents and business data.
- Salesforce provides a managed service built on the open standard. The Salesforce Trust Layer automatically enforces security on every single action.

### 2. Three things you need to know

- Build with any coding agent or IDE. Backed by the Trust Layer, there are 60+ MCP tools and 30+ preconfigured ADLC skills, all GA now.
- Build with any UI framework. Salesforce Multi-Framework lets teams build agents and apps with industry-standard frameworks like React inside a secure, governed environment.
- Deploy on any surface. The Headless Experience Layer (HXL) separates logic and data from the screen. Customers define intent once and render it natively everywhere users work.
- Example: the travel platform Engine builds its rebooking logic once. The same agent surfaces natively in Slack for internal support teams and as a high-fidelity web component for travelers, with no rewriting per channel.

### 3. How coding agents like Claude Code fit in

- Native integration via MCP and skills: platform-hosted MCP servers and open-source ADLC skills make Salesforce legible to external tools, so Claude Code can connect natively to Salesforce APIs, data and logic.
- Building without leaving the IDE: developers can autonomously build, test and observe Agentforce agents from their preferred environment without logging into Salesforce.
- Inheriting enterprise trust: every action is governed by the Trust Layer. Metadata-based access controls such as field-level security (FLS) and sharing rules are strictly enforced.
- Handling the DIY objection: if developers want to Claude code their own agents instead of using Agentforce, they do not have to choose. Point them to Agentforce Labs and the open-source skills for enterprise safety, best practices and full lifecycle management out of the box.
- Model-agnostic: through the LLM Gateway, customers can connect to third-party models like Anthropic's Claude, Google's Gemini or OpenAI's GPT-5 without model lock-in. Agentforce Vibes 2.0 uses Claude Sonnet 4.5 as its default model.

### 4. The agent development lifecycle

- AIforce supports the full lifecycle end-to-end: design, build, test and evaluate, deploy, observe.
- Design: define agent behavior, topics and guardrails in natural language.
- Build: use ADLC skills and MCP servers from any IDE (Vibes, Claude Code, Cursor and others).
- Test and Evaluate: validate behavior using pre-built test skills.
- Deploy: push to any surface (Slack, Teams, mobile, custom portal) in one click via HXL.
- Observe: monitor performance, audit decisions and optimize continuously.
- Agentforce Labs is a live, experimental environment with no setup, no gating and no waiting, where developers can start building headless agents right away.

### 5. Value by persona

- Developers: ship in days. Pre-built agentic skills let them focus on behavior, not infrastructure.
- Architects: orchestrate easily. API and MCP servers turn Salesforce into an engine that plugs into any tool or IDE.
- Admins: configure with context. Metadata grounding understands the business automatically, with no code.
- Business stakeholders: manage risk and governance. Agent Fabric is the control plane to manage and audit agents across multi-vendor environments.
- New end users: frontline and field workers who have never logged into Salesforce can use workflows natively in Slack, Microsoft Teams or LLMs like ChatGPT.
- Current end users: AIforce is additive in Lightning. Slack and conversational interfaces complement the UI rather than replace it. Position the change as an expansion that needs proactive training and support.
- Partners: build higher-value, more comprehensive solutions and accelerate deal velocity with faster, smoother implementations.

### 6. Cross-cloud MCPs

- Tableau MCP: exposes Tableau's governed knowledge engine to any agent for trusted analytics.
- Informatica MCP: exposes data management capabilities as AI tools and reusable services, grounding human and agentic workflows in clean, governed data.
- Data 360 MCP: gives agents real-time trusted context, extends Salesforce data governance, provides a unified customer profile, and lets agents monitor events and segment customers.
- MuleSoft MCP: access MuleSoft capabilities to build, deploy, manage and govern integrations, agents, APIs and MCPs.
- Slack MCP: agents securely access and interact with Slack data (messages, channels, Canvases) to answer questions and take actions.
- Commerce Cloud MCPs: 60+ pre-built commerce MCP tools let agents access product catalogs, generate localized pricing, manage inventory and execute secure cart checkouts on any surface.

### 7. What it means for data infrastructure

- Pointing an AI model at raw database tables creates inconsistent processes, lets the AI make judgment calls that business rules should make, and loses governance. Nobody knows which version of a process is real.
- The right approach is to keep business logic inside the Salesforce domain, with Data 360 as the unlock: a harmonized, governed, real-time layer that unifies customer data into a single trusted profile.
- Unify: Identity Resolution, Zero Copy federation, 270+ connectors, structured and unstructured data, without moving data.
- Activate in real time: Data 360 monitors events and fires triggers automatically, with context delivered in under 3 minutes.
- Govern and ground AI: policy-based governance, automated tagging, dynamic masking and agentic grounding.

### 8. What it means for apps

- AIforce is an 'and', not an 'or'. The standard Salesforce UI is not going away, and Lightning Experience customers can keep using it as-is.
- AIforce breaks apps out of the browser into Slack, WhatsApp, voice and AI tools through a seamless experience layer.
- Developers can keep building with Lightning Web Components (LWCs) or use React via Salesforce Multi-Framework, including new React components in existing Lightning App Builder pages.
- When agents access Salesforce headlessly, they still rely on the identity, access, security, data, governance and workflows established by the core apps.

### 9. What's available now and what's coming

- GA now: 60+ MCP tools, 30+ ADLC Skills (hosted MCP servers), Agentforce Labs, Code Analyzer, Natural Language DevOps, DevOps Center MCP, Agentforce for Scale, Agentforce Vibes, Multi-Framework React, Tableau MCP, Informatica MCP, MuleSoft MCP.
- Data 360 MCP Server: Developer Preview is live.
- Data 360 Skills Library: coming soon.
- Salesforce DX MCP: Beta now.

### 10. Handling common objections

- 'If Salesforce is headless, why do I need Agentforce?' AIforce opens the platform. Agentforce makes it enterprise-ready. Without it, customers start at phase zero, building governance, permissions, human handoffs and lifecycle management from scratch.
- 'Can't I just use my data warehouse?' The DIY/Reverse ETL model gives agents 4-24 hour old data, while Data 360 delivers context in under 3 minutes. Each new warehouse use case needs a 4-6 month pipeline build, while Data 360 use cases activate in days. The warehouse is the system of insight and Data 360 is the system of activation.
- Cloud licenses: Service Cloud has built-in entitlement logic such as SLA timers and milestone tracking. Health Cloud unlocks patient data models (such as HL7/FHIR alignment) and compliance guardrails. Revenue Cloud provides CPQ logic for nested product bundles and discount approvals.
- 'Does this lock me into a specific AI model?' No. AIforce is model-agnostic through the LLM Gateway (Claude, Gemini, GPT-5), with data protected in the Trust Layer.
- 'How do we manage multiple third-party agents?' Position Agent Fabric as the enterprise control plane, a router and governor that lets third-party agents (for example a Python agent on AWS) share a unified security context with Salesforce agents.
- Next step in the badge: handling pricing conversations.

### 11. Resources

- Slack channel: #ask-headless-toolkit.
- Documents: Headless Toolkit First Call Deck, Headless 360 Objection Handling & FAQ, and the Agent Fabric Pitch Deck (May 2026).
- Website: Agentforce Labs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AIforce | An architectural shift, not a new product, that opens the Salesforce platform to any agent, any IDE and any surface. |
| Salesforce Trust Layer | The layer that automatically enforces security on every action, including FLS and sharing rules, and keeps data protected when using third-party models. |
| MCP (Model Context Protocol) | The open standard through which agents connect to tools and data. Salesforce offers 60+ MCP tools and platform-hosted MCP servers. |
| ADLC skills | Preconfigured, open-source skills (30+ GA) that support the agent development lifecycle from any IDE. |
| ADLC | Agent development lifecycle: design, build, test and evaluate, deploy, observe. |
| Headless Experience Layer (HXL) | Layer that separates logic and data from the screen so intent is defined once and rendered natively on any surface. |
| Salesforce Multi-Framework | Capability to build agents and apps with industry-standard frameworks such as React in a governed environment. |
| Agentforce Labs | A live, experimental environment with no setup or gating where developers can start building headless agents. |
| LLM Gateway | Secure connection to third-party models (Claude, Gemini, GPT-5) that avoids model lock-in. |
| Agent Fabric | Enterprise control plane that routes, governs and audits multiple agents, including third-party ones, under a unified security context. |
| Data 360 | Harmonized, governed, real-time layer that unifies customer data into a single trusted profile and is the system of activation. |
| Metadata grounding | Capability that lets agents understand the business automatically, so admins configure without code. |
| Agentforce Vibes | Coding environment (GA). Vibes 2.0 uses Claude Sonnet 4.5 as its default model. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that AIforce is an architectural shift, not a new product.
- [ ] I can contrast a managed service on the open standard with a competitor's DIY kit.
- [ ] I can name the three core capabilities: any coding agent/IDE, any UI framework, any surface.
- [ ] I can list the five ADLC phases and describe Agentforce Labs.
- [ ] I can state the value for developers, architects, admins, stakeholders, end users and partners.
- [ ] I can describe each cross-cloud MCP (Tableau, Informatica, Data 360, MuleSoft, Slack, Commerce Cloud).
- [ ] I can explain the three ways Data 360 powers agents, and the under-3-minutes vs 4-24 hours comparison.
- [ ] I know which capabilities are GA, Developer Preview, Beta or coming soon.
- [ ] I can answer the objections on Agentforce, data warehouses, cloud licenses, model lock-in and multiple agents.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do Admins benefit from AIforce?

- [x] **A. They can configure agents using metadata grounding without writing any code.** ✅
- [ ] B. They can write custom code using React.
- [ ] C. They can test external APIs in the CLI.
- [ ] D. They can orchestrate infrastructure directly.

**Answer:** A

> [!TIP]
>
> **Why:** For admins the value is 'configure with context': metadata grounding understands the business automatically with no code. React coding, CLI testing and infrastructure orchestration are developer or architect concerns.

### Question 2

What does the MuleSoft MCP allow customers to do?

- [ ] A. Build custom AI models from scratch.
- [x] **B. Access MuleSoft capabilities to build, deploy, and manage integrations, APIs, and MCPs.** ✅
- [ ] C. Bypass the Salesforce Trust Layer.
- [ ] D. Write custom code in React.

**Answer:** B

> [!TIP]
>
> **Why:** The MuleSoft MCP gives access to MuleSoft capabilities to build, deploy, manage and govern integrations, agents, APIs and MCPs. It does not build models, bypass the Trust Layer or relate to React.

### Question 3

Which best describes the Salesforce differentiator versus competitors?

- [ ] A. A DIY kit customers assemble themselves
- [ ] B. A proprietary gateway tied to one model
- [x] **C. A managed service built on the open standard with the Trust Layer enforcing security on every action** ✅
- [ ] D. A replacement of Lightning Experience

**Answer:** C

> [!TIP]
>
> **Why:** Competitors give DIY kits or proprietary gateways. Salesforce offers a managed service on the open standard with automatic Trust Layer enforcement.

### Question 4

Which are the three core capabilities to focus on when explaining AIforce?

- [x] **A. Build with any coding agent or IDE** ✅
- [x] **B. Build with any UI framework** ✅
- [x] **C. Deploy on any surface** ✅
- [ ] D. Store data in any warehouse

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three capabilities are any coding agent/IDE, any UI framework (Multi-Framework) and any surface (HXL). Warehouse storage is not one of them.

### Question 5

When Claude Code connects to Salesforce via MCP servers, what governs its actions?

- [ ] A. Nothing, since it is external
- [x] **B. The Salesforce Trust Layer, with FLS and sharing rules enforced** ✅
- [ ] C. Only the developer's local IDE settings
- [ ] D. Only Agent Fabric

**Answer:** B

> [!TIP]
>
> **Why:** Every action is automatically governed by the Trust Layer, and metadata-based access controls such as FLS and sharing rules are strictly enforced.

### Question 6

What is the role of the Headless Experience Layer (HXL)?

- [ ] A. It stores unified customer profiles
- [x] **B. It separates logic and data from the screen so intent is defined once and rendered natively on any surface** ✅
- [ ] C. It routes third-party agents
- [ ] D. It provides the default LLM

**Answer:** B

> [!TIP]
>
> **Why:** HXL lets businesses define intent once and render it everywhere, as in the Engine rebooking example in Slack and as a web component.

### Question 7

A customer says their warehouse with Reverse ETL can do the same job. What is the best response?

- [ ] A. Warehouses cannot be used for AI at all
- [x] **B. Reverse ETL gives agents 4-24 hour old data and each new use case needs a 4-6 month pipeline, while Data 360 delivers context in under 3 minutes and activates new use cases in days** ✅
- [ ] C. Data 360 requires moving all data into Salesforce
- [ ] D. Warehouses are faster but less governed

**Answer:** B

> [!TIP]
>
> **Why:** The warehouse is the system of insight and Data 360 is the system of activation. The warehouse can technically be used, but the data is stale and pipelines are slow to build.

### Question 8

Which statement about model lock-in is correct?

- [ ] A. AIforce only works with Salesforce-built models
- [x] **B. Through the LLM Gateway customers can connect to Claude, Gemini or GPT-5 while data stays protected by the Trust Layer** ✅
- [ ] C. Customers must pick one model at purchase
- [ ] D. Third-party models bypass the Trust Layer

**Answer:** B

> [!TIP]
>
> **Why:** AIforce is model-agnostic, so there is no model lock-in, and data remains protected within the Trust Layer.

### Question 9

Which tool is positioned as the enterprise control plane for managing multiple third-party agents, such as a Python agent built on AWS?

- [ ] A. Code Analyzer
- [x] **B. Agent Fabric** ✅
- [ ] C. Agentforce Labs
- [ ] D. Informatica MCP

**Answer:** B

> [!TIP]
>
> **Why:** Agent Fabric acts as a router and governor so third-party agents share a unified security context with Salesforce agents.

### Question 10

Which capability is NOT yet generally available according to the availability table?

- [ ] A. Tableau MCP
- [ ] B. Multi-Framework React
- [x] **C. Data 360 Skills Library** ✅
- [ ] D. DevOps Center MCP

**Answer:** C

> [!TIP]
>
> **Why:** The Data 360 Skills Library is coming soon. The others are GA now. Also note that the Data 360 MCP Server is in Developer Preview and Salesforce DX MCP is in Beta.

### Question 11

What does 'AIforce is an and, not an or' mean for existing apps?

- [ ] A. Customers must migrate off Lightning
- [x] **B. Lightning Experience stays as-is, and AIforce extends apps to Slack, voice, WhatsApp and AI tools** ✅
- [ ] C. Only React is supported going forward
- [ ] D. LWCs are deprecated

**Answer:** B

> [!TIP]
>
> **Why:** The standard UI is not going away. Developers can keep using LWCs or use React, and AIforce is additive. Headless access still relies on the existing identity, security and governance of core apps.

### Question 12

Which cloud-specific logic is correctly matched?

- [x] **A. Service Cloud: SLA timers and milestone tracking** ✅
- [ ] B. Health Cloud: CPQ nested bundles
- [ ] C. Revenue Cloud: HL7/FHIR patient data models
- [ ] D. Service Cloud: discount approvals

**Answer:** A

> [!TIP]
>
> **Why:** Service Cloud has entitlement logic such as SLA timers and milestones. Health Cloud has HL7/FHIR-aligned models and compliance guardrails. Revenue Cloud has CPQ logic for bundles and discount approvals.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | C |
| 11 | B |
| 12 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover the Solution and Why It Matters](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/discover-the-solution-and-why-it-matters)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **3️⃣ Understand the Customer Challenges AIforce Addresses**](../03-understand-the-customer-challenges-aiforce-addresses/README.md) · [↪️ Next **5️⃣ Navigate AIforce Pricing Conversations**](../05-navigate-aiforce-pricing-conversations/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
