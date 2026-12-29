# Use Complex Solution Blueprints for Global Industries

> [!NOTE]
>
> Section 2 of 3 · Module [Value Engineering and the Agentic Enterprise Roadmap](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap) · original page: [Use Complex Solution Blueprints for Global Industries](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/use-complex-solution-blueprints-for-global-industries)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to use solution blueprints to position Agentforce for complex, regulated, global industries. Enterprise buyers distrust generic sandbox demos because their environments are complex, legacy-heavy and compliance-bound. A solution blueprint (architecture diagrams, data flow diagrams, compliance mapping and a phased roadmap) shifts the conversation from a product pitch to a strategic solution that fits the buyer's reality. You will review industry blueprints for Healthcare (Patient 360), Financial Services (Compliant Advisor) and Manufacturing (Asset-Centric). You will also review a global pharma clinical trials example, the steps to build a blueprint, and how to answer common objections. The learning objectives are to architect multi-region agentic solutions that respect data residency, align industry schemas (such as FHIR or BIAN) with the Agentforce grounding layer, and design a Global-to-Local blueprint for deploying agents across diverse business units.

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [⬅️ Previous **1️⃣ Quantify Strategic Transformation with Flex Credits**](../01-quantify-strategic-transformation-with-flex-credits/README.md) · [↪️ Next **3️⃣ Frame the Shift from Systems of Record to Systems of Action**](../03-frame-the-shift-from-systems-of-record-to-systems-of-action/README.md)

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

### 1. Why blueprints beat generic demos

- Agents must work within an industry's specific constraints, data models and compliance standards. Enterprise buyers look for outcomes that align with their sector.
- The generic demo trap: a sandbox demo makes buyers feel their problems are more complex (perceived simplicity). They also point to legacy constraints (decades of legacy systems and siloed data). They doubt integration with their stack, such as Epic EHR, SAP or Oracle. They are skeptical of timelines and often assume integration takes years.
- A solution blueprint is the architectural scaffolding for high-value implementations. It moves the conversation from a product pitch to a strategic solution.

### 2. Components of a successful blueprint

- Architecture diagrams: show how Agentforce connects to existing systems such as SAP or MuleSoft.
- Data flow diagrams: show how records and transactions move through the Einstein Trust Layer.
- Compliance mapping: documents how the solution meets regulations such as HIPAA, SOX or GDPR.
- Phased roadmaps: realistic milestones, for example a 3-month pilot followed by a 6-month multi-cloud expansion.

### 3. Healthcare: Patient 360 blueprint

- Problem: siloed EHR data while maintaining HIPAA compliance.
- Blueprint: use Data 360 Zero-Copy Federation to view patient records in systems like Epic or Cerner without moving the data. Ground the agent in Health Cloud objects to automate tasks such as appointment scheduling.
- Value: reduces clinician burnout by automating administrative tasks, and supports data residency through the Einstein Trust Layer.

### 4. Financial Services: Compliant Advisor blueprint

- Problem: wealth management firms handle high-volume inquiries within strict SOX and GDPR guardrails.
- Blueprint: use Agent Script to create deterministic gates for identity verification. Connect to legacy banking systems with MuleSoft for real-time balance checks.
- Value: transforms a support center into a revenue generator by enabling straight-through processing for financial products (autonomous completion of tasks without human intervention, which reduces operational cost).

### 5. Manufacturing: Asset-Centric blueprint

- Problem: servicing complex machinery across global sites with varying telemetry data.
- Blueprint: integrate IoT signals directly into Data 360. When a machine reports a fault, the agent checks warranty status, references parts manuals and creates a work order.
- Value: minimizes downtime and improves field service efficiency through proactive, data-driven reasoning.

### 6. Real-world pattern: global pharma clinical trials agent

