# Connect Data from Anywhere

> [!NOTE]
>
> Section 2 of 4 · Module [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals) · original page: [Connect Data from Anywhere](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/connect-data-from-anywhere)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the connect stage of Data 360, the first step in building a trusted data foundation. In this stage Data 360 removes data silos by connecting data from anywhere: Salesforce orgs, external cloud platforms and legacy systems. It can do this in real time or in batches, and it handles both structured data (rows and columns) and unstructured data (PDFs, emails, audio). You learn the strategic value of unifying these data types, including grounding AI, semantic search and team-level efficiency gains. You also learn the three connect pillars (broad connectivity, zero copy, and unstructured and real-time ingestion) and why zero-copy data matters for cost and freshness.

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Explore How Data 360 Works**](../01-explore-how-data-360-works/README.md) · [↪️ Next **3️⃣ Harmonize and Unify Data**](../03-harmonize-and-unify-data/README.md)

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

### 1. The connect stage

- Connect is the first step in Data 360. It eliminates data silos and creates a trusted data foundation.
- Data can come from internal Salesforce orgs, external cloud platforms or legacy systems, in real time or in batches.
- It supports structured data (rows and columns, transactions, CRM records) and unstructured data (PDFs, emails, audio, chats). This gives analytics, automation and AI agents the raw material they need.
- Data 360 should be positioned as an integration and federation layer that accesses data where it lives. It is not another central data warehouse that replaces existing data investments.

### 2. Strategic value: trusted context across structured and unstructured data

- Structured data includes transactions, purchase history and CRM records. Unstructured data includes PDF contracts, email threads, chat transcripts and audio.
- Unified profiles act as a dynamic system of reference that links records across the tech stack. They do not create a rigid, redundant golden record, and they preserve source data integrity.
- Human reps and Agentforce agents get trusted enterprise context. This combines transactional history with relationship sentiment, past service interactions and institutional knowledge.

### 3. Strategic value: grounding AI and semantic search

- Data 360 uses retrieval augmented generation (RAG) to retrieve relevant unstructured data, such as emails and contracts, and combine it with structured records. This grounds AI in your business data rather than generic public data.
- Grounding reduces AI hallucinations and makes automated responses accurate, relevant and trusted.
- Semantic search understands meaning and context. Traditional search only matches exact keywords, like Control+F.
- Example: a search for 'billing dispute' surfaces emails that say 'wrong charge' or 'incorrect invoice'.

### 4. Operational efficiency across teams

- Sales: analyze recorded calls and emails for competitive insights, or automate lead scoring based on conversation context.
- Service: analyze chat logs to find recurring product issues, or proactively send repair recommendations based on patterns in assets.
- Marketing: identify trends in survey feedback to build campaigns that respond to current customer sentiment.

### 5. Zero-copy access: efficiency and cost

- Zero copy lets businesses query structured and unstructured data directly in external platforms such as Snowflake, Databricks, Google BigQuery and Amazon Redshift. They don't have to copy the data into Salesforce.
- Traditional approaches used complex ETL (extract, transform, load) pipelines that are slow and costly and create redundant silos.
- Zero copy eliminates those ETL pipelines and reduces storage redundancy. It also ensures the business acts on the most current data in the source system.
- No data movement: data stays in the customer's warehouse or lake, which preserves their security, governance and storage models.
- Live, federated queries: Data 360 queries the external platform directly and retrieves only the necessary records.
- Customers get more from existing cloud data investments without duplicate storage costs or brittle migration pipelines. This is a major competitive differentiator.

### 6. Pillar 1: Broad connectivity

- A data stream is the configuration object that defines how, when and what data enters Data 360.
- There are over 275 prebuilt connectors, so no complex custom code is needed.
- Retailer example: Service Cloud supplies support tickets through the CRM connector. Amazon S3 supplies 10 years of historical purchases (batch). A mobile app streams real-time views and clicks through the Mobile SDK.
- Salesforce ecosystem: Salesforce CRM (Sales and Service Cloud), Marketing Cloud Engagement, B2C Commerce and Marketing Cloud Personalization. Starter bundles automatically map common datasets, like email engagement or service cases, to the data model.
- Cloud storage and apps: Amazon S3, Google Cloud Storage, Microsoft Azure, plus mobile apps and websites for capturing behavior.
- MuleSoft and APIs: the MuleSoft Anypoint Connector and ingestion APIs handle legacy systems and custom sources.

