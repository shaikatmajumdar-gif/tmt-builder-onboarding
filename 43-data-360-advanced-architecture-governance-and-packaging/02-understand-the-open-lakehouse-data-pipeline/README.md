# Understand the Open Lakehouse Data Pipeline

> [!NOTE]
>
> Section 2 of 5 · Module [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging) · original page: [Understand the Open Lakehouse Data Pipeline](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/understand-the-open-lakehouse-data-pipeline)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 works as an Open Lakehouse: an active workspace driven by a traceable, six-stage pipeline (Connect, Persist, Harmonize, Unify, Derive Insights, Act). It covers how raw data is physically persisted with Apache Iceberg and Parquet, how physical Data Lake Objects (DLOs) are mapped to logical Data Model Objects (DMOs), and how Data 360 Identity Resolution (unified profiles) differs from Master Data Management (golden records) in Informatica IDMC. The next unit covers securing the pipeline at the network layer with Private Connect.

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **1️⃣ Design Multi-Org Architectures**](../01-design-multi-org-architectures/README.md) · [↪️ Next **3️⃣ Secure Data with Private Connect**](../03-secure-data-with-private-connect/README.md)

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

### 1. The Open Lakehouse and the six-stage pipeline

- An Open Lakehouse combines the scale and flexibility of a data lake with the structured querying, governance and performance of a data warehouse.
- Data 360 achieves this by storing data in non-proprietary, open table and file formats (Apache Iceberg and Parquet). This prevents vendor lock-in and supports petabyte-scale parallel processing.
- The pipeline makes sure advanced operations (zero-copy data sharing, clean rooms, Agentforce AI retrievers) run over high-quality, governed data and not raw extracts.
- The six stages, in order, are Connect, Persist, Harmonize, Unify, Derive Insights and Act.
- Connect: ingests or virtualizes data through out-of-the-box connectors, APIs, SDKs, MuleSoft or zero-copy connectors.
- Persist: stores the raw data in its native formats.
- Harmonize: maps raw data to canonical objects so joins are consistent.
- Unify: identity resolution rules link disparate records into a Unified Profile Key Ring, without overriding the source data.
- Derive Insights: computes aggregated metrics inside the governed boundary.
- Act: governed outputs flow back to Salesforce orgs, marketing platforms, external data lakes or clean rooms. This closes the insight-to-action loop.
- If a source has no out-of-the-box native or zero-copy connector, use the MuleSoft Anypoint Connector or third-party integrations to ingest it.

### 2. Persist with Apache Iceberg and Parquet

- In the UI, ingested data appears as a Data Lake Object (DLO). The DLO is only the user-facing container.
- Behind the scenes, Data 360 persists the raw data in its internal Hyperforce storage layer in open formats. Apache Iceberg is the open table format.
- Iceberg enables enterprise scale: operations across 4 million tables and 50 petabytes of data.
- Underlying files are stored as Apache Parquet, a highly compressed, columnar file format.
- Compressed Parquet files are splittable and support parallel processing. A single file can be up to 100 GB compressed, or up to 200 GB uncompressed.
- Persisting natively in Iceberg and Parquet avoids vendor lock-in and optimizes data for the compute engines used in later stages.

### 3. Harmonize: DLOs to DMOs

- Raw data in a DLO is brought in as is. Source fields and data types are imported without transformation.
- You cannot build segments or activate data directly from a raw DLO.
- To make data usable, you map physical DLOs to logical DMOs, which harmonizes the source schema into the standardized Customer 360 Data Model.
- A DMO is a harmonized grouping of data based on the canonical data model. It keeps things consistent across downstream applications and business processes.
- Mapping disparate DLOs (for example an eCommerce purchase object and a Service Cloud case object) to standard DMO relationships prepares for the Unify stage.
- The unified profile is a system of reference. It holds keys that point back to all original source systems and does not merge data into a single best record.

### 4. Informatica IDMC: MDM vs Identity Resolution

