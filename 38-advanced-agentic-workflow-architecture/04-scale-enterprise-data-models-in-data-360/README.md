# Scale Enterprise Data Models in Data 360

> [!NOTE]
>
> Section 4 of 4 · Module [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture) · original page: [Scale Enterprise Data Models in Data 360](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/scale-enterprise-data-models-in-data-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to scale enterprise data models in Data 360 so Agentforce agents can act on trusted, well-structured data. It covers moving Data 360 from a system of record to a system of action, the three layers of the semantic layer (data, metadata, semantics), three calculated insight patterns, the pass-by-reference flow pattern, zero-copy federation with governance controls, and a troubleshooting table of common pitfalls (permissions, slow queries, authentication failures, sensitive data exposure).

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **3️⃣ Explore Advanced Context Engineering for Unstructured Data**](../03-explore-advanced-context-engineering-for-unstructured-data/README.md)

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

### 1. Data 360: From Record to Action

- Data 360 is the integrated CRM platform and single source of truth for an organization.
- Traditionally it was a system of record; an enterprise-scale Agentforce implementation makes it a system of action.
- Scaling this memory for global organizations requires a unified metadata framework.
- That framework means existing security rules, Apex code, and flows become agent actions immediately across every cloud in the ecosystem.

### 2. Architecting the Semantic Layer

- Agents rely on three layers of data maturity: data, metadata, and semantics.
- Data is the raw value, such as a number in a field.
- Metadata is the structure that defines the values, such as an opportunity amount.
- Semantics is the logic that gives meaning and business context, such as defining an opportunity as hot if the amount exceeds a threshold.
- A semantic layer lets the agent understand why data matters to the business, not just what the data is.
- The layer is powered by data model objects (DMOs) and data graphs, which enrich prompts with complex data relationships in real time.

### 3. Patterns for Calculated Insights

- Formula-based insights (deterministic) use clear business logic, for example 'If Revenue > $1M, then Tier = Enterprise'. Use them when no prediction is needed.
- AI-predicted insights (machine learning) use historical data analysis to predict outcomes, such as a churn risk category (high, medium, low) based on support sentiment and product usage.
- Real-time aggregation insights are used when an insight requires summing data across multiple systems, for example lifetime value = total revenue minus support costs.

### 4. Advanced Pattern: Pass-by-Reference

- Context variables are limited to primitive types like text or numbers, so design flows to pass by reference (IDs) rather than by value (full records).
- Use a split-output flow that provides two things at once: the Anchor and the Context.
- The Anchor (the ID) is a text-type variable strictly bound to a context variable such as `Session_Current_Id`. It creates a zero-ambiguity pipe so the agent never has to choose between multiple IDs.
- The Context (the SObject) is a full record or JSON string that gives the LLM 'color' to answer questions (for example 'The case status is New'). It is not bound to the ID variable.

### 5. Zero-Copy Federation and Governance

- Zero-copy federation lets Agentforce access external data from platforms like AWS, Snowflake, or Google Cloud without moving or copying it.
- It avoids the cost and risk of duplicating massive datasets and eliminates security and data residency risks, while giving the agent a multi-system view.
- Agent user profile: users must be assigned this specific profile to ensure proper access to data, flows, and prompts.
- Audit trails: every interaction is logged in Data 360 to meet compliance standards like HIPAA, SOX, or GDPR.
- Trust layer: configure data masking to protect sensitive information (PII) before it leaves the Salesforce boundary.

### 6. Troubleshooting Data 360 Pitfalls

