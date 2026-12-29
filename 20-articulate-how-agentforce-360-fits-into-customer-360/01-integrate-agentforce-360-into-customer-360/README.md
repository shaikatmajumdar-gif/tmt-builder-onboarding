# Integrate Agentforce 360 into Customer 360

> [!NOTE]
>
> Section 1 of 4 · Module [Articulate How Agentforce 360 Fits into Customer 360](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360) · original page: [Integrate Agentforce 360 into Customer 360](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360/integrate-agentforce-into-customer-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce is built into Customer 360 rather than added on top of it. Customer 360 is the integrated Salesforce CRM platform covering sales, service, marketing and commerce. It was the System of Record, and with Agentforce it becomes a System of Action. The unit describes three layers that work together (Application, Data and Agentic). It then gives real customer examples (Smartsheet, Nebraska Medicine, Reddit) and lists the benefits of a shared metadata framework. Those benefits are build once and deploy everywhere, existing Flows, Apex and security rules that become agent actions, no-amnesia handoff to humans, and a network effect across clouds. The unit takes about 5 minutes.

---
---

[↩️ Back to **Articulate How Agentforce 360 Fits into Customer 360**](../README.md) · [↪️ Next **2️⃣ Understand Cross-Cloud Dependencies**](../02-understand-cross-cloud-dependencies/README.md)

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

- Articulate how Agentforce integrates within the Customer 360 portfolio.
- Identify cross-cloud dependencies and their impact on Agentforce.
- Describe real-world examples of Agentforce implementations.
- Showcase successful customer implementations and their outcomes.

### 2. The Agentic Enterprise and Customer 360

- In the Agentic Enterprise, humans and AI agents work side by side to drive success 24/7. A critical issue at midnight does not have to wait for business hours.
- Customer 360 is the single source of truth. It is the integrated CRM platform spanning sales, service, marketing and commerce, and it captures how your business operates.
- Customer 360 used to be the System of Record. With Agentforce it becomes the System of Action.

### 3. Not bolted on; woven in (three layers)

- Agentforce is not a sidecar application. It is woven into the fabric of the platform, and three layers work in unison.
- Application Layer (The Body): existing apps such as Sales Cloud and Service Cloud now feature embedded agents. These apps hold the enterprise's institutional muscle memory, and Agentforce brings them to life with autonomous action.
- Data Layer (The Memory): Data 360 is the unified foundation. It harmonizes structured and unstructured data from any source and gives agents the context they need to make the right decisions.
- Agentic Layer (The Brain): the Agentforce Platform, made up of the Reasoning Engine and Agent Builder. It provides the reasoning, planning and natural language capabilities that drive the agents.

### 4. Real-world integration in action

- Smartsheet deployed agents for customer support and internal help desks, and vectorized knowledge articles with Data 360. Results: $2M impact in three months (10x ROI) and over 54 minutes saved per employee daily.
- Nebraska Medicine used the Health Cloud Agent as a single source of truth and pulled patient data from Epic to guide call center agents. It was deployed in less than one day with no partner and cut call handling time by 20%.
- Reddit used Data 360 to unify disparate knowledge articles. Agents can then serve accurate answers across the massive Ad Help Center community.

### 5. Unified advantage: why it matters

- Customer 360 shares one metadata framework, which gives benefits that standalone AI tools can't match.
- Build once, deploy everywhere: customizations made in the platform are instantly available to agents.
- Unified workflow: existing Flows, Apex code and security rules become agent actions immediately.
- No-amnesia handoff: when an agent escalates to a human, the full context travels with it, so the customer never has to repeat themselves.
- Network effect: because Agentforce is built into every app, it breaks down departmental silos. An agent in Service Cloud can trigger an action in Sales Cloud because they speak the same language.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Customer 360 | The integrated Salesforce CRM platform spanning sales, service, marketing and commerce. It is the single source of truth for how a business operates. |
| System of Record | The traditional role of Customer 360, which stores and captures business data. |
| System of Action | What Customer 360 becomes with Agentforce. Agents act autonomously on the data and processes. |
| Application Layer (The Body) | Existing apps such as Sales Cloud and Service Cloud, now with embedded agents. |
| Data Layer (The Memory) | Data 360, the unified foundation that harmonizes structured and unstructured data from any source to give agents context. |
| Agentic Layer (The Brain) | The Agentforce Platform (Reasoning Engine and Agent Builder), which provides reasoning, planning and natural language capabilities. |
| No-amnesia handoff | When an agent escalates to a human, the full context travels with the case, so the customer doesn't have to repeat themselves. |
| Network effect | Because Agentforce is built into every app, agents can work across departments. For example, an agent in Service Cloud can trigger an action in Sales Cloud. |
| Data 360 | The unified data foundation that harmonizes structured and unstructured data. It was used, for example, to vectorize knowledge articles at Smartsheet. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that Agentforce is woven into Customer 360 and is not a sidecar.
- [ ] I can name the three layers (Application/Body, Data/Memory, Agentic/Brain) and what each contains.
- [ ] I can explain how Customer 360 moves from System of Record to System of Action.
- [ ] I can quote the Smartsheet, Nebraska Medicine and Reddit outcomes.
- [ ] I can list the unified-advantage benefits: build once and deploy everywhere, unified workflow, no-amnesia handoff, and network effect.
- [ ] I can explain how cross-cloud action works, for example Service Cloud triggering a Sales Cloud action.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Agentforce integrate with Customer 360 to enable autonomous action across the enterprise?

- [ ] A. It operates as a separate application that connects to Customer 360 through APIs and data exports, allowing agents to access information when needed.
- [x] **B. It's embedded into the platform fabric with three unified layers: Application (existing apps with agents), Data (Data 360 foundation), and Agentic (reasoning and planning capabilities).** ✅
- [ ] C. It replaces Customer 360 apps with new agent-powered applications that share metadata through a centralized integration hub and workflow engine.
- [ ] D. It functions as an overlay tool that monitors Customer 360 activity and triggers automated responses based on predefined rules and customer behavior patterns.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce is woven into the platform, not bolted on. The Application, Data (Data 360) and Agentic layers work in unison. The other options describe a separate app, a replacement of existing apps, or a rules-based overlay. The unit rejects all three.

### Question 2

Which layer is described as 'The Brain', and what does it contain?

- [ ] A. Application Layer, containing Sales Cloud and Service Cloud
- [ ] B. Data Layer, containing Data 360
- [x] **C. Agentic Layer, containing the Reasoning Engine and Agent Builder** ✅
- [ ] D. Metadata Layer, containing Flows and Apex

**Answer:** C

> [!TIP]
>
> **Why:** The Agentic Layer is the Brain. It holds the Agentforce Platform (Reasoning Engine and Agent Builder), which provides reasoning, planning and natural language. The Application Layer is the Body and the Data Layer is the Memory.

### Question 3

What does Customer 360 become with Agentforce?

- [ ] A. A System of Record
- [x] **B. A System of Action** ✅
- [ ] C. A standalone AI sidecar
- [ ] D. A data export tool

**Answer:** B

> [!TIP]
>
> **Why:** Customer 360 was the System of Record. With Agentforce it becomes the System of Action.

### Question 4

Which role does Data 360 play in the Agentforce architecture?

- [ ] A. It is the Application Layer where agents are embedded.
- [x] **B. It is the Data Layer that harmonizes structured and unstructured data to give agents context.** ✅
- [ ] C. It is the Reasoning Engine that plans actions.
- [ ] D. It is a sidecar for API data exports.

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 is the Data Layer (The Memory). It is the unified foundation that harmonizes structured and unstructured data from any source.

### Question 5

Which results did Smartsheet achieve with Agentforce and Data 360?

- [ ] A. Deployed in under a day with no partner and a 20% drop in call handling time
- [x] **B. $2M impact in three months (10x ROI) and over 54 minutes saved per employee daily** ✅
- [ ] C. Unified Ad Help Center knowledge articles
- [ ] D. A 54% reduction in support tickets

**Answer:** B

> [!TIP]
>
> **Why:** Smartsheet vectorized knowledge articles with Data 360 and got a $2M impact in three months (10x ROI) and over 54 minutes saved per employee daily. The first option describes Nebraska Medicine and the third describes Reddit.

### Question 6

Which customer used the Health Cloud Agent, pulled patient data from Epic, and deployed in less than one day with no partner?

- [ ] A. Reddit
- [ ] B. Smartsheet
- [x] **C. Nebraska Medicine** ✅
- [ ] D. None of these

**Answer:** C

> [!TIP]
>
> **Why:** Nebraska Medicine used the Health Cloud Agent to guide call center agents. It deployed in under a day and cut call handling time by 20%.

### Question 7

Which are benefits of Customer 360 sharing one metadata framework? (Select all that apply.)

- [x] **A. Customizations made in the platform are instantly available to agents.** ✅
- [x] **B. Existing Flows, Apex code and security rules become agent actions immediately.** ✅
- [ ] C. Customers must repeat their issue after escalation to a human.
- [x] **D. An agent in Service Cloud can trigger an action in Sales Cloud.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Build once and deploy everywhere, existing Flows, Apex and security rules becoming agent actions, and cross-cloud action (the network effect) are all benefits. The no-amnesia handoff means customers do not have to repeat themselves, so the third option is wrong.

### Question 8

What does 'no-amnesia handoff' mean?

- [ ] A. Agents forget prior conversations after each session to protect privacy.
- [x] **B. When an agent escalates to a human, the full context travels with it.** ✅
- [ ] C. Humans are never involved once an agent is deployed.
- [ ] D. Data is deleted from Data 360 after an escalation.

**Answer:** B

> [!TIP]
>
> **Why:** With no-amnesia handoff, full context goes with the escalation to a human, so the customer never has to repeat themselves.

### Question 9

How did Reddit use Data 360?

- [x] **A. To unify disparate knowledge articles so agents can serve accurate answers across the Ad Help Center community** ✅
- [ ] B. To replace Epic patient records
- [ ] C. To build a separate sidecar application
- [ ] D. To reduce call handling time by 20%

**Answer:** A

> [!TIP]
>
> **Why:** Reddit used Data 360 to unify disparate knowledge articles, so agents could give accurate answers at scale across its Ad Help Center community.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | A, B, D |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Integrate Agentforce 360 into Customer 360](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360/integrate-agentforce-into-customer-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Articulate How Agentforce 360 Fits into Customer 360**](../README.md) · [↪️ Next **2️⃣ Understand Cross-Cloud Dependencies**](../02-understand-cross-cloud-dependencies/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
