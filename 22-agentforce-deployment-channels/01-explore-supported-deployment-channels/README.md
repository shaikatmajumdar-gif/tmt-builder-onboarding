# Explore Supported Deployment Channels

> [!NOTE]
>
> Section 1 of 4 · Module [Agentforce Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels) · original page: [Explore Supported Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/explore-supported-deployment-channels)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains where Agentforce agents can be deployed and why one agent can serve many surfaces without being rebuilt. The key idea is the Headless Experience Layer (HXL), which separates the agent's business logic from the user interface. The unit covers the supported channel categories (Internal and CRM, Digital Messaging, Voice, External AI, and Custom Connections). It also covers how custom connections use the Agent API to reach proprietary web clients. Finally, it covers the governance benefits of being anchored in the Salesforce Platform: inherited permissions, Einstein Trust Layer protections, and context-preserving handoffs. The unit is written from a seller's point of view, so it includes talking points for technical buyers.

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [↪️ Next **2️⃣ Connect Agents to Lightning Experience and Email**](../02-connect-agents-to-lightning-experience-and-email/README.md)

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

### 1. Why deployment channels matter

- Most companies focus on the LLM, which is the visible part of the AI iceberg. The real power is underneath: data unification, security, governance, and execution architecture. The unit says this is why DIY AI projects have a 95% failure rate.
- Deployment channels help customers move to the agentic enterprise using the Salesforce Agentic Enterprise Architecture.
- That architecture has four systems: System of Context (Data 360), System of Work (Customer 360), System of Agency (Agentforce), and System of Engagement (Slack).
- The goal is agents that work with humans across any surface, with no browser required.

### 2. Headless Experience Layer (HXL)

- HXL is the orchestration platform and central control plane. Customers manage agent logic once and get a native feel on every surface.
- It is a core pillar of Agentforce 360 and acts as a translation layer that renders rich, native interactions across surfaces.
- Instead of rebuilding logic per channel, everything is exposed as an API, MCP tool, or CLI command, so agents can orchestrate business logic natively.
- Portability: the agent's UI becomes fully portable and flexible, whether it appears on a mobile screen or as a structured voice response.
- Consistency: without HXL, businesses must rebuild the agent for every channel. That leads to inconsistent responses and heavy maintenance overhead.
- If a customer's agents interact with users across more than one surface (for example CRM plus other channels, or a customer portal plus WhatsApp), HXL is a requirement, not an option.

### 3. The omni-channel lineup

- Agentforce is positioned as the only platform that lets you deploy on any surface. This includes third-party enterprise apps like SAP, Oracle, and Workday, and consumer AI interfaces like ChatGPT, Gemini, and Claude.
- Decoupling business logic from the UI makes intelligence portable across the ecosystem instead of trapped in a single app.
- Internal and CRM: Lightning Experience, Microsoft Teams, and employee surfaces such as the Salesforce Mobile App and Field Service Mobile App.
- Digital Messaging: WhatsApp, SMS, Facebook Messenger, Apple Messaging, LINE, and Enhanced Chat.
- Voice: traditional phone (PSTN), SIP, WebRTC, and Dynamic Voice Routing (API-based, EMEA/ANZ GA June 2026).
- External AI: structured responses for external clients like ChatGPT.
- Custom Connections: secure, metadata-based connections to unique business web clients via the Agent API, enabling native UI components (carousels, cards, forms, and pickers).

### 4. Custom connections

- A custom connection is a secure, metadata-based configuration that links an external web client to an Agentforce agent through the Agent API.
- You define a metadata-based connection that tells the agent which structured response formats the client supports.
- The agent returns JSON that conforms to those schemas. The client can then render native UI components such as carousels, cards, forms, or pickers.
- Seller angle: when a customer asks whether Agentforce can work in their own internal portal or proprietary app, the answer is yes, without rebuilding any business logic.

### 5. Built-in governance

- Standalone AI tools often sit on an island and create security outliers. Agentforce is anchored in the Salesforce Platform.
- Inherited permissions: agents automatically inherit existing Salesforce permissions, sharing rules, and audit trails.
- Trust layer protections: every interaction is secured by the Einstein Trust Layer, which provides toxicity detection and zero data retention.
- No-amnesia handoffs: when an AI agent escalates to a service rep, the full context and history travel with the call or chat.

