# Map Customer Needs to Agentforce 360 Capabilities

> [!NOTE]
>
> Section 4 of 4 · Module [Analyze Agentforce 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture) · original page: [Map Customer Needs to Agentforce 360 Capabilities](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/map-customer-needs-to-agentforce-360-capabilities)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the translation layer between discovery and design: turning raw customer requirements into a specific Agentforce 360 architecture. You learn a 4-step translation framework (business process to agent role, technical needs to platform architecture, user personas to channel strategy, business goals to measurement framework). You then learn how to sequence the rollout with an Impact vs. Complexity matrix, see three real-world mapping scenarios, and finish with a four-part readiness assessment (technical, organizational, process, cultural). The unit stresses needs-based architecture rather than simple feature matching.

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **3️⃣ Conduct Technical Discovery and Requirement Gathering**](../03-conduct-technical-discovery-and-requirement-gathering/README.md)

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

### 1. 4-Step Translation Framework: overview

- Successful mapping goes beyond feature matching to needs-based architecture.
- The framework bridges the gap between what customers say they want and what they actually need.
- The four steps are: Business Process to Agent Role, Technical Needs to Platform Architecture, User Personas to Channel Strategy, and Business Goals to Measurement Framework.

### 2. Step 1: Business Process to Agent Role

- Goal: transform abstract pain points into concrete agent responsibilities.
- Process mapping means visualizing the current workflow. Ask where the bottlenecks are, where the process breaks, and where humans waste time on low-value tasks.
- Example discovery statement: 'Our service team spends 60% of their time on password resets and account lockouts.'
- The matching agent role is Agentforce for Service, which has specific topics for authentication, account management, and escalation protocols.

### 3. Step 2: Technical Needs to Platform Architecture

- Goal: convert integration requirements into a secure technical foundation.
- Integration complexity levels: Simple means standard Salesforce objects and REST APIs. Moderate means custom objects and SOAP APIs. Complex means legacy systems and real-time orchestration.
- Key questions on data sources: which systems must the agent access?
- Key questions on authentication: SSO, API keys, or custom flows?
- Key questions on security: which compliance standards, such as HIPAA or GDPR, must be met?

### 4. Step 3: User Personas to Channel Strategy

- Where the agent lives depends entirely on who is using it.
- Internal employees: embed the agent in Slack, Salesforce, or email workflows.
- External customers: deploy through website chat, SMS, or Voice.
- Novice users need guided conversations and clear help menus.
- Expert users need direct commands and advanced shortcuts.

### 5. Step 4: Business Goals to Measurement Framework

- Goal: prove success by translating business goals into KPIs.
- Efficiency KPIs: case deflection rates and handle time reduction.
- Quality KPIs: CSAT scores and resolution accuracy.
- Impact KPIs: cost savings and revenue attribution.

### 6. Strategic Prioritization

- Not every problem needs an agent right now. Use the Impact vs. Complexity matrix to sequence the rollout.
- High Impact / Low Complexity: start here. These are quick wins, such as an FAQ agent.
- High Impact / High Complexity: Phase 2. These are next strategic initiatives in a phased approach, such as Lead Qualification.
- Low Impact: deprioritize or avoid.

### 7. Real-World Mapping Examples

- Service Volume Trap: 70% of tickets are password resets and order status. Solution is Agentforce for Service, with password reset flows and order lookup APIs. Target is a 60% deflection rate.
- Sales Coverage Gap: 50k leads weekly but only 20% followed up during business hours. Solution is Agentforce for Sales, with email outreach, qualification scoring, and calendar booking. Target is a 5x coverage increase.
- Data Silo Nightmare: reps spend 5 minutes gathering data from different systems. Solution is Agentforce supporting employees, with multi-system API calls and data synthesis. Target is a 70% reduction in information gathering time.

### 8. Readiness Assessment

- Run a final check on the customer's ability to execute before finalizing the design.
- Technical: do they have the licenses, and is the data clean?
- Organizational: is there executive sponsorship, and who owns this?
- Process: are the workflows actually documented?
- Cultural: is the team ready to adopt AI assistance?
- Up next in the learning path: how Agentforce integrates with the rest of Customer 360, creating a System of Action from the System of Record.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Needs-based architecture | Designing the solution from what customers actually need rather than matching their stated wants to features. |
| Process mapping | Visualizing the current workflow to find bottlenecks, break points, and low-value human work. |
| Impact vs. Complexity matrix | A prioritization tool for sequencing the rollout: quick wins first, high-complexity initiatives later, low-impact items deprioritized. |
| Case deflection rate | An efficiency KPI that measures the share of cases resolved without a human. |
| Readiness assessment | A final check of technical, organizational, process, and cultural readiness to execute. |
| Reasoning Engine | The decision-making system of an agent. It classifies intent and plans sequences of actions. |
| System of Action | The outcome of Agentforce being woven into the platform, built on top of the System of Record. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four steps of the translation framework in order.
- [ ] I can explain the difference between feature matching and needs-based architecture.
- [ ] I can classify integrations as Simple, Moderate, or Complex.
- [ ] I can list the Step 2 questions on data sources, authentication, and security.
- [ ] I can pick channels for internal versus external users and for novice versus expert users.
- [ ] I can sort KPIs into Efficiency, Quality, and Impact.
- [ ] I can place an initiative on the Impact vs. Complexity matrix.
- [ ] I can recall the three mapping scenarios and their targets (60%, 5x, 70%).
- [ ] I can name the four readiness dimensions: technical, organizational, process, cultural.
- [ ] I can describe the Reasoning Engine as the decision-making system that classifies intent and plans sequences of actions.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What specific role does the Reasoning Engine play within the agent's operation that distinguishes it from a standard large language model?

