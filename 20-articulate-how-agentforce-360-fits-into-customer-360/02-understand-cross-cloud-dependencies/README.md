# Understand Cross-Cloud Dependencies

> [!NOTE]
>
> Section 2 of 4 · Module [Articulate How Agentforce 360 Fits into Customer 360](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360) · original page: [Understand Cross-Cloud Dependencies](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360/understand-cross-cloud-dependencies)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the dependencies you must understand before you scope or sell Agentforce. Agentforce is like a conductor orchestrating an ecosystem of Salesforce apps and data sources, so it works best when it is integrated. This unit covers six things. First, Data 360 is the recommended architectural foundation. Second, Agentforce must be anchored in a core cloud (Service, Sales or an Industry Cloud). Third, the consumption model is credit-based, with three tiers. Fourth, MuleSoft supplies connectivity while Agentforce supplies reasoning. Fifth, specialized environments (Government Cloud and sandboxes) change how you provision and budget. Sixth, the Einstein Trust Layer provides security. It ends with a seller checklist and common pitfalls, so you can scope deals that work at scale.

---
---

[↩️ Back to **Articulate How Agentforce 360 Fits into Customer 360**](../README.md) · [⬅️ Previous **1️⃣ Integrate Agentforce 360 into Customer 360**](../01-integrate-agentforce-360-into-customer-360/README.md) · [↪️ Next **3️⃣ Apply Real-World Examples of Agentforce 360**](../03-apply-real-world-examples-of-agentforce-360/README.md)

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

### 1. Recommended Foundation: Data 360

- Data 360 is the recommended architectural foundation of Agentforce, not an optional add-on. The setup screen says: "Turn on Data 360 before adding certain apps and features."
- Standard path: most Agentforce deployments require Data 360 to be provisioned.
- Exception: advanced pro-code paths that use Apex-based custom retrievers can connect to third-party data libraries for RAG without Data 360. This adds implementation complexity.
- Knowledge RAG: Data 360 is the recommended no-code/low-code path for grounding agents in a knowledge base. Pro-code alternatives are supported for customers who prefer not to use Data 360 for RAG.
- Agent Analytics: the dashboards that prove ROI (deflection rates, success metrics) use Data 360.
- Data Libraries: these are required for mapping objects and creating search indexes.

### 2. Business Logic Layer: Core Clouds

- Agentforce sits on top of the specific cloud it serves. You can't sell a floating agent, because it must be anchored in a business process.
- Service agents require Service Cloud (or Sales + Service). Sales agents require Sales Cloud. Industry agents often require the corresponding Industry Cloud.
- Why it matters: Agentforce embedded on a website needs the Agentforce Service engine to create cases and schedule field technicians.

### 3. Consumption Model: Credits

- Agentforce uses a consumption model tied to Data 360. Structure deals with a three-tier approach.
- Tier 1 (Foundation): the Salesforce Foundations entitlement includes 1,000 conversations and 200,000 Einstein Requests.
- Tier 2 (Standard): Flex Credits Pack at $500 per 100,000 Flex Credits.
- Per-action cost: one action is 20 Flex Credits ($0.10) in Production and 16 Flex Credits ($0.08) in Sandbox. Voice actions are 30 Flex Credits ($0.15).
- For agents connecting through Salesforce MCP and the Headless Toolkit, eligible editions include a pooled monthly allowance of personal-agent actions (200 to 12,500 per user, depending on edition).
- Enterprise agents are metered on Flex Credits: a Standard action is 2 credits ($0.01) and an Advanced action is 20 credits ($0.10).
- Tier 3 (Enterprise): custom scoping with Data 360 specialists for high-volume implementations.
- Legacy Data Cloud Provisioning and Starter SKUs go end-of-sale for net new accounts on August 1, 2026. Existing customers can continue to buy. Check the current AFD360 price book or Digital Wallet for the latest Flex Credit pricing before each customer conversation.
- Real-world consumption: service replies consume credits for data ingestion and real-time AI generation. Pipeline management consumes credits via Einstein Activity Capture.

### 4. MuleSoft Factor: Brains vs. Nerves