- Before: research coordinators toggled between three separate systems to find protocol documents and patient eligibility data.
- Architecture: Agentforce 360 is the brain (orchestrates reasoning). Data 360 is the memory (harmonizes trial data and patient records into a unified semantic layer). MuleSoft is the nerves (securely connects legacy Clinical Trial Management Systems, CTMS, to Salesforce).
- Roadmap: Phase 1 (months 1-3) pilot patient eligibility queries. Phase 2 (months 4-6) integrate protocol document retrieval. Phase 3 (months 7-12) enable adverse event reporting and nightly compliance scans.
- Result: 60% reduction in query resolution time, and 100% FDA audit compliance because the agent uses the Session Trace Data Model for an audit trail.

### 7. How to build an industry solution blueprint

- 1. Map the current architecture: existing systems, data formats (such as HL7 or IDOC) and compliance requirements.
- 2. Identify data sources: inventory the objects the agent must query, such as Account, Asset or custom IoT objects.
- 3. Design the diagram: visualize data flow from the user query through Data 360 and MuleSoft to the final response.
- 4. Create a compliance mapping table showing how features such as PII masking or reasoning tracing meet specific regulations.
- 5. Define a phased roadmap with achievable milestones and clear success criteria for each phase.
- 6. Build a cost model: use Flex Credits to show projected costs and compare them to the baseline cost of human labor and legacy maintenance.

### 8. Compliance mapping table

- HIPAA, PII protection: Trust Layer PII Masking.
- HIPAA, audit trails: Session Trace Data Model (STDM).
- SOX, financial data integrity: Zero-Copy Architecture.
- GDPR, data residency: Hyperforce regional data storage.
- FDA 21 CFR Part 11, electronic signatures: reasoning traceability plus tamper-proof logs.

### 9. Handling common objections

- 'This looks too complex': focus on the phased approach. Phase 1 is a simple 90-day pilot to prove value.
- 'Legacy integration always fails': highlight MuleSoft's pre-built connectors for SAP and Oracle. Data 360 caching means agents don't need to hit slow legacy systems in real time.
- 'We aren't sure this meets compliance': use the compliance mapping table to show how the Trust Layer handles PII and audit trails.
- 'Your timeline is too aggressive': Phase 1 uses out-of-the-box features in Agentforce Service, which reduces custom code.
- 'No one in our industry is doing this': share reference stories of customers in their sector already in production, and emphasize the early-adopter competitive advantage.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Solution blueprint | Architectural scaffolding for high-value implementations, made up of architecture diagrams, data flow diagrams, compliance mapping and a phased roadmap. |
| Generic demo trap | The failure of sandbox demos with enterprise buyers, who see them as too simple, ignoring legacy systems, integration needs and realistic timelines. |
| Data 360 Zero-Copy Federation | Capability that lets you view records in external systems (such as Epic or Cerner) without moving or copying the data. |
| Einstein Trust Layer | The layer through which records and transactions flow. It handles PII masking and supports data residency and compliance. |
| Agent Script | Used in the Financial Services blueprint to create deterministic gates, such as identity verification. |
| Straight-through processing | Autonomous completion of financial product tasks without human intervention, turning a support center into a revenue generator. |
| Session Trace Data Model (STDM) | Data model that provides the audit trail of agent sessions, supporting HIPAA audit trails and FDA audit compliance. |
| Hyperforce regional data storage | Agentforce capability mapped to GDPR data residency. |
| MuleSoft | The 'nerves' of the architecture. It connects legacy systems (SAP, Oracle, CTMS, banking systems) to Salesforce and has pre-built connectors. |
| Flex Credits | Pricing used in the cost model to project costs and compare them against human labor and legacy maintenance baselines. |
| Compliance mapping table | Table linking each regulation and requirement to the Agentforce capability that meets it. |
| Global-to-Local blueprint | Blueprint approach for deploying agents across diverse business units and regions while respecting local data residency. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why generic sandbox demos fail with enterprise buyers (four reasons).
- [ ] List the four components of a solution blueprint.
- [ ] Describe the Healthcare, Financial Services and Manufacturing blueprints and their value.
- [ ] Recall the pharma architecture (brain, memory, nerves), its three-phase roadmap and its results (60%, 100% FDA audit compliance).
- [ ] Recite the six steps to build a blueprint.
- [ ] Match regulations to Agentforce capabilities (PII Masking, STDM, Zero-Copy, Hyperforce, reasoning traceability).
- [ ] Give the response to each of the five common objections.
- [ ] Explain Zero-Copy Federation versus copying or syncing data.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary business advantage of straight-through processing in the Financial Services blueprint?

