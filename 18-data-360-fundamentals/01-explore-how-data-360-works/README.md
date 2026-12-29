# Explore How Data 360 Works

> [!NOTE]
>
> Section 1 of 4 · Module [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals) · original page: [Explore How Data 360 Works](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/explore-how-data-360-works)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 turns fragmented data into unified action. Data 360 organizes and unifies data across Salesforce and external sources. It is the heart of the Customer 360 platform. It ingests messy data, cleans it up, works out who it belongs to, and sends it out to power Marketing Cloud, Sales Cloud, Service Cloud and the wider enterprise ecosystem. Data moves through three stages: Connect, Harmonize and unify, and Analyze and act. Data 360 handles both streaming and batch data. By the end of this unit you should be able to name the three stages and describe the features that belong to each one.

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [↪️ Next **2️⃣ Connect Data from Anywhere**](../02-connect-data-from-anywhere/README.md)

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

### 1. Big picture: three stages

- Data 360 is the engine that organizes and unifies data across Salesforce and external sources.
- The flow of data is divided into three stages: Connect, Harmonize and unify, and Analyze and act.
- Data 360 is designed to ingest, harmonize, unify and analyze both streaming and batch data.
- It is the secure data foundation that helps businesses deliver meaningful customer experiences across Salesforce applications and beyond.

### 2. Connect

- Connect brings data in from disparate sources to create a foundation for Customer 360.
- It works with structured data (CRM records, order history) and unstructured data (audio files, support chats, PDF documents).
- There are two core methods: data ingestion and zero copy data federation.
- Data ingestion brings data into Data 360 and stores it in data lake objects (DLOs). It can run as scheduled bulk loads (batch) or in near real time as interactions happen (streaming), such as website clicks or mobile app activity.
- Zero copy data federation lets Data 360 query data in external platforms directly, without copying or moving the physical data into Salesforce. Examples are Snowflake, Databricks, Google BigQuery and Amazon Redshift.

### 3. Harmonize and unify

- Connected data is often messy and disconnected. This stage turns raw data into trusted enterprise context and an actionable, unified view of the customer.
- Harmonization maps incoming data, which arrives in different formats from different systems, to a standard canonical model called the Customer 360 Data Model.
- Example: 'email' from a marketing system and 'email address' from a service system are recognized as the same attribute in the standard data model.
- Unification happens after harmonization. It consolidates customer or account data from disparate sources into a single, comprehensive, actionable view called a unified profile.

### 4. Analyze and act

- This stage turns unified data into business value by generating insights, driving automated engagement and powering trusted AI.
- Unified profiles stop being static records. They become engines for analytics, real-time automation and agentic workflows.
- Analysis includes multidimensional metrics such as customer lifetime value, and detecting real-time behaviors such as abandoned carts.
- Data 360 provides trusted enterprise context to ground Agentforce agents. It combines structured data with unstructured knowledge such as past emails, call transcripts and support tickets, so agents and human teams can give accurate, context-aware answers.
- Acting includes activating audience segments across ad platforms, triggering automated data actions and flows, and empowering Agentforce to act autonomously on trusted data.

### 5. Wrap up and resources

- Data 360 integrates, federates and harmonizes data across disparate sources, creates analytics and insights, and activates that data in workflows, apps and Agentforce.
- Resources named in this unit: Salesforce Help 'About Salesforce Data 360', the Trailhead module 'Unstructured Data in Data 360', the Slack channel #help-sell-data-360 and the Data 360 Resource Hub Slack canvas.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The engine that organizes and unifies data across Salesforce and external sources. It is the heart of the Customer 360 platform. |
| Connect | The first stage. Data is brought in from disparate sources by data ingestion or zero copy data federation. |
| Harmonize and unify | The second stage. Data is mapped to a standard model (harmonize) and consolidated into unified profiles (unify). |
| Analyze and act | The third stage. Unified data produces insights, automation, activation and trusted AI. |
| Data ingestion | Bringing data into Data 360 and storing it in DLOs, either as scheduled batch loads or as near real-time streaming. |
| Data lake object (DLO) | The storage container in Data 360 for ingested data. |
| Zero copy data federation | Directly querying data in external platforms such as Snowflake, Databricks, Google BigQuery and Amazon Redshift without copying or moving the data. |
| Customer 360 Data Model | The standard canonical data model that incoming data is mapped to during harmonization. |
| Unified profile | A single, comprehensive, actionable view of a customer or account, built from data consolidated across sources. |
| Batch ingestion | Scheduled bulk loads of data into Data 360. |
| Streaming ingestion | Near real-time ingestion of data as interactions happen, for example website clicks or mobile app activity. |
| Agentforce grounding | Using trusted Data 360 context, both structured and unstructured, so Agentforce agents give accurate, context-aware answers. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three stages in order: Connect, Harmonize and unify, Analyze and act.
- [ ] I can explain the two Connect methods: data ingestion and zero copy data federation.
- [ ] I know ingested data is stored in DLOs, in batch or streaming mode.
- [ ] I can name example zero copy sources: Snowflake, Databricks, Google BigQuery, Amazon Redshift.
- [ ] I can explain harmonization with the Customer 360 Data Model and the email example.
- [ ] I can define a unified profile and say it comes after harmonization.
- [ ] I can list Analyze and act outcomes: insights, activation, flows and data actions, and Agentforce grounding.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the three stages of the Data 360 data flow?