- Distinguish cognitive orchestration from connectivity orchestration.
- Agentforce is the brain. It handles reasoning, planning and deciding what to do, and it delegates tasks.
- MuleSoft is the nervous system. It handles secure connectivity to external systems such as SAP, Oracle and AWS. It manages the API lifecycle and data transformation so the agent can understand the data.

### 5. Specialized Environments

- Government Cloud and compliance: for public sector customers, Agentforce runs on Hyperforce to meet data residency and FedRAMP requirements.
- Provisioning for public sector: use the Public Sector Solutions Add-on (recommended) or a Flex Credits approach.
- Sandbox trap: Agentforce works in Sandbox, but development costs must be budgeted. Sandbox actions cost 16 Flex Credits ($0.08).
- Under the new Flex Credits model (effective February 23, 2026), a Flex Credits Pack of 100K credits is about $500. Data storage is included at no extra cost, so no separate storage SKU is required.
- Data 360 Sandbox SKUs have been consolidated into Production SKUs. Confirm provisioning SKU status with Deal Desk before quoting. Check the internal price book or Digital Wallet (Setup) for current rates, or ask in #help-digital-wallet.
- Customer examples: Williams-Sonoma (customer service automation across eight brands, 60% autonomous chat resolution), Disney Experiences (Baymax AI Service Agent with 5/5 CSAT that investigates complex guest account issues and merges duplicate accounts), Engine (travel platform that cut average handle time by 15%, saved $2M annually and supports 900,000+ travelers).

### 6. Security: The Trust Layer

- Security is the final dependency. The Einstein Trust Layer flows through Data 360.
- Zero Data Retention (ZDR): your data isn't stored by the LLM provider.
- Toxicity Detection: scans inputs and outputs for safety.
- Audit Trail: every interaction is logged in Data 360 for compliance.

### 7. Seller Takeaways: How to Scope the Deal

- Identify footprint: which products does the customer already own, and do they have the prerequisites?
- Gap analysis: do they need to upgrade to Hyperforce, or have Data 360 provisioned?
- Usage estimation: don't guess. For enterprise deals, bring in a Data 360 specialist to scope consumption.
- Pitfall: selling Agentforce without provisioning Data 360, because the agent won't work.
- Pitfall: underestimating consumption costs for high-volume use cases.
- Pitfall: ignoring sandbox costs in the implementation budget.
- Bottom line: articulating these dependencies means you are architecting a digital transformation that will function at scale, not just selling a license.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The recommended architectural foundation of Agentforce. It supports Knowledge RAG, Agent Analytics, Data Libraries, the Trust Layer audit trail, and consumption tied to credits. |
| RAG (Retrieval-Augmented Generation) | Grounding an agent's responses in a knowledge base. Data 360 is the recommended no-code/low-code path. Apex-based custom retrievers are the pro-code alternative. |
| Data Library | A Data 360 construct required for mapping objects and creating search indexes. |
| Flex Credits | The consumption currency for Agentforce actions. A Flex Credits Pack costs $500 per 100,000 credits. |
| Salesforce Foundations entitlement | Tier 1 of the consumption model. It includes 1,000 conversations and 200,000 Einstein Requests. |
| MuleSoft | The nervous system. It handles secure connectivity to external systems, API lifecycle and data transformation. |
| Hyperforce | The infrastructure on which Agentforce runs for public sector customers, to meet data residency and FedRAMP requirements. |
| Public Sector Solutions Add-on | The recommended provisioning option for public sector Agentforce, alongside a Flex Credits approach. |
| Einstein Trust Layer | The security layer, flowing through Data 360, that provides Zero Data Retention, Toxicity Detection and an Audit Trail. |
| Zero Data Retention (ZDR) | A guarantee that customer data isn't stored by the LLM provider. |
| Agentforce Service engine | The engine an agent embedded on a website needs in order to create cases and schedule field technicians. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why Data 360 is the recommended foundation and name the pro-code RAG exception.
- [ ] List three reasons to need Data 360: Knowledge RAG, Agent Analytics, Data Libraries.
- [ ] Match Agentforce agent types to their required core clouds.
- [ ] Recite the three consumption tiers and the Tier 1 entitlement (1,000 conversations, 200,000 Einstein Requests).
- [ ] Remember the action costs: 20 credits ($0.10) in Production, 16 ($0.08) in Sandbox, 30 ($0.15) for voice, and $500 per 100,000 credits.
- [ ] Know that legacy Data Cloud Provisioning and Starter SKUs go end-of-sale for net new accounts on August 1, 2026.
- [ ] Distinguish Agentforce (brain) from MuleSoft (nervous system).
- [ ] Explain the public sector setup: Hyperforce, FedRAMP, Public Sector Solutions Add-on.
- [ ] Explain the sandbox trap: sandbox costs, included storage, consolidated SKUs.
- [ ] Name the three Trust Layer features: ZDR, Toxicity Detection, Audit Trail.
- [ ] Apply the seller checklist (footprint, gap analysis, usage estimation) and name the three pitfalls.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why is Data 360 considered the recommended architectural foundation for most Agentforce deployments?

