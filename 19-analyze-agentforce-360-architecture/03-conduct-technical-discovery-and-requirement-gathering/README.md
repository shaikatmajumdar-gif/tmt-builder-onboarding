# Conduct Technical Discovery and Requirement Gathering

> [!NOTE]
>
> Section 3 of 4 · Module [Analyze Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture) · original page: [Conduct Technical Discovery and Requirement Gathering](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/conduct-technical-discovery-and-requirement-gathering)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches the "detective work" phase of an Agentforce project: technical discovery and requirement gathering. It introduces the 4-Pillar Discovery Framework, which you can use to assess project complexity and organizational readiness in about 30 minutes. It also covers specialized techniques (test set methodology and sizing the solution), risk assessment with green lights and red flags, and how to translate discovery findings into an Agentforce 360 architecture. The goal is to move the conversation from "Can Agentforce help us?" to "Here is exactly how we will implement Agentforce to solve your specific challenges."

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **2️⃣ Explore Key Components of Agentforce 360**](../02-explore-key-components-of-agentforce-360/README.md) · [↪️ Next **4️⃣ Map Customer Needs to Agentforce 360 Capabilities**](../04-map-customer-needs-to-agentforce-360-capabilities/README.md)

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

### 1. Pillar 1: Business Context and Complexity

- Purpose: separate successful implementations from costly experiments by understanding the workflows, goals and success measures.
- Key questions: What specific workflows do you want to automate? What are your strategic objectives for the next 12-18 months? How are processes handled today and where are the friction points? What measurable KPIs define success?
- Complexity Assessment Matrix: Simple = single process, minimal integration (for example, an FAQ bot).
- Moderate = cross-functional workflows (for example, customer service automation).
- Complex = multi-step workflows across multiple systems (for example, Quote-to-Cash).
- Enterprise = org-wide orchestration (for example, supply chain management).

### 2. Pillar 2: Technical Readiness

- Purpose: determine whether the customer has the necessary foundation for success.
- Platform and licensing questions: Are licenses provisioned for Agentforce, Einstein, and Data 360? Is the org fully transitioned to Lightning Experience? Is Service Cloud or Experience Cloud enabled?
- Data architecture questions: Is Data 360 approved and activated? What specific data sources will ground the agent? What sensitivity considerations apply to the data?

### 3. Pillar 3: Integration and Infrastructure

- Purpose: understand the system landscape to prevent costly surprises later.
- Integration complexity: Simple = standard Salesforce objects and REST APIs.
- Moderate = custom objects and SOAP/legacy APIs.
- Complex = multiple vendors requiring middleware.
- Enterprise = real-time orchestration across complex routing systems.
- Critical questions: How many distinct systems are involved? Is there a fully provisioned sandbox with relevant data parity? What is the CI/CD maturity and governance model?

### 4. Pillar 4: User Experience and Operations

- Purpose: ensure adoption and long-term viability.
- Who are the primary users interacting with the agent?
- What decisions should the agent make autonomously versus escalating?
- What is the expected monthly volume of interactions?

### 5. Specialized Techniques

- Test set methodology: ask the customer for the 100 most common questions in their domain. Every version of the agent is tested against this set, which builds trust through concrete validation metrics.
- Sizing the solution: help the customer choose between a prebuilt skill-focused approach and a custom topic-focused approach.
- Agents focus on specific roles (for example, Agentforce for Sales Development) and execute work by searching, analyzing and acting.
- Subagents focus on specific capabilities (for example, Order Management) that you can add to an agent's skillset.

### 6. Risk Assessment and Red Flags

- Regulated industries: ask whether security controls exist around agent access to data, and what specific compliance requirements must be maintained.
- Green light indicators: clear objectives tied to measurable KPIs; an existing Salesforce platform with clean data; executive sponsorship and dedicated resources.
- Red flag warnings: vague use cases such as "We want AI to do everything"; no Data 360 or poor data quality; unrealistic timelines without executive backing.

### 7. Discovery to Design

- Business Requirements lead to Agent Role Definition: map pain points to specific agent responsibilities.
- Technical Assessment informs Platform Architecture: determine integration patterns and security needs.
- User Analysis drives Channel Strategy: define where agents live (Web, Slack, CRM).
- Success Metrics establish the Measurement Framework: set KPIs for ongoing optimization.
- This translation layer turns raw requirements into a specific Agentforce 360 architecture.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| 4-Pillar Discovery Framework | A systematic approach to assess project complexity and readiness in about 30 minutes: Business Context and Complexity, Technical Readiness, Integration and Infrastructure, User Experience and Operations. |
| Complexity Assessment Matrix | A scale of Simple, Moderate, Complex and Enterprise used to rate the business scope of an agent project. |
| Test set methodology | Collecting the customer's 100 most common domain questions and testing every agent version against them. |
| Agent (sizing) | A role-focused solution, such as Agentforce for Sales Development, that executes work by searching, analyzing and acting. |
| Subagent | A capability-focused unit, such as Order Management, that can be added to an agent's skillset. |
| Data 360 | The data foundation that must be approved and activated to ground the agent; its absence is a red flag. |
| Data parity | Having a sandbox with data representative of production, so the solution can be tested realistically. |
| Green light indicators | Signs of readiness: measurable KPIs, clean data on Salesforce, executive sponsorship and dedicated resources. |
| Red flag warnings | Signs of risk: vague use cases, no Data 360 or poor data quality, unrealistic timelines without executive backing. |
| Channel Strategy | The decision about where agents live (Web, Slack, CRM), driven by user analysis. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the four pillars and the type of question each asks.
- [ ] Recall the four levels of the Complexity Assessment Matrix with an example for each.
- [ ] Recall the four levels of integration complexity and their examples.
- [ ] Explain the test set methodology (100 most common questions).
- [ ] Distinguish agents (roles) from subagents (capabilities).
- [ ] Name the green light indicators and red flag warnings.
- [ ] List the regulated-industry questions about security controls and compliance.
- [ ] Map the four discovery findings to their design outputs.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In the 4-Pillar Discovery Framework, which pillar focuses on determining whether licenses are provisioned, Data 360 is activated, and the organization has transitioned to Lightning Experience?