- [ ] A. Ingest, clean, and report.
- [x] **B. Connect, harmonize and unify, and analyze and act.** ✅
- [ ] C. Harmonize and transform, analyze and act, and connect.
- [ ] D. Connect, transform, and visualize.

**Answer:** B

> [!TIP]
>
> **Why:** The three stages are Connect, Harmonize and unify, and Analyze and act, in that order. The other options use stage names that Data 360 doesn't use, or put them in the wrong order.

### Question 2

Which feature is associated with the harmonize and unify stage of Data 360?

- [ ] A. Zero-copy: Access data from external platforms without moving it.
- [ ] B. Streaming ingestion: Capture real-time events like website clicks.
- [ ] C. Activation: Trigger personalized actions to advertising platforms.
- [x] **D. Customer 360 Data Model: Map incoming data to a standard canonical model.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Harmonization maps incoming data to the Customer 360 Data Model, a standard canonical model. Zero-copy and streaming ingestion belong to Connect. Activation belongs to Analyze and act.

### Question 3

Which two methods does Data 360 use to connect to enterprise data?

- [x] **A. Data ingestion and zero copy data federation.** ✅
- [ ] B. Data activation and segmentation.
- [ ] C. Harmonization and unification.
- [ ] D. Batch export and streaming export.

**Answer:** A

> [!TIP]
>
> **Why:** Connect uses data ingestion, which stores data in DLOs, and zero copy data federation, which queries external data in place. The other options describe later-stage or non-existent methods.

### Question 4

Where is data stored when it is brought in through data ingestion?

- [x] **A. In data lake objects (DLOs).** ✅
- [ ] B. In Snowflake.
- [ ] C. In unified profiles only.
- [ ] D. It isn't stored. It is only queried.

**Answer:** A

> [!TIP]
>
> **Why:** Ingested data, batch or streaming, is stored in data lake objects. Querying without storing is zero copy federation, not ingestion.

### Question 5

What does zero copy data federation do?

- [ ] A. Copies external data into Salesforce on a schedule.
- [x] **B. Queries data in external platforms such as Snowflake or Databricks without copying or moving it.** ✅
- [ ] C. Deletes duplicate records.
- [ ] D. Streams website clicks in near real time.

**Answer:** B

> [!TIP]
>
> **Why:** With zero copy federation, Data 360 queries external data directly and does not physically move it. Scheduled copying is batch ingestion, and streaming website clicks is streaming ingestion.

### Question 6

Marketing data has an 'email' field and service data has an 'email address' field. Which stage makes sure both are recognized as the same attribute?

- [ ] A. Connect
- [x] **B. Harmonize** ✅
- [ ] C. Analyze and act
- [ ] D. Activation

**Answer:** B

> [!TIP]
>
> **Why:** Harmonization maps differently named fields from different systems to the standard Customer 360 Data Model, so both are seen as the same attribute.

### Question 7

What is a unified profile?

- [ ] A. A raw copy of an external table.
- [x] **B. A single, comprehensive, actionable view of a customer or account consolidated from disparate sources.** ✅
- [ ] C. A scheduled batch load.
- [ ] D. An Agentforce agent.

**Answer:** B

> [!TIP]
>
> **Why:** Unification takes harmonized data and consolidates it into a unified profile. The other options describe unrelated things.

### Question 8

Which are examples of activities in the Analyze and act stage? (Select all that apply.)

- [x] **A. Calculating customer lifetime value** ✅
- [x] **B. Detecting abandoned carts in real time** ✅
- [x] **C. Activating audience segments across ad platforms** ✅
- [ ] D. Mapping fields to the canonical data model

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Metrics, real-time behavior detection and activation all belong to Analyze and act. Mapping fields to the canonical model is harmonization.

### Question 9

Which types of data can Data 360 connect to?

- [ ] A. Only structured CRM data.
- [ ] B. Only streaming data.
- [x] **C. Structured data and unstructured data such as audio files, support chats and PDFs.** ✅
- [ ] D. Only data in Salesforce orgs.

**Answer:** C

> [!TIP]
>
> **Why:** Data 360 connects to all data sources, structured or unstructured, and it also connects to external sources.

### Question 10

How does Data 360 support Agentforce agents?

- [ ] A. It replaces Agentforce with its own agents.
- [x] **B. It provides trusted enterprise context, combining structured data with unstructured knowledge, to ground agents.** ✅
- [ ] C. It only stores agent logs.
- [ ] D. It blocks agents from using unstructured data.

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 grounds Agentforce with trusted context. This includes structured data and unstructured knowledge such as emails, call transcripts and support tickets.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A, B, C |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore How Data 360 Works](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/explore-how-data-360-works)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [↪️ Next **2️⃣ Connect Data from Anywhere**](../02-connect-data-from-anywhere/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