- [ ] A. It provides the security framework and audit trails required for compliance, ensuring all agent interactions are logged and monitored across the enterprise.
- [x] **B. It enables the recommended no-code/low-code path for Knowledge RAG, powers Agent Analytics dashboards for ROI metrics, and provides Data Libraries for object mapping and search indexes — while pro-code Apex alternatives exist for RAG without Data 360.** ✅
- [ ] C. It manages the consumption credit allocation across all Salesforce apps, allowing agents to scale automatically based on usage patterns and business demand.
- [ ] D. It handles API connectivity to external systems like SAP and Oracle, transforming data formats so agents can understand and act on information from multiple sources.

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 is recommended because it supports Knowledge RAG (no-code/low-code), Agent Analytics and Data Libraries, and Apex custom retrievers are a pro-code alternative for RAG. The audit trail is only one Trust Layer aspect. Credit allocation is not Data 360's defining role. External API connectivity and data transformation belong to MuleSoft.

### Question 2

Which statement correctly describes the split between Agentforce and MuleSoft?

- [ ] A. Agentforce handles API lifecycle and data transformation, and MuleSoft handles reasoning and planning.
- [x] **B. Agentforce is the brain for reasoning, planning and delegating, and MuleSoft is the nervous system for secure connectivity to external systems.** ✅
- [ ] C. Both provide only cognitive orchestration.
- [ ] D. MuleSoft replaces the need for Data 360 in all deployments.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce does cognitive orchestration (decides what to do). MuleSoft does connectivity orchestration (secure connections to SAP, Oracle, AWS, API lifecycle and data transformation). The first option reverses the roles.

### Question 3

What does the Tier 1 (Foundation) Salesforce Foundations entitlement include?

- [ ] A. 100,000 Flex Credits and unlimited voice actions
- [x] **B. 1,000 conversations and 200,000 Einstein Requests** ✅
- [ ] C. A free Flex Credits Pack for each sandbox
- [ ] D. Custom scoped consumption with Data 360 specialists

**Answer:** B

> [!TIP]
>
> **Why:** Tier 1 includes 1,000 conversations and 200,000 Einstein Requests. The Flex Credits Pack is Tier 2, and custom scoping is Tier 3.

### Question 4

In Production, what does one standard Agentforce action cost under the Flex Credits model, and how does that compare with Sandbox and voice?

- [x] **A. 20 Flex Credits ($0.10) in Production; 16 ($0.08) in Sandbox; 30 ($0.15) for voice** ✅
- [ ] B. 16 Flex Credits in Production; 20 in Sandbox; 30 for voice
- [ ] C. 20 Flex Credits in both Production and Sandbox; voice is free
- [ ] D. 2 Flex Credits in Production; 16 in Sandbox; 20 for voice

**Answer:** A

> [!TIP]
>
> **Why:** One action is 20 Flex Credits ($0.10) in Production and 16 ($0.08) in Sandbox. Voice actions are 30 ($0.15). The 2-credit figure applies only to a Standard action for enterprise agents.

### Question 5

Which are provided by the Einstein Trust Layer through Data 360? Select all that apply.

- [x] **A. Zero Data Retention with the LLM provider** ✅
- [x] **B. Toxicity Detection on inputs and outputs** ✅
- [x] **C. An audit trail of every interaction logged in Data 360** ✅
- [ ] D. Automatic migration of the org to Hyperforce

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Trust Layer provides ZDR, Toxicity Detection and an Audit Trail logged in Data 360. Hyperforce migration is not a Trust Layer feature.