- Profile Not Assigned: 'Insufficient Permissions' errors on Data 360 objects. Fix: assign the Agent user profile and grant read access to all relevant DMOs.
- Slow Data Queries: responses taking 10+ seconds. Fix: use data graphs to give the agent a flattened snapshot of the data in under 3 seconds.
- Auth Failures: 'Authentication Failed' errors for external data. Fix: reconfigure named credentials with correct OAuth scopes and enable automatic token refresh.
- Sensitive Data Exposure: agents seeing PII they should not. Fix: configure field-level security and use the Trust Layer for automatic data masking.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| System of action | What Data 360 becomes in an enterprise Agentforce implementation: not just storing records, but enabling agents to act on them. |
| Semantic layer | A layer made of data, metadata, and semantics that gives agents business meaning and context. |
| Semantics | The logic that provides meaning and business context, such as defining a hot opportunity by an amount threshold. |
| Data model object (DMO) | A Data 360 object that, together with data graphs, powers the semantic layer and enriches prompts. |
| Data graph | A structure that provides a flattened snapshot of complex data relationships, enriching prompts and speeding up queries (under 3 seconds). |
| Formula-based insight | A deterministic calculated insight using clear business logic. |
| AI-predicted insight | A machine-learning calculated insight that predicts outcomes from historical data, such as churn risk. |
| Real-time aggregation insight | A calculated insight that sums data across multiple systems, such as lifetime value. |
| Pass-by-reference | Passing IDs rather than full records, because context variables are limited to primitive types. |
| Anchor | A text variable bound to a context variable (such as `Session_Current_Id`) that carries the ID unambiguously. |
| Context (SObject) | A full record or JSON string given to the LLM for color, not bound to the ID variable. |
| Zero-copy federation | Accessing external data (AWS, Snowflake, Google Cloud) without moving or copying it. |
| Trust Layer | Salesforce layer where data masking is configured to protect PII before it leaves the Salesforce boundary. |
| Named credentials | Credentials used for external data access; must have correct OAuth scopes and automatic token refresh to avoid authentication failures. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Data 360 moves from system of record to system of action.
- [ ] Define data, metadata, and semantics with an example of each.
- [ ] Name the three calculated insight patterns and when to use each.
- [ ] Describe pass-by-reference and the Anchor vs Context outputs of a split-output flow.
- [ ] Explain what zero-copy federation is and its benefits.
- [ ] List the three governance safeguards: Agent user profile, audit trails, Trust Layer.
- [ ] Recall the four pitfalls with their symptoms and fixes.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary purpose of using a data graph when grounding an Agentforce agent?

- [ ] A. To encrypt customer data
- [x] **B. To flatten complex data relationships into a snapshot that enriches prompts with better context** ✅
- [ ] C. To replace the need for the Atlas Reasoning Engine.
- [ ] D. To visualize the agent’s conversation history for end users

**Answer:** B

> [!TIP]
>
> **Why:** Data graphs give the agent a flattened snapshot of complex relationships, enriching prompts with context and speeding queries. They don't encrypt data, replace the reasoning engine, or visualize conversations.

### Question 2

A global organization needs to provide its AI agents with real-time access to massive datasets stored in AWS and Snowflake. To minimize data residency risks and avoid the cost of duplicating data into Salesforce, which architectural approach should be implemented?

- [ ] A. Implement standard retrieval-augmented generation (RAG) to manually sync and store external text snippets in the Salesforce vector database.
- [x] **B. Use zero-copy federation to allow Agentforce to access external data platforms without moving or copying the underlying datasets.** ✅
- [ ] C. Utilize AI-assisted extraction to parse external technical manuals and store the resulting metadata in local data model objects.
- [ ] D. Configure formula-based insights to calculate and replicate external record values into the Salesforce system of record.

**Answer:** B

> [!TIP]
>
> **Why:** Zero-copy federation accesses external data in place, avoiding duplication cost and residency risk. The other options all copy or store data in Salesforce.

### Question 3

Which option correctly maps the three layers of the semantic layer?

- [ ] A. Data = structure, metadata = raw values, semantics = logic
- [x] **B. Data = raw values, metadata = structure defining them, semantics = business meaning and logic** ✅
- [ ] C. Data = business logic, metadata = raw values, semantics = structure
- [ ] D. Data = DMOs, metadata = data graphs, semantics = flows

**Answer:** B

> [!TIP]
>
> **Why:** Data is raw values (a number in a field), metadata is the structure (opportunity amount), and semantics is the logic giving business meaning (hot if above a threshold).

### Question 4

Which calculated insight pattern fits the rule 'If Revenue > $1M, then Tier = Enterprise'?

