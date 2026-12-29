# Multi-Cloud Architectures: Beyond Sales and Service

> [!NOTE]
>
> Section 3 of 3 · Module [Advanced Integration, Security, and Trust](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust) · original page: [Multi-Cloud Architectures: Beyond Sales and Service](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust/multi-cloud-architectures-beyond-sales-and-service)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce's unified metadata framework and the Data 360 foundation let Agentforce agents work across Sales, Service and Industry Clouds (such as Agentforce Health, Manufacturing and Financial Services) without being re-integrated. It covers how agents inherit permissions and keep conversation context as users move between apps. It walks through the Nebraska Medicine multi-cloud EHR agent pattern, a five-step approach to architecting multi-cloud workflows, and common pitfalls with their fixes. Time estimate: about 10 minutes.

---
---

[↩️ Back to **Advanced Integration, Security, and Trust**](../README.md) · [⬅️ Previous **2️⃣ Harden the Enterprise: Advanced Einstein Trust Layer Patterns**](../02-harden-the-enterprise-advanced-einstein-trust-layer-patterns/README.md)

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

- Explain the benefit of the unified metadata framework in a multi-app environment.
- Describe how to maintain context continuity when an agent moves between apps.

### 2. The unified metadata advantage

- Salesforce runs on a unified metadata framework. A customer object, security rule or business process defined once can be accessed across the whole platform.
- An agent does not need to be re-integrated to understand data as it moves from Agentforce Sales to Agentforce Service or to Industry Clouds such as Agentforce Health.
- Because metadata is shared, agents automatically inherit the permissions, sharing rules and field-level security the customer already set up.
- A Sales Agent can access only the data it is authorized to see. A Service Agent keeps access to the relevant support history.
- This works without duplicating data or creating silos.

### 3. Maintain context continuity

- A customer journey often spans departments, for example a new purchase (Sales) followed by a question about a previous medical device shipment (Agentforce Health).
- Without a multi-cloud architecture, agents lose the thread of the conversation when switching contexts.
- Agentforce uses the underlying Data 360 foundation to carry the state of the conversation between clouds.
- This lets the agent reason across different data models, such as a sales opportunity and a health record, and give one cohesive experience.

### 4. Scale with Industry Clouds

- Agentforce is not limited to standard CRM objects. Industry Clouds such as Agentforce 360 for Manufacturing or Financial Services let agents understand specialized industry schemas.
- For example, an agent in Agentforce Manufacturing can reason natively over Sales Agreements and Account Forecasts.
- This industry-specific intelligence helps automate complex, high-value workflows unique to a business sector.

### 5. Real-world pattern: Nebraska Medicine multi-cloud EHR agent

- Before the project, patient data sat in separate systems: Epic EHR (medical records), Agentforce Health (care coordination) and Agentforce Service (support). Service agents had to toggle between three screens, which caused long hold times.
- The solution was an EHR-connected agent with a three-part architecture, acting as a single conversational interface for patient data.
- Reasoning (Agentforce 360): orchestrates reasoning across all systems and gives answers in real time.
- Memory (Data 360): harmonizes Epic EHR data with Salesforce patient records into a unified view of patient history.
- Connectivity (MuleSoft): connects Epic to Salesforce securely and transforms complex medical formats such as HL7 (Health Level Seven) into objects the agent can process.
- Service agents now ask the agent for a status update on a patient's care plan instead of searching several databases.
- Results: Speed, a 20% reduction in call-handling time. Accuracy, zero data duplication, because Epic stays the system of record and Agentforce is the orchestration layer. Security, full HIPAA compliance supported by the Einstein Trust Layer, which handles encryption and PII masking.
- Headless automation: the same architecture can run background work that needs no conversation, such as nightly scans across clouds that find risks or update patient scores without human intervention.

### 6. How to architect multi-cloud workflows

- Step 1, define a unified data model: map external data (IoT telemetry, inventory levels) into Data 360 and build a semantic layer so a term like Asset Health Score means the same thing in every department.
- Step 2, build your agent in Agentforce Studio: create an agent that performs multiple tasks across clouds. For example, a Manufacturing Service Agent can query asset telemetry, check work order history and autonomously create new work orders.
- Step 3, connect legacy systems: use MuleSoft to bring legacy data such as SAP inventory into Salesforce, so the agent can check parts availability before creating a work order.
- Step 4, deploy across channels: install the agent where users work, for example Agentforce Service for support teams and Slack for factory managers. Headless automation, such as a nightly Opportunity Health Scan, can also identify risks automatically.
- Step 5, enable context continuity: when an agent hands off to a human, the full conversation history must travel with the case. This prevents agent amnesia.

### 7. Avoid common multi-cloud pitfalls