- [ ] A. Business Context and Complexity, which evaluates strategic objectives and workflow automation needs
- [x] **B. Technical Readiness, which assesses the necessary platform foundation and data architecture for success** ✅
- [ ] C. Integration and Infrastructure, which examines system landscape and CI/CD maturity levels
- [ ] D. User Experience and Operations, which analyzes primary users and interaction volume expectations

**Answer:** B

> [!TIP]
>
> **Why:** Licensing, Lightning Experience and Data 360 activation are the platform and data foundation questions of Pillar 2, Technical Readiness. The other pillars cover goals and KPIs, systems and CI/CD, and users and volume.

### Question 2

Which scenario is classified as Enterprise complexity in the Complexity Assessment Matrix?

- [ ] A. An FAQ bot
- [ ] B. Customer service automation
- [ ] C. Quote-to-Cash
- [x] **D. Org-wide orchestration such as supply chain management** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Enterprise means org-wide orchestration, such as supply chain management. An FAQ bot is Simple, customer service automation is Moderate, and Quote-to-Cash is Complex.

### Question 3

A customer's integrations require multiple vendors and middleware. How does the framework rate the integration complexity?

- [ ] A. Simple
- [ ] B. Moderate
- [x] **C. Complex** ✅
- [ ] D. Enterprise

**Answer:** C

> [!TIP]
>
> **Why:** Multiple vendors requiring middleware is Complex. Simple is standard objects and REST APIs, Moderate is custom objects and SOAP/legacy APIs, and Enterprise is real-time orchestration across complex routing systems.

### Question 4

What is the purpose of the test set methodology?

- [ ] A. To size the number of licenses needed
- [x] **B. To test every agent version against the customer's 100 most common questions and build trust with concrete validation metrics** ✅
- [ ] C. To replace the need for a sandbox
- [ ] D. To decide which channel the agent lives in

**Answer:** B

> [!TIP]
>
> **Why:** The customer provides the 100 most common domain questions and each agent version is tested against them, giving concrete metrics and building trust.

### Question 5

Which of the following are red flag warnings? (Select all that apply.)

- [x] **A. Vague use cases such as "We want AI to do everything"** ✅
- [x] **B. No Data 360 or poor data quality** ✅
- [ ] C. Executive sponsorship with dedicated resources
- [x] **D. Unrealistic timelines without executive backing** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Vague use cases, missing Data 360 or poor data quality, and unrealistic timelines without executive backing are red flags. Executive sponsorship with dedicated resources is a green light indicator.

### Question 6

Which question belongs to Pillar 4, User Experience and Operations?

- [x] **A. What decisions should the agent make autonomously versus escalating?** ✅
- [ ] B. Is your organization fully transitioned to Lightning Experience?
- [ ] C. What is your CI/CD maturity?
- [ ] D. What measurable KPIs define success?

**Answer:** A

> [!TIP]
>
> **Why:** Autonomy versus escalation, primary users and monthly volume are Pillar 4. Lightning is Pillar 2, CI/CD is Pillar 3, and KPIs are Pillar 1.

### Question 7

In the Discovery to Design mapping, what does User Analysis drive?

- [ ] A. Agent Role Definition
- [ ] B. Platform Architecture
- [x] **C. Channel Strategy** ✅
- [ ] D. Measurement Framework

**Answer:** C

> [!TIP]
>
> **Why:** User analysis determines where agents live (Web, Slack, CRM), which is the Channel Strategy. Business requirements drive role definition, technical assessment informs platform architecture, and success metrics set the measurement framework.

### Question 8

How does the guide distinguish agents from subagents when sizing a solution?

- [x] **A. Agents focus on specific roles and execute work by searching, analyzing and acting; subagents focus on specific capabilities that can be added to an agent's skillset** ✅
- [ ] B. Agents are custom-built and subagents are always prebuilt
- [ ] C. Agents handle only data, subagents handle only channels
- [ ] D. They are the same thing

**Answer:** A

> [!TIP]
>
> **Why:** Agents are role-focused (for example, Agentforce for Sales Development). Subagents are capability-focused (for example, Order Management) and are added to an agent's skillset.

### Question 9

Which are green light indicators for a project? (Select all that apply.)

- [x] **A. Clear objectives tied to measurable KPIs** ✅
- [x] **B. Existing Salesforce platform with clean data** ✅
- [x] **C. Executive sponsorship and dedicated resources** ✅
- [ ] D. A goal of automating everything with AI

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Measurable objectives, a clean-data Salesforce platform and executive sponsorship are green lights. A goal to "do everything" is a vague use case and a red flag.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | C |
| 4 | B |
| 5 | A, B, D |
| 6 | A |
| 7 | C |
| 8 | A |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Conduct Technical Discovery and Requirement Gathering](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/conduct-technical-discovery-and-requirement-gathering)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **2️⃣ Explore Key Components of Agentforce 360**](../02-explore-key-components-of-agentforce-360/README.md) · [↪️ Next **4️⃣ Map Customer Needs to Agentforce 360 Capabilities**](../04-map-customer-needs-to-agentforce-360-capabilities/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
