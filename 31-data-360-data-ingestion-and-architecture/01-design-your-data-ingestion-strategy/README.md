# Design Your Data Ingestion Strategy

> [!NOTE]
>
> Section 1 of 5 · Module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · original page: [Design Your Data Ingestion Strategy](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/design-your-data-ingestion-strategy)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to design a Data 360 ingestion strategy by choosing between three architectural patterns: batch ingestion, streaming ingestion and zero copy data federation. Each pattern moves (or accesses) data differently and has its own latency, volume and cost profile. You also learn how to pick a refresh mode (Full Refresh, Upsert or Incremental) that controls how new data is applied to a data lake object (DLO). The unit ends with a decision matrix that maps customer requirements to the right architecture. A data stream is the configuration object that defines how, when and what data enters Data 360.

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [↪️ Next **2️⃣ Configure Data Lake Objects**](../02-configure-data-lake-objects/README.md)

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

### 1. Batch Ingestion (High Volume, Scheduled Latency)

- Batch is the default mechanism for large historical datasets or data that does not need sub-minute freshness.
- Mechanism: data is imported in discrete chunks (files or query result sets) at scheduled intervals.
- Latency: processing is asynchronous. Data is typically available for segmentation and activation minutes to hours after ingestion, depending on volume.
- Cloud storage connectors (Amazon S3, Google Cloud Storage, Microsoft Azure) poll for files on a schedule such as hourly or daily.
- Ingestion API (Bulk) is for high-volume loads: you upload CSV files via API, verify completion, then the system processes the batch. It supports up to 100 files per job.
- The standard Salesforce CRM connector runs in batch mode by default, checking for data changes every 10-15 minutes.

### 2. Streaming Ingestion (Low Volume, Near Real-Time)

- Streaming is for event-driven data where 'the now' matters, for example triggering a flow when a cart is abandoned.
- Mechanism: continuous flow of individual records or small batches (micro-batches).
- Real-Time Data Graphs make data available for real-time lookups and personalization in approximately 300 milliseconds.
- For segmentation, engagement data typically updates in 2-3 minutes.
- Mobile and Web SDKs queue events on the device to save bandwidth and send them to Data 360 continuously.
- Ingestion API (Streaming) is a RESTful endpoint for pushing small payloads.
- Some Salesforce CRM objects can be set to Streaming mode, which relies on Change Data Capture (CDC) in the source org.

### 3. Zero Copy Data Federation: Overview

- Zero Copy changes the paradigm from 'ingest and store' to 'connect and query'. Data 360 accesses data where it lives (for example Snowflake, Databricks, Redshift, BigQuery) instead of duplicating it, which preserves governance and avoids fragmentation.
- Data 360 supports two federation methods: query federation (live query and accelerated query) and file federation.
- The options differ in performance, data freshness and credit consumption.

### 4. Live Query Federation (True Zero Copy)

- How it works: when a user requests data (for example viewing a profile), Data 360 runs a SQL query directly against the external source in real time.
- Pros: data is always 100% fresh and there are no storage costs in Data 360.
- Cons: higher latency (depends on the external system); costs are incurred per query in Data 360 (credits) and on the external platform (compute).
- Best for interactive analysis, real-time dashboards, infrequent queries, or massive historical logs that are rarely queried.
- Credits are consumed per query based on rows accessed, so it is cost-effective for infrequent lookups but more expensive for frequent queries on infrequently changing data.

### 5. Accelerated Query Federation (Cached Zero Copy)

- How it works: Data 360 copies a subset of the external data into a local high-speed cache, which essentially turns Zero Copy into a batch data pipeline.
- Pros: high performance for frequent segmentation and activation, because queries run against the local cache, not the external system.
- Cons: data is only as fresh as the cache interval (configurable from 15 minutes to 7 days); loading the cache consumes Batch Data Pipeline credits.
- Best when queries are frequent and data changes less often, such as segmentation and dashboards, and sub-second freshness is not required.

### 6. File Federation (Storage)

- How it works: Data 360 uses metadata from an external storage system (cloud object stores or data lakes) to build virtual tables and reads files in a supported open table format directly, using its own query engine and compute, without ingesting or storing the source data.
- Pros: ideal for large-scale batch processing, historical analytics, petabyte-scale reporting, and AI/ML model training. With an AWS setup in the same region as your Data 360 tenant, no credits are consumed for rows accessed.
- Cons: not suitable for real-time dashboarding. Performance depends on object format, partitioning and external throughput, so use partitioned, columnar formats such as Parquet.
- Cross-region AWS setups or other clouds (such as Azure) consume credits for rows accessed.

### 7. Refresh Modes