- Salesforce combines Data 360 with Informatica's Intelligent Data Management Cloud (IDMC) for foundational data management.
- IDMC and Data 360 can be used in parallel for governance work such as metadata management, business glossary creation and rule-based policies.
- IDMC provides advanced data quality, lineage, governance and Master Data Management (MDM) to deliver trusted, cleansed data into the pipeline.
- IDMC creates a golden record using MDM. MDM manages clean, enriched, deduplicated master records as a single source of truth.
- Data 360 creates unified profiles using Identity Resolution. Unified profiles act as an activation layer that links data and retains all contact point values from all sources, so nothing is lost, consolidated or overwritten.
- Data 360 is not an MDM system. Its identity resolution complements, and does not replace, an existing MDM solution.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Open Lakehouse | An architecture combining the scale and flexibility of a data lake with the querying, governance and performance of a data warehouse, built on open table and file formats. |
| Apache Iceberg | The open table format Data 360 uses to persist raw data. It supports scale such as 4 million tables and 50 PB. |
| Apache Parquet | A highly compressed, columnar, splittable file format that supports parallel processing. Files can be up to 100 GB compressed or 200 GB uncompressed. |
| Data Lake Object (DLO) | The user-facing container for raw, as-is ingested data. It is physically persisted as Iceberg and Parquet in Hyperforce storage. |
| Data Model Object (DMO) | A logical, harmonized grouping of data based on the canonical Customer 360 Data Model. DLOs are mapped to DMOs. |
| Unified Profile Key Ring | The result of identity resolution in the Unify stage. It is a system of reference with keys pointing back to all source systems. |
| Identity Resolution | Data 360 capability that links records into unified profiles while retaining all contact point values and without overwriting source data. |
| Master Data Management (MDM) | An IDMC capability that creates clean, enriched, deduplicated golden records as a single source of truth. |
| Informatica IDMC | Intelligent Data Management Cloud, which provides data quality, lineage, governance and MDM to complement Data 360. |
| MuleSoft Anypoint Connector | An option for ingesting data from systems that lack an out-of-the-box native or zero-copy connector. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the six pipeline stages in order: Connect, Persist, Harmonize, Unify, Derive Insights, Act.
- [ ] Explain what an Open Lakehouse is and why open formats prevent vendor lock-in.
- [ ] State that Iceberg is the table format and Parquet is the file format.
- [ ] Remember the scale figures: 4 million tables and 50 PB.
- [ ] Remember the file limits: 100 GB compressed Parquet and 200 GB uncompressed Parquet per file.
- [ ] Explain that a DLO is the physical, as-is container and a DMO is the logical harmonized model.
- [ ] Explain why DLOs must be mapped to DMOs before segmentation or activation.
- [ ] Contrast the MDM golden record with the Data 360 unified profile and Key Ring.
- [ ] State that Data 360 is not an MDM system and complements IDMC.
- [ ] Know the MuleSoft Anypoint Connector option for sources without native connectors.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which stage of the Data 360 pipeline is responsible for creating Unified Profile Key Rings using identity resolution?

- [ ] A. Persist
- [x] **B. Unify** ✅
- [ ] C. Connect
- [ ] D. Derive Insights

**Answer:** B

> [!TIP]
>
> **Why:** The Unify stage applies identity resolution rules to link disparate records into a Unified Profile Key Ring. Persist stores raw data, Connect ingests it, and Derive Insights computes aggregated metrics.

### Question 2

What is the maximum allowed size for a single compressed Parquet file during ingestion?

- [ ] A. 4 MB
- [ ] B. 1 GB
- [ ] C. 50 GB
- [x] **D. 100 GB** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Compressed Parquet files are splittable and support parallel processing, so single files up to 100 GB are allowed (200 GB if uncompressed).

### Question 3

What is the architectural relationship between a DLO and a DMO?

- [x] **A. A DLO stores the raw, as-is data, which must then be mapped to a DMO to harmonize it into the standard Customer 360 Data Model.** ✅
- [ ] B. A DMO physically stores the data, while a DLO acts as a temporary streaming cache.
- [ ] C. A DLO and DMO are completely identical and do not require mapping.
- [ ] D. A DMO is used exclusively for unstructured audio files, while a DLO stores structured CSV files.

**Answer:** A