### 7. Pillar 3: Unstructured and real-time data for AI

- Unstructured content includes PDF contracts, emails, audio recordings, support chats and knowledge articles. Data 360 either ingests the files or references them directly in external storage.
- Making this content searchable grounds Agentforce agents, powers automated flows and drives visual analytics in Tableau.
- Streaming ingestion captures events such as a mobile app click or a website view in near real time. This triggers immediate reactions instead of waiting for batch updates.
- Example: a customer browsing for help with a recent purchase. Data 360 has the order and product details plus live clicks. The system can trigger a popup chat or place the customer in a real-time segment.

### 8. Why this matters to the customer

- Reduces costs: zero copy minimizes expensive, complex ETL.
- Accelerates AI: unstructured data such as PDFs and emails makes agents more intelligent and accurate.
- Holistic view: all data is accessible in one place, whether it lives in a legacy ERP system, a Snowflake warehouse or a mobile app.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Connect stage | The first step in Data 360, where data from anywhere is connected to eliminate silos and build a trusted data foundation. |
| Structured data | Traditional rows-and-columns data such as transactions, purchase history and CRM records. |
| Unstructured data | Content such as PDFs, emails, audio, chat transcripts and knowledge articles. |
| Zero copy | Querying data directly in external platforms such as Snowflake, Databricks, BigQuery or Redshift without copying or moving it into Salesforce. |
| ETL | Extract, transform, load: pipelines that copy data between systems. They are slow and costly and create redundant data. |
| Data stream | The configuration object that defines how, when and what data enters Data 360. |
| Prebuilt connectors | More than 275 ready-made connectors that bring data into Data 360 without custom code. |
| Starter bundles | Bundles that automatically map common datasets, like email engagement or service cases, to the data model. |
| Retrieval augmented generation (RAG) | A process that retrieves relevant unstructured data and combines it with structured records to ground AI in business data. |
| Semantic search | Search based on the meaning and context of content, not exact keyword matches. |
| Streaming ingestion | Capturing events such as clicks or views in near real time to trigger immediate reactions. |
| MuleSoft Anypoint Connector | A connector used for legacy systems or custom data sources, alongside ingestion APIs. |
| Federated query | A live query that Data 360 sends to an external platform to retrieve only the necessary records. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why the connect stage is the first step and what it achieves.
- [ ] I can contrast structured and unstructured data and give examples of each.
- [ ] I can explain how RAG and semantic search improve AI accuracy and search.
- [ ] I can describe benefits of Data 360 for Sales, Service and Marketing.
- [ ] I can define zero copy and name platforms it works with (Snowflake, Databricks, BigQuery, Redshift).
- [ ] I can explain why zero copy avoids ETL, redundancy and stale data.
- [ ] I can define a data stream and the three connector categories (Salesforce ecosystem, cloud storage and apps, MuleSoft and APIs).
- [ ] I can explain streaming ingestion and give a real-time example.
- [ ] I can summarize why the connect stage matters to customers: lower costs, faster AI and a holistic view.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary benefit of combining structured data (like transactions) with unstructured data (like emails and chat logs) in Data 360?

- [ ] A. It converts all PDF documents into traditional database rows and columns.
- [ ] B. It allows AI agents to ignore transaction history and focus only on sentiment.
- [x] **C. It creates a holistic view that combines customer history with the context of their communications.** ✅
- [ ] D. It restricts data access to only the Sales team to prevent security breaches.

**Answer:** C

> [!TIP]
>
> **Why:** Combining both types gives reps and agents trusted enterprise context: transactional history plus sentiment and past interactions. Data 360 does not convert PDFs into rows. Agents use both kinds of data, not sentiment alone. Access is not restricted to Sales.

### Question 2

How does zero-copy data allow Data 360 to access data from external platforms like Snowflake or Databricks?

