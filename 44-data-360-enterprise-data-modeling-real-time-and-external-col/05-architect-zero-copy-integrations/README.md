# Architect Zero Copy Integrations

> [!NOTE]
>
> Section 5 of 5 · Module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · original page: [Architect Zero Copy Integrations](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-zero-copy-integrations)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers Zero Copy data federation in Data 360. Zero Copy lets Data 360 read data from external systems without moving or duplicating the raw data. It is the opposite of Data Shares, which push insights out. The unit explains the two federation methods (query federation and file federation), what federated data can and cannot do, and how to use Acceleration (caching) to improve performance and reduce credit consumption. A worked Cumulus Financial scenario shows the cost difference between live queries and a cached approach.

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **4️⃣ Expose Data with Zero-Copy Data Shares**](../04-expose-data-with-zero-copy-data-shares/README.md)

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

### 1. Zero Copy data federation basics

- Zero Copy federation lets Data 360 read massive datasets from external systems without moving or duplicating the raw data. Data Shares do the opposite and push data out.
- Traditional ingestion physically copies data into a standard Data Lake Object (DLO).
- A zero-copy connector creates an external DLO (also called a virtual DLO). It is only a reference pointer to the physical data in the external source and holds no data itself.
- The legacy name Bring Your Own Lake (BYOL) may still appear in older diagrams and interfaces. The architecture and functionality are the same as zero copy.

### 2. Query Federation vs File Federation

- Query Federation (compute): Data 360 sends SQL queries to the external system's compute engine. The external system runs the query and returns only the relevant records. Those records are not retained after the workflow completes.
- File Federation (storage): Data 360 uses its own native compute engine to query external cloud object stores or cloud data lakes directly.
- File Federation needs the external data in supported open table and file formats: Apache Iceberg or Parquet.
- Compressed Parquet is recommended for enterprise workloads. It is splittable and supports parallel processing, with file sizes up to 100 GB per file.
- Scenario: Cumulus Financial keeps a petabyte-scale transaction log in Amazon S3 in Apache Iceberg format. It uses File Federation to query the tables in place instead of ingesting 50 PB. Only the needed aggregate insights come into the Customer 360 Data Model to drive segments.

### 3. Supportability and limits

- Supported: external DLOs can be mapped to DMOs. This powers Identity Resolution, Batch Calculated Insights, Segmentation and Activation.
- Supported: Search Indexes can be built on federated data, but only if the external DLO has caching enabled.
- Not supported: high-speed streaming capabilities. That rules out rapid segmentation, streaming data transforms, near real-time identity resolution and streaming predictions.
- Not supported: extending the schema with formula fields, or changing data types once the data is federated.
- If a source column has a data type Data 360 does not support, the entire column is ignored.
- Not supported: re-sharing federated data. Data Shares cannot expose external DLOs or DMOs back out to an external data lake.

### 4. Optimizing with Acceleration (caching)

- With live query federation, Data 360 contacts the external source every time a dashboard loads or a segment runs. For data that is read often but changes rarely, this adds latency and uses many credits under the Data Federation or Sharing Rows Accessed usage type.
- Enabling Acceleration when creating a data stream turns on caching. The cache is a temporary local data lake object in Data 360 that holds data retrieved from the external source.
- The cache can refresh incrementally as often as every 15 minutes to pull in new or changed records.
- Cache updates consume credits under the Batch Data Pipeline usage type. Queries against the local cache are fast and consume standard Data Queries credits.
- Scenario: a Tableau Next dashboard uses 1,000,000 external records. Each query touches about 100,000 records, about 10,000 records change daily, and the dashboard is viewed 20 times a day. Live queries are billed on 2,000,000 rows a day (100,000 x 20). With a daily incremental refresh, only the 10,000 changed rows are updated in the cache, and the 20 views hit the local cache.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Zero Copy data federation | Letting Data 360 read data from external systems without moving or duplicating the raw data. |
| External DLO (virtual DLO) | A DLO created by a zero-copy connector. It is a reference pointer to data in the external source and contains no data itself. |
| Query Federation | Data 360 sends SQL queries to the external system's compute engine. Only the relevant records are returned, and they are not retained after the workflow completes. |
| File Federation | Data 360 uses its own compute engine to query external cloud object stores or data lakes directly. It requires Apache Iceberg or Parquet. |
| Apache Iceberg | An open table format supported for File Federation. |
| Parquet | A columnar file format supported for File Federation. Compressed Parquet is splittable and supports parallel processing, with files up to 100 GB. |
| Acceleration | A data stream option that turns on caching of federated data in a local data lake object. It can refresh incrementally as often as every 15 minutes. |
| Bring Your Own Lake (BYOL) | Legacy name for the zero-copy federation capability. |
| Batch Data Pipeline usage type | The credit usage type consumed when the acceleration cache is updated. |
| Data Federation or Sharing Rows Accessed | The usage type consumed by live federated queries. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Zero Copy federation differs from ingestion and from Data Shares.
- [ ] Describe an external DLO as a reference pointer with no data.
- [ ] Contrast Query Federation (external compute) with File Federation (Data 360 compute).
- [ ] Name the supported file formats for File Federation: Apache Iceberg and Parquet.
- [ ] Recall that compressed Parquet is recommended, with files up to 100 GB.
- [ ] List the supported batch features: Identity Resolution, Batch Calculated Insights, Segmentation, Activation.
- [ ] List the unsupported features: streaming transforms, rapid segmentation, near real-time identity resolution, streaming predictions, formula fields, data type changes, and re-sharing.
- [ ] Remember that unsupported data types cause the whole column to be ignored.
- [ ] Explain that Search Indexes require caching on the external DLO.
- [ ] Describe how Acceleration works, including the 15-minute refresh and the credit usage types involved.
- [ ] Know that BYOL is the legacy term for zero copy.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What open table formats does Data 360 support when configuring File Federation to directly query external cloud storage?