### 6. Try it out

- Live demo: call 1-800-NO-SOFTWARE to try Agentforce Voice. This is Salesforce customer zero, running Agentforce Voice in production since February 2026. 100% of after-hours calls are handled by Agentforce Voice, and there are nearly 2,800 users on Salesforce Voice.
- Slack Skill: Agentforce Voice Implementation Kickstart is a starter guide for Agentforce Voice implementations. It covers IVR/telephony integration, agent design best practices, requirements gathering, testing with Testing Center, and known gotchas. It produces a structured canvas briefing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless Experience Layer (HXL) | The orchestration platform and central control plane in Agentforce 360 that separates agent logic from presentation, so one agent renders natively on every surface. |
| Custom connection | A secure, metadata-based configuration that links an external web client to an Agentforce agent through the Agent API and declares which structured response formats the client supports. |
| Agent API | The API used by custom connections to let external web clients chat with Agentforce agents. |
| Einstein Trust Layer | The layer that secures every Agentforce interaction, providing toxicity detection and zero data retention. |
| System of Context | The Data 360 part of the Salesforce Agentic Enterprise Architecture. |
| System of Work | The Customer 360 part of the architecture. |
| System of Agency | The Agentforce part of the architecture. |
| System of Engagement | The Slack part of the architecture. |
| PSTN | Public switched telephone network, meaning traditional phone calls. It is one of the supported Voice channels. |
| Dynamic Voice Routing | An API-based voice channel option, listed as EMEA/ANZ GA June 2026. |
| No-amnesia handoff | Escalation from an AI agent to a human rep in which the full context and history travel with the call or chat. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four systems of the Salesforce Agentic Enterprise Architecture and their products.
- [ ] I can explain what HXL is and why it prevents rebuilding agents per channel.
- [ ] I can list the five channel categories and give examples of each.
- [ ] I can explain how a custom connection works with the Agent API and JSON structured responses.
- [ ] I can state the three governance advantages: inherited permissions, Einstein Trust Layer, and no-amnesia handoffs.
- [ ] I know when HXL is a requirement: agents serving users across more than one surface.
- [ ] I can describe the Agentforce Voice live demo and the Voice Implementation Kickstart Slack Skill.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A customer asks why deploying Agentforce across multiple channels—voice, chat, and email—doesn’t require rebuilding the agent’s logic for each surface. What is the primary capability that enables this?

- [ ] A. The Trust Layer, which applies the same data governance policy to every channel uniformly
- [ ] B. Omni-Channel routing, which distributes conversations to the same agent queue regardless of the inbound channel
- [ ] C. The Agentforce Experience Layer, which replicates agent topics and actions into each channel’s native interface
- [x] **D. The HXL, which separates agent logic from the presentation layer so the same agent runs natively across any surface** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Headless Experience Layer (HXL) is the control plane that lets customers manage agent logic once and render it natively on every surface. The Trust Layer handles security, not channel portability. Omni-Channel routing distributes work and doesn't decouple logic from UI. The 'Agentforce Experience Layer' that replicates topics and actions per channel is not the mechanism, because the point is not to replicate or rebuild per channel.

### Question 2

A prospect asks which Agentforce deployment channel is best suited for customers who want to reach consumers on the messaging platform they already use daily—without requiring them to download a new app. Which channel best fits this use case?

- [ ] A. Lightning Experience, which surfaces the agent inside the Salesforce CRM used by service reps and employees
- [x] **B. WhatsApp, which meets customers on the global mobile messaging app they already use daily** ✅
- [ ] C. The Agent API via a Custom Connection, which lets companies embed Agentforce into any proprietary portal or business web client they build
- [ ] D. SMS, which delivers messages directly to a customer's mobile number without a data connection or app download

**Answer:** B

> [!TIP]
>
> **Why:** WhatsApp is a Digital Messaging channel that reaches consumers on an app they already use every day. Lightning Experience is an internal/employee surface. A custom connection is for a company's own proprietary web client, not a consumer messaging platform. SMS is a supported channel, but the scenario asks for a messaging platform people use daily, which WhatsApp fits best.

### Question 3

Which four systems make up the Salesforce Agentic Enterprise Architecture?