- Refresh mode determines how Data 360 handles new data versus existing data in the data lake object (DLO).
- Full Refresh: on every cycle, all existing DLO data is deleted and replaced with the new dataset. Use for smaller datasets (under 100 million rows) or reference tables where records are frequently deleted or renamed in the source.
- Upsert: new records are added and existing records (matching the primary key) are updated; records not in the new file are retained. Use for large datasets such as transaction logs where re-ingesting all history is inefficient.
- Incremental: only records changed since the last run are ingested. It requires a reliable DateTime field in the source to track modifications. Use for CRM data or databases with a strict Last Modified Date field to minimize processing time.

### 8. Decision Matrix

- Trigger an email 1 minute after an abandoned cart: Streaming. Batch is too slow, and Zero Copy Live Query cannot trigger flows based on event arrival.
- 5 PB of transaction history in Snowflake viewed occasionally: Zero Copy (Live Query). Moving 5 PB is expensive and slow.
- Segment 10 million customers nightly on a Snowflake loyalty score: Zero Copy (Accelerated). Caching locally avoids heavy, costly queries against Snowflake.
- Petabytes of Parquet files in Amazon S3 for AI/ML training and batch reporting: Zero Copy (File Federation).
- Nightly product catalog dump from an ERP: Batch (Full Refresh), because the source only provides a nightly batch and streaming offers no advantage.
- Summary: Batch is for volume and history; Streaming is for speed and events; Zero Copy is for virtualization.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data stream | The configuration object that defines how, when and what data enters the Data 360 environment. |
| Batch ingestion | Importing data in discrete chunks (files or query result sets) at scheduled intervals, with data available minutes to hours later. |
| Streaming ingestion | Continuous flow of individual records or small batches for near real-time, event-driven use cases. |
| Zero Copy Data Federation | Accessing external data where it lives (connect and query) instead of copying it into Data 360 storage. |
| Live Query Federation | True zero copy: Data 360 runs SQL against the external source on request, so data is always fresh but latency and per-query costs are higher. |
| Accelerated Query Federation | Zero copy with a local cache of a subset of external data, refreshed every 15 minutes to 7 days, consuming Batch Data Pipeline credits. |
| File Federation | Reading open table format files in external cloud storage through virtual tables built from metadata, using Data 360's own query engine and compute. |
| Data lake object (DLO) | The storage object in Data 360 whose contents are managed according to the refresh mode. |
| Full Refresh | Refresh mode that deletes all existing DLO data and replaces it with the new dataset each cycle. |
| Upsert | Refresh mode that adds new records and updates existing ones by primary key, retaining records absent from the new file. |
| Incremental | Refresh mode that ingests only records changed since the last run, requiring a reliable DateTime field. |
| Change Data Capture (CDC) | Source-org mechanism that CRM Streaming mode relies on to send changes. |
| RESTful endpoint | A web service interface used for tasks such as pushing small data payloads or storing and accessing files online. |
| SQL | Structured Query Language, the standard language to manage, query and manipulate data in relational databases. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can contrast batch, streaming and zero copy by latency, volume and mechanism.
- [ ] I can list batch sources: cloud storage connectors, Ingestion API (Bulk, up to 100 files per job) and CRM default (10-15 minutes).
- [ ] I can list streaming sources: Ingestion API (Streaming), Mobile/Web SDKs and CRM Streaming via CDC.
- [ ] I remember streaming timings: about 300 ms for real-time data graphs and 2-3 minutes for segmentation.
- [ ] I can explain live query, accelerated query and file federation with pros, cons and best uses.
- [ ] I remember the accelerated cache interval is 15 minutes to 7 days and consumes Batch Data Pipeline credits.
- [ ] I know when same-region AWS file federation does or does not consume credits.
- [ ] I can choose between Full Refresh, Upsert and Incremental.
- [ ] I can apply the decision matrix to customer scenarios.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which ingestion pattern is required to trigger immediate actions, such as sending an offer seconds after a customer abandons a cart on a website?

- [ ] A. Batch Ingestion
- [ ] B. Zero Copy Data Federation
- [ ] C. Bulk Ingestion API
- [x] **D. Streaming Ingestion** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Streaming ingestion processes events continuously in near real time, so it can trigger actions on event arrival. Batch and the Bulk Ingestion API are scheduled and too slow, and Zero Copy cannot trigger flows based on event arrival.

### Question 2

What is the primary strategic reason to choose Zero Copy Data Federation over physical data ingestion?

- [ ] A. To permanently migrate legacy data into Salesforce storage.
- [x] **B. To access massive external datasets without copying or moving them.** ✅
- [ ] C. To process real-time events with sub-second latency.
- [ ] D. To clean and transform data using streaming transforms.

**Answer:** B