- [ ] A. It executes the final automation steps directly within connected external systems.
- [x] **B. It acts as the decision-making system that classifies intent and plans sequences of actions.** ✅
- [ ] C. It serves as the primary storage location for all structured and unstructured customer data.
- [ ] D. It generates creative text outputs based solely on public internet data training.

**Answer:** B

> [!TIP]
>
> **Why:** The Reasoning Engine is the agent's decision-making system. It classifies intent and plans sequences of actions. Executing automation is the job of actions, data storage is the job of the data layer, and generating text from public data describes a plain LLM.

### Question 2

A customer says their service team spends 60% of its time on password resets and account lockouts. Which framework step does this belong to, and what is the mapped result?

- [x] **A. Step 1: Business Process to Agent Role, mapped to Agentforce for Service topics for authentication, account management, and escalation** ✅
- [ ] B. Step 2: Technical Needs to Platform Architecture, mapped to SOAP APIs
- [ ] C. Step 3: User Personas to Channel Strategy, mapped to Slack
- [ ] D. Step 4: Business Goals to Measurement Framework, mapped to CSAT

**Answer:** A

> [!TIP]
>
> **Why:** A pain point about a workflow where humans waste time on low-value tasks is a Step 1 input. It maps to an agent role, here Agentforce for Service.

### Question 3

Which integration scenario is classified as Complex in Step 2?

- [ ] A. Standard Salesforce objects and REST APIs
- [ ] B. Custom objects and SOAP APIs
- [x] **C. Legacy systems and real-time orchestration** ✅
- [ ] D. Email workflows in Slack

**Answer:** C

> [!TIP]
>
> **Why:** Simple means standard objects and REST APIs. Moderate means custom objects and SOAP APIs. Complex means legacy systems and real-time orchestration.

### Question 4

Which channels does the unit recommend for external customers?

- [ ] A. Slack
- [x] **B. Website chat** ✅
- [x] **C. SMS** ✅
- [x] **D. Voice** ✅
- [ ] E. Internal email workflows

**Answer:** B, C, D

> [!TIP]
>
> **Why:** External customers are reached through website chat, SMS, or Voice. Slack, Salesforce, and email workflows are for internal employees.

### Question 5

Which user persona needs guided conversations and clear help menus?

- [ ] A. Expert users
- [x] **B. Novice users** ✅
- [ ] C. Executive sponsors
- [ ] D. Developers only

**Answer:** B

> [!TIP]
>
> **Why:** Novice users need guided conversations and help menus. Expert users prefer direct commands and advanced shortcuts.

### Question 6

Which of the following are Efficiency KPIs in Step 4?

- [x] **A. Case deflection rate** ✅
- [x] **B. Handle time reduction** ✅
- [ ] C. CSAT scores
- [ ] D. Revenue attribution

**Answer:** A, B

> [!TIP]
>
> **Why:** Efficiency KPIs are case deflection and handle time reduction. CSAT is a Quality KPI and revenue attribution is an Impact KPI.

### Question 7

According to the Impact vs. Complexity matrix, where should a customer start, and what is an example?

- [x] **A. High Impact / Low Complexity, such as an FAQ agent** ✅
- [ ] B. High Impact / High Complexity, such as Lead Qualification
- [ ] C. Low Impact / Low Complexity, such as any quick idea
- [ ] D. Low Impact / High Complexity, such as legacy integration

**Answer:** A

> [!TIP]
>
> **Why:** High Impact / Low Complexity items are the quick wins and come first. High Impact / High Complexity items are Phase 2. Low impact items are deprioritized.

### Question 8

A company has 50k leads weekly but follows up with only 20% during business hours. Which solution and actions fit best?

- [ ] A. Agentforce for Service with password reset flows
- [x] **B. Agentforce for Sales with email outreach, qualification scoring, and calendar booking** ✅
- [ ] C. Agentforce supporting employees with multi-system API calls
- [ ] D. Agentforce for Service with order lookup APIs

**Answer:** B

> [!TIP]
>
> **Why:** This is the Sales Coverage Gap scenario. The solution is Agentforce for Sales, and the target is a 5x coverage increase.

### Question 9

Representatives spend 5 minutes gathering data from different systems. Which solution and target does the unit give?

- [ ] A. Agentforce for Sales, 5x coverage
- [ ] B. Agentforce for Service, 60% deflection
- [x] **C. Agentforce supporting employees, 70% reduction in information gathering time** ✅
- [ ] D. Agentforce for Service, 70% CSAT increase

**Answer:** C

> [!TIP]
>
> **Why:** This is the Data Silo Nightmare scenario. Multi-system API calls and data synthesis target a 70% reduction in information gathering time.

### Question 10

Which question belongs to the Organizational dimension of the readiness assessment?

- [ ] A. Is the data clean?
- [ ] B. Are the workflows documented?
- [x] **C. Is there executive sponsorship, and who owns this?** ✅
- [ ] D. Is the team ready to adopt AI assistance?

**Answer:** C

> [!TIP]
>
> **Why:** Organizational readiness covers sponsorship and ownership. Data and licenses are Technical, documented workflows are Process, and adoption readiness is Cultural.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B, C, D |
| 5 | B |
| 6 | A, B |
| 7 | A |
| 8 | B |
| 9 | C |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Map Customer Needs to Agentforce 360 Capabilities](https://trailhead.salesforce.com/content/employee/modules/analyze-360-agentforce-architecture/map-customer-needs-to-agentforce-360-capabilities)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Analyze Agentforce 360 Architecture**](../README.md) · [⬅️ Previous **3️⃣ Conduct Technical Discovery and Requirement Gathering**](../03-conduct-technical-discovery-and-requirement-gathering/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