- [ ] A. It primarily enhances the user interface by organizing and structuring the transcript for compliance review by the legal team.
- [x] **B. It allows for autonomous completion of financial tasks (like loan status updates) without human intervention, reducing operational costs.** ✅
- [ ] C. It increases the need for supervisors to audit the Agent Script process and manually approve every step for fraud detection, raising compliance expenses.
- [ ] D. It is limited to batch processing of legacy data and is only executable when the core banking system is not actively being accessed by human advisors.

**Answer:** B

> [!TIP]
>
> **Why:** Straight-through processing lets the agent complete financial tasks autonomously without human intervention, which cuts operational cost and turns a support center into a revenue generator. The other options describe UI organization, added manual approvals, or batch-only processing, none of which is the benefit.

### Question 2

A healthcare provider wants to automate appointment scheduling. To maintain HIPAA/data residency, patient records in the external electronic health record (EHR) system are accessible but not stored in Salesforce. Which architectural pattern achieves this?

- [ ] A. Configure an Inbound Automation API to copy patient data into a staging environment for the Large Language Model (LLM) to process.
- [x] **B. Use Data 360 Zero-Copy Federation to view external patient records without moving data and ground the agent in Health Cloud objects.** ✅
- [ ] C. Create a custom MuleSoft connector to synchronize all EHR patient history into the Data 360 vector database for persistent storage.
- [ ] D. Assign the Agent User Profile to an external LLM provider to allow the model to directly query the Epic EHR database.

**Answer:** B

> [!TIP]
>
> **Why:** The Patient 360 blueprint uses Zero-Copy Federation to view records in Epic or Cerner without moving them, and grounds the agent in Health Cloud objects. Copying or synchronizing data moves it, and letting an external LLM query the EHR directly bypasses the Trust Layer.

### Question 3

Which of the following is NOT a reason enterprise buyers reject generic sandbox demos?

- [ ] A. Perceived simplicity compared to their problems
- [ ] B. Legacy constraints and siloed data
- [ ] C. Integration doubt about their specific stack
- [x] **D. Agentforce cannot be used outside a sandbox** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit lists perceived simplicity, legacy constraints, integration doubt and timeline skepticism. The claim that Agentforce cannot be used outside a sandbox is not among them.

### Question 4

Which regulation requirement is mapped to Hyperforce regional data storage?

- [x] **A. GDPR data residency** ✅
- [ ] B. HIPAA audit trails
- [ ] C. SOX financial data integrity
- [ ] D. FDA 21 CFR Part 11 electronic signatures

**Answer:** A

> [!TIP]
>
> **Why:** Hyperforce regional data storage addresses GDPR data residency. HIPAA audit trails map to STDM, SOX integrity to Zero-Copy Architecture, and Part 11 to reasoning traceability plus tamper-proof logs.

### Question 5

In the global pharma clinical trials pattern, what role does MuleSoft play?

- [ ] A. The brain that orchestrates reasoning
- [ ] B. The memory that harmonizes data into a semantic layer
- [x] **C. The nerves that securely connect legacy CTMS to Salesforce** ✅
- [ ] D. The audit trail data model

**Answer:** C

> [!TIP]
>
> **Why:** Agentforce 360 is the brain, Data 360 is the memory, and MuleSoft is the nerves connecting legacy CTMS systems. STDM provides the audit trail.