> [!TIP]
>
> **Why:** Zero Copy changes the paradigm from ingest and store to connect and query, so Data 360 accesses data where it lives. It does not migrate data, is not for event processing, and is not a transformation mechanism.

### Question 3

A customer has 5 PB of transaction history in Snowflake that users only need to view occasionally. Which approach fits best?

- [ ] A. Batch ingestion with Full Refresh
- [ ] B. Streaming ingestion
- [x] **C. Zero Copy Live Query** ✅
- [ ] D. Zero Copy Accelerated Query

**Answer:** C

> [!TIP]
>
> **Why:** Moving 5 PB is expensive and slow. Live query accesses the data on demand with no storage duplication, and infrequent access keeps per-query costs low.

### Question 4

Which refresh mode deletes all existing data in the DLO and replaces it with the new dataset on every cycle?

- [x] **A. Full Refresh** ✅
- [ ] B. Upsert
- [ ] C. Incremental
- [ ] D. Streaming

**Answer:** A

> [!TIP]
>
> **Why:** Full Refresh replaces the whole DLO contents each cycle. Upsert adds/updates by primary key and retains other records; Incremental ingests only changed records.

### Question 5

Which refresh mode requires a reliable DateTime field in the source to track modifications?

- [ ] A. Full Refresh
- [ ] B. Upsert
- [x] **C. Incremental** ✅
- [ ] D. Live Query

**Answer:** C

> [!TIP]
>
> **Why:** Incremental ingests only records changed since the last run, so it needs a dependable DateTime such as Last Modified Date.

### Question 6

A customer needs to segment 10 million customers nightly using a Snowflake loyalty score. Which architecture is recommended?

- [ ] A. Zero Copy Live Query
- [x] **B. Zero Copy Accelerated Query** ✅
- [ ] C. Streaming Ingestion API
- [ ] D. Cloud storage streaming

**Answer:** B

> [!TIP]
>
> **Why:** Accelerated Query caches a subset locally, so heavy segmentation queries do not run against Snowflake each time. Live query would be slow and costly for repeated heavy queries.

### Question 7

Which statements about File Federation are true? (Select all that apply.)

- [x] **A. It reads open table format files via virtual tables without ingesting the data.** ✅
- [x] **B. Same-region AWS setups do not consume credits for rows accessed.** ✅
- [ ] C. It is ideal for real-time dashboarding.
- [x] **D. Cross-region AWS or other clouds such as Azure consume credits for rows accessed.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** File Federation builds virtual tables from external metadata and reads files directly; same-region AWS is free of row-access credits while cross-region or other clouds consume credits. It is not suited to real-time dashboarding.

### Question 8

What is the configurable cache interval range for Accelerated Query Federation?

- [ ] A. 1 second to 1 hour
- [x] **B. 15 minutes to 7 days** ✅
- [ ] C. 1 hour to 30 days
- [ ] D. 300 milliseconds to 3 minutes

**Answer:** B

> [!TIP]
>
> **Why:** The cache can be refreshed from every 15 minutes up to every 7 days, so data is only as fresh as that interval.

### Question 9

By default, how does the standard Salesforce CRM connector operate?

- [ ] A. Streaming mode with updates in about 300 ms
- [x] **B. Batch mode, checking for changes every 10-15 minutes** ✅
- [ ] C. Live query against the CRM org
- [ ] D. File federation

**Answer:** B

> [!TIP]
>
> **Why:** The CRM connector is batch by default; some objects can be set to Streaming, which relies on CDC in the source org.

### Question 10

A company receives a nightly product catalog dump from its ERP. Which setup is best?

- [ ] A. Streaming with Incremental refresh
- [ ] B. Zero Copy Live Query
- [x] **C. Batch with Full Refresh** ✅
- [ ] D. Mobile SDK

**Answer:** C

> [!TIP]
>
> **Why:** The source only provides a nightly batch, so streaming offers no advantage. A catalog is a reference table well suited to Full Refresh.

### Question 11

Which refresh mode is best for large datasets such as transaction logs where re-ingesting the whole history is inefficient?

- [ ] A. Full Refresh
- [x] **B. Upsert** ✅
- [ ] C. Delete and reload
- [ ] D. None of these

**Answer:** B

> [!TIP]
>
> **Why:** Upsert adds new records and updates existing ones by primary key while retaining others, avoiding re-ingestion of the entire history.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | C |
| 6 | B |
| 7 | A, B, D |
| 8 | B |
| 9 | B |
| 10 | C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Design Your Data Ingestion Strategy](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/design-your-data-ingestion-strategy)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [↪️ Next **2️⃣ Configure Data Lake Objects**](../02-configure-data-lake-objects/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
