# Architect an AI-Infused Semantic Layer

> [!NOTE]
>
> Section 1 of 4 · Module [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag) · original page: [Architect an AI-Infused Semantic Layer](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/architect-an-ai-infused-semantic-layer)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to expose unified Data 360 data to business users, analysts and AI agents through an AI-infused semantic layer. Tableau Next sits natively on Data 360 and queries it live using a zero-copy architecture, so no ETL pipelines or data copies are needed. Tableau Semantics adds a semantic model that translates technical objects into business terms and metrics, giving one source of truth for dashboards, Flows and Agentforce. You also learn to structure the model with dimension hierarchies and global filters, to separate scope from governance, and to anticipate query billing under Data Services Credits and Flex Credits. Pointing the model at pre-aggregated batch Calculated Insights keeps costs down.

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [↪️ Next **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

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

### 1. Integrate Data 360 with Tableau Next

- Unifying data into a Data Model Object (DMO) is not the end of the job. The data must also be made usable by business users, analysts and autonomous AI agents.
- The legacy approach was to build ETL pipelines that pushed raw tables into an external BI warehouse. This caused latency, security vulnerabilities and cryptic schemas for users.
- Tableau Next is a composable, AI-analytics experience that sits natively on top of Data 360. It uses Data 360's federated, zero-copy architecture.
- When a user requests a visualization, Tableau Next runs a live query against Data 360 without moving or copying the underlying data. Tableau Next query caching further optimizes performance.
- Data freshness depends on how often the underlying source data is updated. A batch Calculated Insight returns historical data processed on a schedule. A Real-Time Data Graph returns data reflecting sub-second customer events.
- Because data stays inside the Salesforce boundary, Data 360's trust and privacy controls are preserved.

### 2. Define Semantic Models

- Zero-copy solves data movement but not translation. Executives do not speak SQL and do not know what a name like `ssot_salesorder__dlm` means. LLMs and AI agents hallucinate when pointed at raw tables without context.
- Tableau Semantics is an AI-infused semantic layer that runs directly on Data 360. It acts as a universal translator, mapping Customer 360 Data Model objects into familiar, consistent business terms and metrics.
- A semantic model is a single source of truth. A metric such as Total Revenue or Customer Churn is defined once and used the same way in a Tableau dashboard, a Flow or a chat with Agentforce.
- Example: a sales director asks Agentforce 'What were my top campaigns last quarter?'. Tableau Next translates the prompt into a semantic query. The model knows which DMOs represent campaigns, how to calculate 'top' and how to filter for 'last quarter'. The result is accurate answers and visualizations that can be shared into workflows such as Slack.

### 3. Configure Global Filters and Dimension Hierarchies

- Dimensions categorize and describe data with qualitative data points, such as customer ID, product type or location.
- Dimension hierarchies define the drill-down paths users and AI agents follow. Example: Country > State > Branch > Loan Officer for Cumulus Financial. A user viewing 'Total Mortgages Originated' by Country can drill into Branch or Loan Officer without a new SQL query.
- A global filter applies a universal, non-overridable constraint to the data exposed by the semantic model. Example: `Policy_Status__c` EQUALS 'Active' in a 'Current Active Policies' model, so canceled or expired policies are never included, whether the user is a person or an AI agent.
- Scope vs. governance: global dimension filters define functional business boundaries and drill-down paths. They are not a security mechanism.
- To protect restricted or sensitive data, rely on Data 360 policy-based governance: role-based access control (RBAC), attribute-based access control (ABAC), row-level security (RLS) and dynamic data masking policies.

### 4. Anticipate Billing for Semantic Layers

- Zero-copy removes the storage cost of duplicating data into an external BI tool, but computation is not free.
- Every dashboard open, visualization interaction or analytical question to Agentforce makes Tableau Next send a query to Data 360.
- Under Data Services Credits (a legacy Data Services consumption contract), charges fall under the Data Queries usage type.
- Under Flex Credits, charges fall under the Data 360 Queries usage type on the Flex Credits consumption card.
- The number of records processed, and so the cost, depends on the query structure and the total number of records in the underlying Data 360 objects.
- Do not point the semantic model directly at massive, unaggregated DLOs, such as billions of raw clicks.
- Use batch Calculated Insights to pre-aggregate historical data. Point the semantic model at the summarized Calculated Insight Object (CIO) instead of a raw transaction log. This reduces rows processed per live query and keeps the layer fast and cost-effective.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Tableau Next | A composable, AI-analytics experience that sits natively on top of Data 360 and queries it live using zero-copy. |
| Zero-copy architecture | Federated access in which Tableau Next queries data in place in Data 360, with no ETL and no data copies. |
| Tableau Semantics | An AI-infused semantic layer on top of Data 360 that maps complex data objects into consistent business terms and metrics. |
| Semantic model | A definition of business metrics, dimensions and filters that acts as a single source of truth across dashboards, Flows and Agentforce. |
| Dimension hierarchy | A defined drill-down path, such as Country > State > Branch > Loan Officer. |
| Global filter | A universal, non-overridable constraint applied to the data exposed by a semantic model, such as `Policy_Status__c` = 'Active'. |
| Calculated Insight Object (CIO) | The summarized output of a Calculated Insight. A batch Calculated Insight pre-aggregates historical data and is a good target for a semantic model. |
| Real-Time Data Graph | A structure that returns data reflecting sub-second customer events. |
| Data Queries usage type | The billing usage type for orgs on a legacy Data Services consumption contract (Data Services Credits). |
| Data 360 Queries usage type | The billing usage type on the Flex Credits consumption card. |
| Data 360 policy-based governance | The controls that protect sensitive data: RBAC, ABAC, RLS and dynamic data masking. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain zero-copy and why it removes the need for ETL pipelines.
- [ ] State that data freshness depends on the source, and give the example of batch Calculated Insight vs Real-Time Data Graph.
- [ ] Describe what Tableau Semantics does and why it reduces AI hallucination.
- [ ] Describe the Agentforce 'top campaigns last quarter' example.
- [ ] Distinguish dimension hierarchies (drill-down paths) from global filters (non-overridable constraints).
- [ ] Name the governance tools for sensitive data: RBAC, ABAC, RLS and dynamic data masking.
- [ ] Match the billing usage types: Data Queries for Data Services Credits and Data 360 Queries for Flex Credits.
- [ ] Explain how to cut query cost by pointing the model at batch Calculated Insight Objects, not raw DLOs.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary architectural advantage of natively integrating Tableau Next with Data 360?

- [ ] A. It automatically builds a physical duplicate of the data warehouse in the external BI tool.
- [x] **B. It utilizes a zero-copy architecture to query massive datasets in place without moving or copying the data.** ✅
- [ ] C. It bypasses Data 360's trust boundary to allow public internet access to raw data.
- [ ] D. It converts structured relational databases into unstructured audio files.

**Answer:** B

> [!TIP]
>
> **Why:** Tableau Next runs live queries against Data 360 without moving or copying data. The other options describe duplication, a bypass of the trust boundary, or nonsensical conversion. The trust boundary is preserved, not bypassed.

### Question 2

How does Tableau Semantics prevent AI agents from hallucinating when querying Data 360?

- [x] **A. It maps complex data objects into familiar, consistent business terms and metrics, providing context for the AI.** ✅
- [ ] B. It permanently deletes any data that the AI cannot easily read.
- [ ] C. It strictly limits Agentforce to querying unstructured PDF files.
- [ ] D. It forces the business user to write exact SQL syntax into the chat window.

**Answer:** A

> [!TIP]
>
> **Why:** The semantic model translates technical objects into business terms and metrics, so the AI has context and does not guess. It does not delete data, limit agents to PDFs or require SQL.

### Question 3

Which statement best describes data freshness when querying through Tableau Next?

- [ ] A. Data is always real-time, whatever the source object.
- [x] **B. Freshness depends on how often the underlying source data is updated.** ✅
- [ ] C. Data is only as fresh as the last ETL pipeline run into the BI tool.
- [ ] D. Query caching guarantees data is refreshed hourly.

**Answer:** B

> [!TIP]
>
> **Why:** Queries are live, but freshness depends on the source. A batch Calculated Insight is historical and scheduled, while a Real-Time Data Graph reflects sub-second events. There is no ETL pipeline in this architecture.

### Question 4

What is the purpose of a global filter in a semantic model, such as `Policy_Status__c` EQUALS 'Active'?

- [x] **A. To apply a universal, non-overridable constraint on the data the model exposes.** ✅
- [ ] B. To define drill-down paths from Country to Loan Officer.
- [ ] C. To replace row-level security for sensitive data.
- [ ] D. To convert the model into a Calculated Insight.

**Answer:** A

> [!TIP]
>
> **Why:** Global filters set a constraint that users and AI agents cannot override. Drill-down paths are dimension hierarchies. Global filters define scope and are not a replacement for governance controls such as RLS.

### Question 5

Which are Data 360 policy-based governance mechanisms for protecting restricted or sensitive data? (Select all that apply.)

- [x] **A. Role-based access control (RBAC)** ✅
- [x] **B. Attribute-based access control (ABAC)** ✅
- [x] **C. Row-level security (RLS) and dynamic data masking** ✅
- [ ] D. Global dimension filters

**Answer:** A, B, C

> [!TIP]
>
> **Why:** RBAC, ABAC, RLS and dynamic data masking protect sensitive data. Global dimension filters only define functional business boundaries and are not a security mechanism.

### Question 6

A Cumulus Financial architect wants users to move from 'Total Mortgages Originated' by Country down to a Loan Officer without a new SQL query. What should they configure?

- [ ] A. A global filter
- [x] **B. A dimension hierarchy such as Country > State > Branch > Loan Officer** ✅
- [ ] C. A new ETL pipeline
- [ ] D. A Real-Time Data Graph

**Answer:** B

> [!TIP]
>
> **Why:** Dimension hierarchies define drill-down paths. A global filter restricts data and does not enable drilling. ETL pipelines are what zero-copy avoids.

### Question 7

An org uses Flex Credits. Under which usage type are Tableau Next queries to Data 360 charged?

- [ ] A. Data Queries
- [x] **B. Data 360 Queries** ✅
- [ ] C. Storage Duplication
- [ ] D. Segment Publishing

**Answer:** B

> [!TIP]
>
> **Why:** Flex Credits orgs are charged under the Data 360 Queries usage type on the Flex Credits consumption card. Data Queries is the usage type for legacy Data Services Credits.

### Question 8

What is the best way to reduce query credit consumption for a semantic model over billions of raw click records?

- [ ] A. Point the model directly at the raw DLO so all detail is available.
- [x] **B. Use batch Calculated Insights to pre-aggregate the data and point the model at the resulting CIO.** ✅
- [ ] C. Copy the data into an external BI warehouse.
- [ ] D. Remove all dimension hierarchies.

**Answer:** B

> [!TIP]
>
> **Why:** Cost depends on the number of records processed. Pre-aggregating with batch Calculated Insights greatly reduces rows scanned per live query. Querying raw DLOs is expensive, and copying data reintroduces the problems of ETL.

### Question 9

Which are true about billing for the semantic layer? (Select all that apply.)

- [x] **A. Zero-copy removes storage costs of duplicating data into an external BI tool.** ✅
- [x] **B. Opening a dashboard or asking Agentforce an analytical question sends a query to Data 360 that consumes credits.** ✅
- [ ] C. Computation for semantic queries is free.
- [x] **D. Cost depends on query structure and the number of records in the underlying objects.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Storage duplication is avoided, but each interaction triggers a billable query whose cost depends on records processed. Saying computation is free is false.

### Question 10

What does the semantic model give you when a metric such as Total Revenue is defined once?

- [ ] A. Different results in dashboards, Flows and Agentforce, depending on the tool
- [x] **B. The same definition used across Tableau dashboards, Flows and Agentforce, as a single source of truth** ✅
- [ ] C. A physical copy of the metric stored in each tool
- [ ] D. A requirement that each tool define its own calculation

**Answer:** B

> [!TIP]
>
> **Why:** The semantic model is a single, consistent source of truth for the whole Salesforce ecosystem, so one definition applies everywhere.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Architect an AI-Infused Semantic Layer](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/architect-an-ai-infused-semantic-layer)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [↪️ Next **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