### Question 6

Which are components of a successful solution blueprint? (Select all that apply.)

- [x] **A. Architecture diagrams** ✅
- [x] **B. Data flow diagrams** ✅
- [x] **C. Compliance mapping** ✅
- [x] **D. Phased roadmaps** ✅
- [ ] E. A generic sandbox demo script

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** A blueprint includes architecture diagrams, data flow diagrams, compliance mapping and phased roadmaps. A generic demo is what the blueprint approach replaces.

### Question 7

A buyer says, 'Your timeline is too aggressive.' What is the recommended response?

- [ ] A. Offer a discount through Flex Credits
- [x] **B. Explain that Phase 1 uses out-of-the-box Agentforce Service features, reducing custom code** ✅
- [ ] C. Skip the pilot and go straight to full deployment
- [ ] D. Say that Zero-Copy Federation removes the need for a timeline

**Answer:** B

> [!TIP]
>
> **Why:** Phase 1 relies on out-of-the-box features in Agentforce Service, which lowers the need for custom code and so supports the short timeline.

### Question 8

In the Manufacturing Asset-Centric blueprint, what happens when a machine reports a fault?

- [x] **A. The agent checks warranty status, references parts manuals and creates a work order** ✅
- [ ] B. The agent verifies identity with an Agent Script gate
- [ ] C. The agent copies telemetry into the EHR system
- [ ] D. The agent schedules an appointment in Health Cloud

**Answer:** A

> [!TIP]
>
> **Why:** IoT signals feed Data 360, so the agent can proactively check warranty status, consult parts manuals and create a work order, which minimizes downtime.

### Question 9

What is the purpose of the cost model step when building a blueprint?

- [x] **A. To project costs with Flex Credits and compare them to the baseline cost of human labor and legacy maintenance** ✅
- [ ] B. To list HL7 and IDOC data formats
- [ ] C. To map PII masking to HIPAA
- [ ] D. To define phase success criteria

**Answer:** A

> [!TIP]
>
> **Why:** The cost model uses Flex Credits to show projected costs against the baseline of human labor and legacy maintenance. The other options belong to other steps.

### Question 10

Which phase of the pharma roadmap enables adverse event reporting and nightly compliance scans?

- [ ] A. Phase 1 (months 1-3)
- [ ] B. Phase 2 (months 4-6)
- [x] **C. Phase 3 (months 7-12)** ✅
- [ ] D. It was not part of the roadmap

**Answer:** C

> [!TIP]
>
> **Why:** Phase 1 piloted patient eligibility queries and Phase 2 added protocol document retrieval. Phase 3 (months 7-12) added adverse event reporting and nightly compliance scans.

### Question 11

A buyer worries that legacy integration always fails. Which points from the unit address this? (Select all that apply.)

- [x] **A. MuleSoft pre-built connectors for SAP and Oracle** ✅
- [x] **B. Data 360 caching so agents don't hit slow legacy systems in real time** ✅
- [ ] C. Rip-and-replace of all legacy systems in Phase 1
- [ ] D. Reference stories of customers already in production

**Answer:** A, B

> [!TIP]
>
> **Why:** The recommended answer cites MuleSoft pre-built connectors and Data 360 caching. Rip-and-replace is not suggested. Reference stories answer the 'no one in our industry is doing this' objection.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | D |
| 4 | A |
| 5 | C |
| 6 | A, B, C, D |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | C |
| 11 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Complex Solution Blueprints for Global Industries](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/use-complex-solution-blueprints-for-global-industries)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [⬅️ Previous **1️⃣ Quantify Strategic Transformation with Flex Credits**](../01-quantify-strategic-transformation-with-flex-credits/README.md) · [↪️ Next **3️⃣ Frame the Shift from Systems of Record to Systems of Action**](../03-frame-the-shift-from-systems-of-record-to-systems-of-action/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