- [x] **A. It queries the data directly from the external platform without physically moving or copying it.** ✅
- [ ] B. It uses complex ETL pipelines to copy the data into Salesforce nightly.
- [ ] C. It requires the external platform to export data into CSV files for manual upload.
- [ ] D. It permanently moves the original data out of the external platform and into Data 360.

**Answer:** A

> [!TIP]
>
> **Why:** Zero copy uses live, federated queries against the source, where the data stays. The other options describe ETL, manual export or migration, which zero copy is designed to avoid.

### Question 3

What is a data stream in Data 360?

- [ ] A. A real-time chat window shown to customers
- [x] **B. The configuration object that defines how, when and what data enters Data 360** ✅
- [ ] C. A Snowflake warehouse table
- [ ] D. A report showing ingestion costs

**Answer:** B

> [!TIP]
>
> **Why:** A data stream is the configuration object for ingestion. It defines how, when and what data comes in.

### Question 4

Which technique does Data 360 use to ground AI in your specific business data, reducing hallucinations?

- [x] **A. Retrieval augmented generation (RAG)** ✅
- [ ] B. Nightly ETL batch copying
- [ ] C. Manual golden-record creation
- [ ] D. Control+F keyword matching

**Answer:** A

> [!TIP]
>
> **Why:** RAG retrieves relevant unstructured data and combines it with structured records, so AI answers draw on your data rather than generic public data.

### Question 5

A service rep searches for 'billing dispute' and gets emails mentioning 'wrong charge' and 'incorrect invoice'. Which capability makes this possible?

- [ ] A. Exact keyword search
- [x] **B. Semantic search** ✅
- [ ] C. Zero-copy ETL
- [ ] D. Starter bundles

**Answer:** B

> [!TIP]
>
> **Why:** Semantic search understands meaning and context. Exact keyword search would miss emails that never use the word 'dispute'.

### Question 6

Which are benefits of zero-copy access? (Select all that apply.)

- [x] **A. Eliminates the need for complex, expensive ETL pipelines** ✅
- [x] **B. Reduces storage redundancy** ✅
- [x] **C. Ensures the business acts on the most current data in the source system** ✅
- [ ] D. Requires moving all data into Salesforce storage first

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Zero copy avoids ETL, duplicate storage and stale data. It does not require moving data into Salesforce.

### Question 7

Which connection method suits a legacy system or custom data source?

- [ ] A. Starter bundles for Marketing Cloud
- [x] **B. The MuleSoft Anypoint Connector and ingestion APIs** ✅
- [ ] C. Only the Mobile SDK
- [ ] D. Amazon S3 connector only

**Answer:** B

> [!TIP]
>
> **Why:** MuleSoft Anypoint Connector and ingestion APIs cover legacy and custom sources so no data is left behind.

### Question 8

In the retailer example, which source streams real-time product views and clicks?

- [ ] A. Service Cloud via the CRM connector
- [ ] B. Amazon S3
- [x] **C. Mobile App via the Mobile SDK** ✅
- [ ] D. Snowflake via zero copy

**Answer:** C

> [!TIP]
>
> **Why:** The mobile app streams real-time events using the Mobile SDK. Service Cloud supplies tickets and S3 supplies historical purchases.

### Question 9

How should Data 360 be positioned when talking to enterprise buyers?

- [ ] A. As another central data warehouse that replaces existing data investments
- [x] **B. As an integration and federation layer that accesses data where it lives without duplication** ✅
- [ ] C. As a tool for structured data only
- [ ] D. As an ETL replacement that copies data nightly

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 is an integration and federation layer, not a replacement warehouse. It works with unstructured data too, and zero copy avoids copying.

### Question 10

What does streaming ingestion enable?

- [x] **A. Capturing events like app clicks in near real time to trigger immediate reactions** ✅
- [ ] B. Only weekly batch loads
- [ ] C. Converting PDFs into tables
- [ ] D. Replacing all connectors

**Answer:** A

> [!TIP]
>
> **Why:** Streaming ingestion captures time-sensitive events in near real time instead of waiting for batch updates.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, C |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Connect Data from Anywhere](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/connect-data-from-anywhere)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **1️⃣ Explore How Data 360 Works**](../01-explore-how-data-360-works/README.md) · [↪️ Next **3️⃣ Harmonize and Unify Data**](../03-harmonize-and-unify-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