### Question 6

Which are common pitfalls when scoping an Agentforce deal? Select all that apply.

- [x] **A. Selling Agentforce without provisioning Data 360** ✅
- [x] **B. Underestimating consumption costs for high-volume use cases** ✅
- [x] **C. Ignoring sandbox costs in the implementation budget** ✅
- [ ] D. Bringing in a Data 360 specialist to scope enterprise consumption

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the listed pitfalls. Involving a Data 360 specialist is the recommended practice for estimating usage on enterprise deals, not a pitfall.

### Question 7

A public sector customer needs Agentforce with data residency and FedRAMP compliance. What applies?

- [x] **A. Agentforce runs on Hyperforce, and the recommended provisioning is the Public Sector Solutions Add-on (or a Flex Credits approach).** ✅
- [ ] B. Agentforce is not supported for public sector customers.
- [ ] C. Only a legacy Starter SKU can be used.
- [ ] D. Agentforce runs outside Hyperforce to avoid residency rules.

**Answer:** A

> [!TIP]
>
> **Why:** For Government Cloud and compliance, Agentforce runs on Hyperforce to meet data residency and FedRAMP requirements. Provisioning uses the Public Sector Solutions Add-on (recommended) or Flex Credits.

### Question 8

Under the Flex Credits model effective February 23, 2026, which statement about sandbox and data storage is correct?

- [ ] A. A separate data storage SKU is always required.
- [x] **B. Data storage is included at no extra cost, and Data 360 Sandbox SKUs are consolidated into Production SKUs.** ✅
- [ ] C. Sandbox usage is always free.
- [ ] D. Sandbox SKUs are the only option for Production.

**Answer:** B

> [!TIP]
>
> **Why:** Data storage is included at no extra cost, with no separate storage SKU. Data 360 Sandbox SKUs have been consolidated into Production SKUs. Sandbox actions still consume credits (16 per action), so sandbox costs must be budgeted.

### Question 9

A customer wants an Agentforce agent on their website that creates cases and schedules field technicians. What does this depend on?

- [ ] A. Only Data 360, with no core cloud
- [x] **B. The Agentforce Service engine, anchored in Service Cloud (or Sales + Service)** ✅
- [ ] C. Only MuleSoft
- [ ] D. Sales Cloud alone

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce must be anchored in the business process cloud it serves. Creating cases and scheduling technicians needs the Agentforce Service engine on Service Cloud (or Sales + Service).

### Question 10

What is the recommended way to estimate consumption for an enterprise, high-volume Agentforce deal?

- [ ] A. Guess based on the number of users
- [ ] B. Use only the Tier 1 entitlement numbers
- [x] **C. Bring in a Data 360 specialist to scope consumption (Tier 3 custom scoping)** ✅
- [ ] D. Assume sandbox rates apply to Production

**Answer:** C

> [!TIP]
>
> **Why:** The usage estimation guidance is: don't guess. For enterprise deals, bring in a Data 360 specialist, which corresponds to Tier 3 custom scoping.

### Question 11

Which approach lets a customer ground an agent in third-party data libraries for RAG without Data 360?

- [ ] A. A no-code Data Library only
- [x] **B. Apex-based custom retrievers (a pro-code path), which add implementation complexity** ✅
- [ ] C. MuleSoft replacing the LLM
- [ ] D. Enabling Zero Data Retention

**Answer:** B

> [!TIP]
>
> **Why:** Advanced pro-code paths with Apex-based custom retrievers can connect to third-party data libraries for RAG without Data 360, though this adds complexity.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A, B, C |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand Cross-Cloud Dependencies](https://trailhead.salesforce.com/content/employee/modules/articulate-how-agentforce-fits-into-customer-360/understand-cross-cloud-dependencies)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Articulate How Agentforce 360 Fits into Customer 360**](../README.md) · [⬅️ Previous **1️⃣ Integrate Agentforce 360 into Customer 360**](../01-integrate-agentforce-360-into-customer-360/README.md) · [↪️ Next **3️⃣ Apply Real-World Examples of Agentforce 360**](../03-apply-real-world-examples-of-agentforce-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