> [!TIP]
>
> **Why:** A DLO is the physical container for raw, as-is data. A DMO is the logical, harmonized model that DLOs are mapped to. The other options invent roles that the source does not describe.

### Question 4

What is the key conceptual difference between Informatica IDMC's Master Data Management (MDM) and Data 360's Identity Resolution?

- [ ] A. MDM deletes data after 30 days, while Identity Resolution stores it permanently.
- [x] **B. MDM creates a single golden record by deduplicating data, while Identity Resolution creates a unified profile that retains all contact point values from all sources without overwriting data.** ✅
- [ ] C. MDM processes unstructured data, while Identity Resolution only processes structured data.
- [ ] D. MDM relies on fuzzy matching, while Identity Resolution only supports exact matching.

**Answer:** B

> [!TIP]
>
> **Why:** MDM produces a deduplicated golden record as a single source of truth. Identity Resolution links data into a unified profile that keeps all contact point values and does not overwrite source data.

### Question 5

Which are stages of the Data 360 pipeline? Select all that apply.

- [x] **A. Harmonize** ✅
- [x] **B. Derive Insights** ✅
- [ ] C. Archive
- [x] **D. Act** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The six stages are Connect, Persist, Harmonize, Unify, Derive Insights and Act. Archive is not a stage.

### Question 6

Which open table format does Data 360 use to persist raw data in Hyperforce storage?

- [x] **A. Apache Iceberg** ✅
- [ ] B. Delta Lake only
- [ ] C. A proprietary Salesforce row format
- [ ] D. CSV

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 uses Apache Iceberg as the open table format, with Parquet files underneath. This avoids vendor lock-in.

### Question 7

Why can't you build segments or activate directly from a raw DLO?

- [ ] A. DLOs are deleted after ingestion.
- [x] **B. Raw DLO data keeps the source schema as is, so it must first be harmonized by mapping to DMOs.** ✅
- [ ] C. DLOs only store images.
- [ ] D. Activation is only possible from Parquet files.

**Answer:** B

> [!TIP]
>
> **Why:** DLO data is brought in without transformation, so the source fields and data types are preserved. It has to be mapped to the canonical Customer 360 Data Model (DMOs) before segmentation or activation.

### Question 8

An external system has no native or zero-copy connector. What does the unit suggest for the Connect stage?

- [ ] A. Skip the source entirely.
- [x] **B. Use the MuleSoft Anypoint Connector or third-party integrations.** ✅
- [ ] C. Manually copy data into a DMO.
- [ ] D. Convert the data to MDM golden records first.

**Answer:** B

> [!TIP]
>
> **Why:** For sources without out-of-the-box native or zero-copy connectors, you can expand your options with the MuleSoft Anypoint Connector or third-party integrations.

### Question 9

Which statements about the Unified Profile Key Ring are true? Select all that apply.

- [x] **A. It does not override the underlying source data.** ✅
- [x] **B. It acts as a system of reference with keys pointing back to the original source systems.** ✅
- [ ] C. It merges all data into a single best record.
- [ ] D. It replaces your existing MDM solution.

**Answer:** A, B

> [!TIP]
>
> **Why:** Identity resolution links records and keeps keys back to sources without overwriting them. It does not merge into a single best record (that is MDM's golden record), and it complements MDM instead of replacing it.

### Question 10

Which describes the Parquet file format as used by Data 360?

- [ ] A. Row-based and uncompressed only
- [x] **B. Highly compressed, columnar, splittable and supporting parallel processing** ✅
- [ ] C. Proprietary to Salesforce
- [ ] D. Limited to 4 MB per file

**Answer:** B

> [!TIP]
>
> **Why:** Parquet is a highly compressed columnar format. Its splittable files support parallel processing, which allows very large ingestion payloads.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | A, B, D |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A, B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Open Lakehouse Data Pipeline](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/understand-the-open-lakehouse-data-pipeline)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **1️⃣ Design Multi-Org Architectures**](../01-design-multi-org-architectures/README.md) · [↪️ Next **3️⃣ Secure Data with Private Connect**](../03-secure-data-with-private-connect/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