- [ ] A. Proprietary closed-source XML files.
- [ ] B. Relational SQL Server backup files.
- [ ] C. Only standard Comma Separated Values (CSV).
- [x] **D. Apache Iceberg and Parquet.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** File Federation requires open table and file formats, specifically Apache Iceberg or Parquet. XML, SQL Server backups and CSV-only are not the supported formats.

### Question 2

Which Data 360 feature is not supported when using Zero Copy federated data?

- [ ] A. Batch Calculated Insights.
- [ ] B. Identity Resolution.
- [x] **C. Streaming data transforms and near real-time identity resolution.** ✅
- [ ] D. Batch Segmentation and Activation.

**Answer:** C

> [!TIP]
>
> **Why:** Zero copy does not support high-speed streaming capabilities such as streaming transforms and near real-time identity resolution. Batch Calculated Insights, Identity Resolution, and batch Segmentation and Activation are supported.

### Question 3

Why would an architect enable Acceleration on a federated data stream?

- [ ] A. To physically move all data from Data 360 into an external AWS S3 bucket permanently.
- [ ] B. To bypass row-level security policies during real-time activation.
- [x] **C. To temporarily store external data in a local cache, which improves query performance for frequently accessed data while optimizing credit consumption.** ✅
- [ ] D. To automatically upgrade an external Databricks account to a higher hyperscaler tier.

**Answer:** C

> [!TIP]
>
> **Why:** Acceleration turns on caching. Data is temporarily stored in a local data lake object, so queries are faster and cheaper than repeated live queries. The other options describe things Acceleration does not do.

### Question 4

Which statements correctly describe Query Federation and File Federation?

- [x] **A. Query Federation sends SQL to the external system's compute engine.** ✅
- [x] **B. File Federation uses Data 360's native compute engine to query external storage.** ✅
- [ ] C. Query Federation requires Apache Iceberg files.
- [ ] D. File Federation runs on the external system's compute engine.

**Answer:** A, B

> [!TIP]
>
> **Why:** Query Federation uses the external system's compute. File Federation uses Data 360's own compute against Iceberg or Parquet files. The file format requirement belongs to File Federation, not Query Federation.

### Question 5

What is an external DLO?

- [ ] A. A full physical copy of the external data stored in Data 360.
- [x] **B. A reference pointer to data in the external source that holds no data itself.** ✅
- [ ] C. A Data Share that sends data to a lake.
- [ ] D. A formula field added to a DMO.

**Answer:** B

> [!TIP]
>
> **Why:** A zero-copy connector creates an external (virtual) DLO that only points to the physical data in the external source.

### Question 6

Which of the following are limitations of federated data in Data 360? (Select all that apply.)

- [x] **A. You cannot add formula fields or change data types.** ✅
- [x] **B. You cannot re-share federated data through Data Shares.** ✅
- [ ] C. You cannot map external DLOs to DMOs.
- [x] **D. Columns with unsupported data types are ignored entirely.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Schema extension and type changes are not allowed, re-sharing is not supported, and unsupported-type columns are ignored. External DLOs can be mapped to DMOs.

### Question 7

A Search Index is needed on federated data. What condition must be met?

- [x] **A. The external DLO must have caching enabled.** ✅
- [ ] B. The data must be streamed in real time.
- [ ] C. The data must be re-shared through a Data Share.
- [ ] D. The data must be CSV.

**Answer:** A

> [!TIP]
>
> **Why:** Search Indexes on federated data are supported only if the external DLO has caching enabled.

### Question 8

A dashboard queries about 100,000 external rows and is viewed 20 times a day. About 10,000 rows change daily. How many rows are billed daily under live querying, and what does acceleration with a daily incremental refresh update?

- [x] **A. 2,000,000 rows live; 10,000 changed rows updated in the cache.** ✅
- [ ] B. 100,000 rows live; 1,000,000 rows updated in the cache.
- [ ] C. 2,000,000 rows live; 1,000,000 rows updated in the cache.
- [ ] D. 20 rows live; 10,000 rows updated in the cache.

**Answer:** A

> [!TIP]
>
> **Why:** Live querying is 100,000 x 20 = 2,000,000 rows a day. With acceleration only the 10,000 changed rows are refreshed, and the views query the local cache.

### Question 9

Which usage type is consumed when the acceleration cache is updated?

- [x] **A. Batch Data Pipeline.** ✅
- [ ] B. Data Federation or Sharing Rows Accessed.
- [ ] C. Streaming Data Pipeline.
- [ ] D. Data Share Egress.

**Answer:** A

> [!TIP]
>
> **Why:** Cache updates consume Batch Data Pipeline credits. Cache queries use standard Data Queries credits. Live federated queries use Data Federation or Sharing Rows Accessed.

### Question 10

What is the most frequent incremental cache refresh interval mentioned for acceleration?

- [x] **A. Every 15 minutes.** ✅
- [ ] B. Every second.
- [ ] C. Every 5 minutes.
- [ ] D. Once a week only.

**Answer:** A

> [!TIP]
>
> **Why:** The cache can incrementally refresh as often as every 15 minutes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | C |
| 4 | A, B |
| 5 | B |
| 6 | A, B, D |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Architect Zero Copy Integrations](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-zero-copy-integrations)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **4️⃣ Expose Data with Zero-Copy Data Shares**](../04-expose-data-with-zero-copy-data-shares/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