- Lost context during handoffs: a sales rep has to re-ask for information the agent already gathered, which means history was not mapped correctly. Fix: make agent interactions write to Data 360 engagement history objects, and use the Conversational API for stateful, multi-turn conversations.
- Unreadable legacy data: the agent says it can't find data that exists in a system like SAP, usually because of an incompatible format. Fix: use MuleSoft DataWeave to transform legacy formats into Salesforce objects, and define clear field mappings in Data 360 so external IDs map to Salesforce IDs.
- Inconsistent definitions: two agents give conflicting recommendations because they use different logic for the same metric. Fix: use Calculated Insights as a single source of truth in Data 360. With Semantic Models and Data Analysis Subagents, create Calculated Fields and/or Metrics with clear names and well-worded descriptions.
- API limit issues: nightly jobs fail when they process too many records at once. Fix: use batch processing with the Inbound Automation API, split large datasets into smaller chunks and monitor usage in Agentforce Analytics.
- Legacy system latency: real-time queries slow legacy systems and frustrate users. Fix: use Data 360 to cache frequently accessed legacy data. The agent queries the fast cache for routine information and uses real-time queries only for high-stakes decisions.

### 8. Wrap up

- A multi-cloud strategy succeeds when the agent maintains context as a user moves between lines of business.
- Building on the Data 360 foundation avoids fragmented, app-specific code and gives a consistent agentic experience that scales across every app and department.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Unified metadata framework | The Salesforce platform capability that lets an object, security rule or process defined once be used across all apps, so agents inherit it without re-integration. |
| Context continuity | An agent's ability to carry conversation state across apps and clouds, and across handoffs to humans, so users don't repeat themselves. |
| Data 360 | The data foundation that harmonizes data and carries conversation state across clouds. It acts as the agent's memory. |
| Industry Clouds | Industry-specific offerings such as Agentforce Health, Manufacturing and Financial Services, with specialized schemas that agents can reason over natively. |
| MuleSoft | The connectivity layer that links external and legacy systems (Epic, SAP) to Salesforce and transforms their data formats. |
| HL7 (Health Level Seven) | A complex medical data format that MuleSoft transforms into objects the agent can process. |
| DataWeave | The MuleSoft transformation language used to convert legacy data formats into Salesforce objects. |
| Einstein Trust Layer | The layer that handles encryption and PII masking, supporting HIPAA compliance in the Nebraska Medicine pattern. |
| Headless automation | Background agent automation that needs no conversation, such as nightly scans like an Opportunity Health Scan. |
| Calculated Insights | Data 360 capability used to define one source of truth for a metric so all clouds and agents use the same definition. |
| Conversational API | API used for stateful, multi-turn conversations, helping avoid lost context during handoffs. |
| Inbound Automation API | API used with batch processing to keep nightly jobs within limits by working in smaller chunks. |
| Agent amnesia | Loss of conversation history when a task is handed off, prevented by sending the full history with the case. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how the unified metadata framework lets agents work across apps without re-integration.
- [ ] I know agents inherit permissions, sharing rules and field-level security.
- [ ] I can explain how Data 360 carries conversation state across clouds.
- [ ] I can describe the Nebraska Medicine pattern: Reasoning (Agentforce 360), Memory (Data 360), Connectivity (MuleSoft).
- [ ] I can list its results: 20% faster calls, zero duplication, HIPAA support via the Einstein Trust Layer.
- [ ] I can recite the five architecture steps.
- [ ] I can match each pitfall (lost context, unreadable legacy data, inconsistent definitions, API limits, latency) to its fix.
- [ ] I can say what headless automation is and give an example.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a primary advantage of the unified metadata framework when deploying agents across multiple apps?

- [ ] A. It requires different code for every department.
- [x] **B. It enables customizations and security rules made in the platform available to agents across all apps.** ✅
- [ ] C. It prevents agents from accessing any sales data.
- [ ] D. It allows every agent to use the same name.

**Answer:** B

> [!TIP]
>
> **Why:** Metadata defined once (objects, security rules, processes) is shared across the platform, so agents inherit it in every app without re-integration. The other options describe the opposite (per-department code), block access, or are irrelevant.

### Question 2

An enterprise is implementing a multi-cloud strategy using Agentforce Sales and Agentforce Health. What is the primary architectural mechanism that allows the agent to maintain context continuity as a user switches between these two apps?

- [x] **A. The agent relies on the Data 360 foundation to carry the conversation state and reason across different data models.** ✅
- [ ] B. Each app uses the Inbound Automation API to rebuild the conversation history from scratch upon every app transition.
- [ ] C. The agent utilizes static field-level security settings to bypass the need for carrying previous conversation history.
- [ ] D. Custom Apex triggers are required to manually copy the engagement history between the separate app metadata silos.

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce uses Data 360 to carry conversation state and reason across data models. The Inbound Automation API is for batch processing, field-level security governs access and not history, and the metadata is unified, so there are no silos needing Apex copying.

### Question 3

In the Nebraska Medicine pattern, which component transforms HL7 medical data into objects the agent can process?