- [ ] A. AI-predicted insight
- [ ] B. Real-time aggregation insight
- [x] **C. Formula-based insight** ✅
- [ ] D. Zero-copy insight

**Answer:** C

> [!TIP]
>
> **Why:** Formula-based insights are deterministic, using clear business logic where no prediction is needed.

### Question 5

Which scenarios call for a real-time aggregation insight or an AI-predicted insight? Select all that apply.

- [x] **A. Calculating lifetime value by subtracting support costs from total revenue across systems** ✅
- [x] **B. Predicting a churn risk category from support sentiment and product usage** ✅
- [ ] C. Assigning a tier based on a fixed revenue threshold
- [ ] D. Masking PII before it leaves Salesforce

**Answer:** A, B

> [!TIP]
>
> **Why:** Lifetime value across systems is real-time aggregation; churn risk is an AI-predicted insight. A fixed threshold is formula-based, and masking is a Trust Layer feature.

### Question 6

Why should flows pass IDs (by reference) rather than full records to context variables?

- [x] **A. Context variables are limited to primitive types such as text or numbers** ✅
- [ ] B. IDs are encrypted automatically
- [ ] C. Full records cannot be stored in Salesforce
- [ ] D. Flows cannot return SObjects

**Answer:** A

> [!TIP]
>
> **Why:** Context variables only support primitive types, so the ID is bound as text; the full record goes in a separate unbound output for context.

### Question 7

In a split-output flow, what is the role of the 'Anchor'?

- [ ] A. A full JSON record that gives the LLM color
- [x] **B. A text variable strictly bound to a context variable such as `Session_Current_Id`, creating a zero-ambiguity pipe** ✅
- [ ] C. A named credential for external data
- [ ] D. A data graph snapshot

**Answer:** B

> [!TIP]
>
> **Why:** The Anchor is the ID bound to a context variable so the agent never has to choose between multiple IDs. The Context output is the unbound SObject/JSON.

### Question 8

Users get 'Insufficient Permissions' errors when accessing Data 360 objects. What is the fix?

- [ ] A. Enable automatic token refresh
- [ ] B. Use data graphs
- [x] **C. Assign the Agent user profile and grant read access to all relevant DMOs** ✅
- [ ] D. Configure data masking in the Trust Layer

**Answer:** C

> [!TIP]
>
> **Why:** This symptom indicates the profile isn't assigned; assign the Agent user profile and grant read access to relevant DMOs.

### Question 9

Agent responses take 10+ seconds on data queries. What is the recommended fix?

- [x] **A. Use data graphs to provide a flattened snapshot in under 3 seconds** ✅
- [ ] B. Reconfigure OAuth scopes
- [ ] C. Add field-level security
- [ ] D. Duplicate external data into Salesforce

**Answer:** A

> [!TIP]
>
> **Why:** Data graphs provide a flattened snapshot that responds in under 3 seconds. The other options address auth, security, or add duplication.

### Question 10

'Authentication Failed' errors appear for external data. What should you do?

- [x] **A. Reconfigure named credentials with correct OAuth scopes and enable automatic token refresh** ✅
- [ ] B. Assign the Agent user profile
- [ ] C. Enable audit trails
- [ ] D. Create a formula-based insight

**Answer:** A

> [!TIP]
>
> **Why:** Auth failures are fixed by correcting named credentials' OAuth scopes and enabling automatic token refresh.

### Question 11

Which controls help protect sensitive data and meet compliance at scale? Select all that apply.

- [x] **A. Trust Layer data masking for PII** ✅
- [x] **B. Audit trails logging every interaction in Data 360** ✅
- [x] **C. Field-level security** ✅
- [ ] D. Disabling the Agent user profile

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Masking, audit trails (HIPAA, SOX, GDPR), and field-level security all safeguard data. Agent users must be assigned the Agent user profile, so disabling it is wrong.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A, B |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A |
| 10 | A |
| 11 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Scale Enterprise Data Models in Data 360](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/scale-enterprise-data-models-in-data-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **3️⃣ Explore Advanced Context Engineering for Unstructured Data**](../03-explore-advanced-context-engineering-for-unstructured-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
