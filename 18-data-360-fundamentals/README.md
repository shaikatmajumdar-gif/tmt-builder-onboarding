# Data 360 Fundamentals

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals) · 4 sections · 40 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣7️⃣ The Business Data Problem and Strategic Value of Data 360**](../17-the-business-data-problem-and-strategic-value-of-data-360/README.md) · [↪️ Next **1️⃣9️⃣ Analyze Agentforce 360 Architecture**](../19-analyze-agentforce-360-architecture/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Explore How Data 360 Works](01-explore-how-data-360-works/README.md) · 10 questions
   - This unit explains how Data 360 turns fragmented data into unified action. Data 360 organizes and unifies data across Salesforce and external sources. It is the heart of the Customer 360 platform. It ingests messy data, cleans it up, works out who it belongs to, and sends it out to power Marketing Cloud, Sales Cloud, Service Cloud and the wider enterprise ecosystem. Data moves through three stages: Connect, Harmonize and unify, and Analyze and act. Data 360 handles both streaming and batch data. By the end of this unit you should be able to name the three stages and describe the features that belong to each one.
2. [2️⃣ Connect Data from Anywhere](02-connect-data-from-anywhere/README.md) · 10 questions
   - This unit covers the connect stage of Data 360, the first step in building a trusted data foundation. In this stage Data 360 removes data silos by connecting data from anywhere: Salesforce orgs, external cloud platforms and legacy systems. It can do this in real time or in batches, and it handles both structured data (rows and columns) and unstructured data (PDFs, emails, audio). You learn the strategic value of unifying these data types, including grounding AI, semantic search and team-level efficiency gains. You also learn the three connect pillars (broad connectivity, zero copy, and unstructured and real-time ingestion) and why zero-copy data matters for cost and freshness.
3. [3️⃣ Harmonize and Unify Data](03-harmonize-and-unify-data/README.md) · 10 questions
   - This unit covers the harmonize and unify stage of Data 360, which comes after the connect stage. Data 360 takes raw, disparate data from sources such as Salesforce, Snowflake, and Amazon S3 and turns it into a clean, standardized, single view of the customer. The stage solves two problems. Data inconsistency means different systems label data differently, for example "First Name" versus "F_Name". Identity fragmentation means one customer exists as several separate records across email, loyalty, and ecommerce systems. The stage has three actions: transform (prepare and clean), harmonize (map to the Customer 360 Data Model), and unify (identity resolution). Governance tools sit alongside them. The unit takes about 10 minutes.
4. [4️⃣ Analyze Data and Drive Action](04-analyze-data-and-drive-action/README.md) · 10 questions
   - This unit covers stage three of the Data 360 journey: analyze and act. After the first two stages build the data foundation (unified and harmonized into the Customer 360 Data Model), this stage is where the customer realizes business value. It moves an organization from passive, static reporting on past data to an active state. In that state it can calculate complex metrics, detect real-time behavior, predict future needs and trigger immediate, personalized actions. The functionality falls into three groups: insight generation (Analyze), AI and prediction (Predict), and activation and automation (Act). The unit also explains why this matters to the customer: it solves the "last-mile problem" so data doesn't just sit in a warehouse.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Explore How Data 360 Works

- [ ] I can name the three stages in order: Connect, Harmonize and unify, Analyze and act.
- [ ] I can explain the two Connect methods: data ingestion and zero copy data federation.
- [ ] I know ingested data is stored in DLOs, in batch or streaming mode.
- [ ] I can name example zero copy sources: Snowflake, Databricks, Google BigQuery, Amazon Redshift.
- [ ] I can explain harmonization with the Customer 360 Data Model and the email example.
- [ ] I can define a unified profile and say it comes after harmonization.
- [ ] I can list Analyze and act outcomes: insights, activation, flows and data actions, and Agentforce grounding.

### Connect Data from Anywhere

- [ ] I can explain why the connect stage is the first step and what it achieves.
- [ ] I can contrast structured and unstructured data and give examples of each.
- [ ] I can explain how RAG and semantic search improve AI accuracy and search.
- [ ] I can describe benefits of Data 360 for Sales, Service and Marketing.
- [ ] I can define zero copy and name platforms it works with (Snowflake, Databricks, BigQuery, Redshift).
- [ ] I can explain why zero copy avoids ETL, redundancy and stale data.
- [ ] I can define a data stream and the three connector categories (Salesforce ecosystem, cloud storage and apps, MuleSoft and APIs).
- [ ] I can explain streaming ingestion and give a real-time example.
- [ ] I can summarize why the connect stage matters to customers: lower costs, faster AI and a holistic view.

### Harmonize and Unify Data

- [ ] I can name the two problems this stage solves: data inconsistency and identity fragmentation.
- [ ] I can explain the three actions: transform, harmonize, unify.
- [ ] I can give business consequences of unprepared data: data loss, poor identity resolution, no segmentation, polluted analytics.
- [ ] I can contrast batch transforms (bulk, visual editor) with streaming transforms (real time, record by record).
- [ ] I can explain harmonization with the `User_ID` and `E_Address` to Email Address example.
- [ ] I can name the subject areas: party, engagement, and loyalty.
- [ ] I can describe match rules (exact, fuzzy, normalized) and reconciliation rules (last updated, most frequent, source priority).
- [ ] I can describe real-time identity resolution.
- [ ] I can list the governance tools: auto-tagging, policy-based access, platform encryption, and data spaces.
- [ ] I can explain why this stage matters to customers.

### Analyze Data and Drive Action

- [ ] I can explain how the analyze and act stage shifts a business from passive reporting to active engagement.
- [ ] I can distinguish Calculated Insights (past and present, historical metrics) from Streaming Insights (now, near real time).
- [ ] I can name the tools Visual Analytics works with natively: Tableau and CRM Analytics.
- [ ] I can explain how grounding prevents AI hallucinations.
- [ ] I can describe BYOM in AI Models (formerly Einstein Studio) and the platforms it mentions: Databricks and Amazon SageMaker.
- [ ] I can describe what propensity models score (likelihood to purchase or churn).
- [ ] I can describe segmentation and activation, Clean Rooms, and data actions and flows, with an example of each.
- [ ] I can explain the last-mile problem and the three customer benefits: personalization, real-time automation and trusted AI.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣7️⃣ The Business Data Problem and Strategic Value of Data 360**](../17-the-business-data-problem-and-strategic-value-of-data-360/README.md) · [↪️ Next **1️⃣9️⃣ Analyze Agentforce 360 Architecture**](../19-analyze-agentforce-360-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