- [ ] A. Data 360
- [x] **B. MuleSoft** ✅
- [ ] C. Einstein Trust Layer
- [ ] D. Slack

**Answer:** B

> [!TIP]
>
> **Why:** MuleSoft provides connectivity between Epic and Salesforce and transforms formats such as HL7. Data 360 harmonizes data, and the Trust Layer handles encryption and PII masking.

### Question 4

In the Nebraska Medicine architecture, what role does Data 360 play?

- [ ] A. Reasoning
- [x] **B. Memory** ✅
- [ ] C. Connectivity
- [ ] D. Channel deployment

**Answer:** B

> [!TIP]
>
> **Why:** Reasoning is Agentforce 360, Memory is Data 360 (harmonizing Epic and Salesforce records into a unified patient history), and Connectivity is MuleSoft.

### Question 5

Which results did Nebraska Medicine achieve with its unified architecture? (Select all that apply.)

- [x] **A. A 20% reduction in call-handling time** ✅
- [x] **B. Zero data duplication, with Epic remaining the system of record** ✅
- [x] **C. Full HIPAA compliance supported by the Einstein Trust Layer** ✅
- [ ] D. Migration of all medical records out of Epic into Salesforce

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the stated outcomes. Epic remains the system of record, so records were not migrated out of it.

### Question 6

Two agents give conflicting recommendations for the same metric. What is the recommended fix?

- [x] **A. Use Calculated Insights in Data 360 to define a single source of truth** ✅
- [ ] B. Increase the batch size of the nightly job
- [ ] C. Cache the legacy data
- [ ] D. Rename the agents

**Answer:** A

> [!TIP]
>
> **Why:** Conflicts come from different logic for the same metric. Calculated Insights (or clearly named and described Calculated Fields and Metrics in Semantic Models) enforce one consistent definition.

### Question 7

A nightly automation job fails because it processes too many records at once. What should you do?

- [ ] A. Use MuleSoft DataWeave to transform the records
- [x] **B. Use batch processing with the Inbound Automation API, break the data into smaller chunks, and monitor usage in Agentforce Analytics** ✅
- [ ] C. Switch to real-time queries
- [ ] D. Write engagement history to Data 360

**Answer:** B

> [!TIP]
>
> **Why:** API limit issues are solved by batching with the Inbound Automation API and monitoring usage. DataWeave addresses format issues, and engagement history addresses lost context.

### Question 8

An agent says it can't find inventory data that exists in SAP. What is the most likely cause and fix?

- [x] **A. Incompatible data format. Use MuleSoft DataWeave and define clear field mappings in Data 360.** ✅
- [ ] B. Too many API calls. Use batch processing.
- [ ] C. Conflicting metric definitions. Use Calculated Insights.
- [ ] D. Lost handoff history. Use the Conversational API.

**Answer:** A

> [!TIP]
>
> **Why:** Data that exists but is not found usually means an incompatible format. DataWeave transforms it, and Data 360 mappings link external IDs to Salesforce IDs.

### Question 9

A sales rep must re-ask a customer for information an agent already gathered. Which fixes apply? (Select all that apply.)

- [x] **A. Make agent interactions write to Data 360 engagement history objects** ✅
- [x] **B. Use the Conversational API for stateful, multi-turn conversations** ✅
- [ ] C. Duplicate all data into each app
- [ ] D. Remove the handoff to humans

**Answer:** A, B

> [!TIP]
>
> **Why:** Lost context means history was not mapped correctly. Writing to engagement history objects and using the Conversational API preserve state. Duplicating data creates silos, and removing handoffs doesn't address the cause.

### Question 10

How should you reduce the impact of legacy system latency on users?

- [ ] A. Run every query in real time
- [x] **B. Cache frequently accessed legacy data in Data 360 and use real-time queries only for high-stakes decisions** ✅
- [ ] C. Disable the agent in busy periods
- [ ] D. Move the agent to Slack

**Answer:** B

> [!TIP]
>
> **Why:** The agent queries the fast cache for routine information and uses real-time queries only when the decision is high-stakes.

### Question 11

Why do agents in a unified metadata environment respect existing access controls without extra work?

- [x] **A. They inherit the permissions, sharing rules and field-level security already defined** ✅
- [ ] B. They ignore security to improve speed
- [ ] C. Each agent has its own copy of the data
- [ ] D. Security is configured separately in each agent's code

**Answer:** A

> [!TIP]
>
> **Why:** Shared metadata means agents automatically inherit existing permissions, sharing rules and field-level security. No duplication or per-app code is needed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A, B |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Multi-Cloud Architectures: Beyond Sales and Service](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust/multi-cloud-architectures-beyond-sales-and-service)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Integration, Security, and Trust**](../README.md) · [⬅️ Previous **2️⃣ Harden the Enterprise: Advanced Einstein Trust Layer Patterns**](../02-harden-the-enterprise-advanced-einstein-trust-layer-patterns/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