- [x] **A. System of Context (Data 360), System of Work (Customer 360), System of Agency (Agentforce), System of Engagement (Slack)** ✅
- [ ] B. System of Record, System of Insight, System of Agency, System of Trust
- [ ] C. System of Context (Slack), System of Work (Agentforce), System of Agency (Data 360), System of Engagement (Customer 360)
- [ ] D. System of Context (Data 360), System of Work (Slack), System of Agency (Customer 360), System of Engagement (Agentforce)

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 is the System of Context, Customer 360 is the System of Work, Agentforce is the System of Agency, and Slack is the System of Engagement. The other options invent systems or mismatch the products.

### Question 4

A customer says, “We have our own internal portal and proprietary app. Can Agentforce work there?” What is the best answer?

- [ ] A. No, Agentforce only works in Salesforce-owned surfaces
- [ ] B. Yes, by rebuilding the agent's business logic inside the portal
- [x] **C. Yes, by using a custom connection that links the web client to the agent through the Agent API** ✅
- [ ] D. Yes, but only through SMS

**Answer:** C

> [!TIP]
>
> **Why:** A custom connection is a secure, metadata-based configuration that links an external web client to an agent via the Agent API, with no business logic rebuilt. The other options contradict this.

### Question 5

What does the agent return to a client that uses a custom connection, so the client can render carousels, cards, forms, or pickers?

- [ ] A. Raw HTML pages
- [x] **B. JSON that conforms to the structured response schemas the client declared in its metadata-based connection** ✅
- [ ] C. Binary audio streams
- [ ] D. Screenshots of the Lightning Experience UI

**Answer:** B

> [!TIP]
>
> **Why:** The connection metadata tells the agent which structured response formats the client supports. The agent then returns JSON matching those schemas, and the client renders native UI components.

### Question 6

Which of the following are governance benefits of Agentforce being anchored in the Salesforce Platform? (Select all that apply.)

- [x] **A. Agents inherit existing Salesforce permissions, sharing rules, and audit trails** ✅
- [x] **B. The Einstein Trust Layer provides toxicity detection and zero data retention** ✅
- [ ] C. Governance must be rebuilt separately for every channel
- [x] **D. Full context and history travel with an escalation to a human service rep** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The unit lists inherited permissions, Trust Layer protections, and no-amnesia handoffs as built-in governance advantages. Governance does not need to be rebuilt per channel, which is the opposite of the HXL approach.

### Question 7

Which set correctly lists channels in the Voice category?

- [ ] A. WhatsApp, SMS, LINE
- [x] **B. PSTN, SIP, WebRTC, and Dynamic Voice Routing** ✅
- [ ] C. Lightning Experience, Microsoft Teams, Field Service Mobile App
- [ ] D. ChatGPT, Gemini, Claude

**Answer:** B

> [!TIP]
>
> **Why:** The Voice category covers traditional phone (PSTN), SIP, WebRTC, and Dynamic Voice Routing. WhatsApp, SMS, and LINE are Digital Messaging. The Lightning Experience set is Internal and CRM. The last set describes External AI clients.

### Question 8

When is the Headless Experience Layer a requirement rather than an option?

- [ ] A. When the customer only uses Lightning Experience
- [x] **B. When the customer's strategy has agents interacting with users across more than one surface, such as a customer portal and WhatsApp** ✅
- [ ] C. When the customer wants to avoid using any LLM
- [ ] D. When the customer only needs a single SMS bot

**Answer:** B

> [!TIP]
>
> **Why:** Multi-surface strategies need one agent logic managed once and rendered natively everywhere. That is what HXL provides, and without it the agent would have to be rebuilt per channel, causing inconsistency and maintenance overhead.

### Question 9

Which of these is a consumer AI interface where Agentforce intelligence can be rendered natively?

- [x] **A. ChatGPT** ✅
- [ ] B. Field Service Mobile App
- [ ] C. Enhanced Chat
- [ ] D. SIP

**Answer:** A

> [!TIP]
>
> **Why:** The unit names ChatGPT, Gemini, and Claude as consumer AI interfaces, covered by the External AI category. The Field Service Mobile App is an employee surface, Enhanced Chat is Digital Messaging, and SIP is a Voice option.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | A, B, D |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Supported Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/explore-supported-deployment-channels)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [↪️ Next **2️⃣ Connect Agents to Lightning Experience and Email**](../02-connect-agents-to-lightning-experience-and-email/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
