# Data 360 Data Ingestion and Architecture

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · 5 sections · 46 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣0️⃣ Scale Test: Features, Configuration, and Discovery Best Practices**](../30-scale-test-features-configuration-and-discovery-best-practic/README.md) · [↪️ Next **3️⃣2️⃣ Data 360 Data Governance and Security**](../32-data-360-data-governance-and-security/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Design Your Data Ingestion Strategy](01-design-your-data-ingestion-strategy/README.md) · 11 questions
   - This unit teaches you how to design a Data 360 ingestion strategy by choosing between three architectural patterns: batch ingestion, streaming ingestion and zero copy data federation. Each pattern moves (or accesses) data differently and has its own latency, volume and cost profile. You also learn how to pick a refresh mode (Full Refresh, Upsert or Incremental) that controls how new data is applied to a data lake object (DLO). The unit ends with a decision matrix that maps customer requirements to the right architecture. A data stream is the configuration object that defines how, when and what data enters Data 360.
2. [2️⃣ Configure Data Lake Objects](02-configure-data-lake-objects/README.md) · 8 questions
   - Configure Data Lake Objects (module) has 1 unit(s): Configure Data Lake Objects. A standard data lake object (DLO) for ingested data is a container where data is physically copied and stored within Data 360.
3. [3️⃣ Understand Keys In Data 360](03-understand-keys-in-data-360/README.md) · 9 questions
   - This unit explains the key types you need to model data correctly in Data 360. It covers three universal relational-database concepts: Primary Key, Foreign Key and Composite Key. It also covers one concept specific to Data 360, the Fully Qualified Key (FQK). You learn what each key does, when to use it and where you configure it. Used correctly, keys give you data uniqueness, integrity and good performance. Primary keys drive upsert logic. Foreign keys enable relationships for segmentation. Composite keys make non-unique source fields unique. Key qualifiers prevent ID collisions between sources.
4. [4️⃣ Evaluate Data Shapes and Normalization](04-evaluate-data-shapes-and-normalization/README.md) · 8 questions
   - This unit explains a common structural mismatch in Data 360 projects. Source systems such as marketing platforms and legacy flat-file exports usually supply denormalized (wide) data, but the Customer 360 Data Model is built on normalized (tall) data. You learn how to tell the two shapes apart. You also learn why mapping wide data straight to a normalized Data Model Object (DMO) risks data loss, inaccurate identity resolution and failed segmentation, and why you must transform the structure before you map.
5. [5️⃣ Apply Transforms to Cleanse Data](05-apply-transforms-to-cleanse-data/README.md) · 10 questions
   - This unit explains how to cleanse and reshape raw data after it lands in Data 360 as Data Lake Objects (DLOs) and before it is mapped to the data model. Raw data is often inconsistent or denormalized (for example, a wide row holding every phone number for a customer), which can cause data loss or inaccurate identity resolution and segmentation. You learn two tools. Formula Fields are lightweight, row-level calculations configured in the Data Stream during ingestion. Data Transforms, either Streaming (SQL, near real-time) or Batch (visual canvas with nodes, scheduled), do heavier work after ingestion and write to a target DLO or DMO. You also learn use cases: composite keys, constants, UNION normalization, split, bucket, aggregate, format dates, flatten and filter. The guiding rule is: ingest raw data, transform it to clean and reshape it, then map it to the data model.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Design Your Data Ingestion Strategy

- [ ] I can contrast batch, streaming and zero copy by latency, volume and mechanism.
- [ ] I can list batch sources: cloud storage connectors, Ingestion API (Bulk, up to 100 files per job) and CRM default (10-15 minutes).
- [ ] I can list streaming sources: Ingestion API (Streaming), Mobile/Web SDKs and CRM Streaming via CDC.
- [ ] I remember streaming timings: about 300 ms for real-time data graphs and 2-3 minutes for segmentation.
- [ ] I can explain live query, accelerated query and file federation with pros, cons and best uses.
- [ ] I remember the accelerated cache interval is 15 minutes to 7 days and consumes Batch Data Pipeline credits.
- [ ] I know when same-region AWS file federation does or does not consume credits.
- [ ] I can choose between Full Refresh, Upsert and Incremental.
- [ ] I can apply the decision matrix to customer scenarios.

### Configure Data Lake Objects

- [ ] I can explain the key ideas of Configure Data Lake Objects.

### Understand Keys In Data 360

- [ ] I can define Primary Key and explain its role in upsert logic.
- [ ] I can explain how a Foreign Key enables relationships and segmentation.
- [ ] I know when to use a composite key and can write a CONCAT formula for one.
- [ ] I can explain why overlapping IDs from different sources cause problems.
- [ ] I know that FQK = Source Key + Key Qualifier.
- [ ] I know key qualifiers are configured on DLO fields in the Data Lake Objects tab, for every field holding a primary or foreign key.
- [ ] I know composite keys are formulas, while key qualifiers are not.

### Evaluate Data Shapes and Normalization

- [ ] I can define denormalized (wide) and normalized (tall) data.
- [ ] I can explain that the Customer 360 Data Model and its DMOs are normalized.
- [ ] I can explain why mapping `Home Email` alone loses the Work Email.
- [ ] I can name the risks: data loss, inaccurate identity resolution and failed segmentation.
- [ ] I know to transform the data structure before mapping a denormalized DLO to a normalized DMO.

### Apply Transforms to Cleanse Data

- [ ] I can explain why raw or denormalized data needs transforming before identity resolution and segmentation.
- [ ] I can describe what Formula Fields are and give three use cases (composite key, constant, format or IF logic).
- [ ] I can choose between Streaming and Batch transforms based on latency needs.
- [ ] I know Streaming uses SQL and runs continuously, while Batch uses a node canvas and runs on a schedule or manually.
- [ ] I can explain how UNION in a streaming transform normalizes wide phone columns into rows.
- [ ] I can distinguish field-level Split (batch) from object-level Split (multiple streaming transforms).
- [ ] I can name the batch operations for bucketing, aggregating, formatting dates, flattening and filtering.
- [ ] I can compare Formula Fields and Data Transforms on complexity, timing, usage and output.
- [ ] I remember the flow: ingest raw data, transform, then map to the data model.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣0️⃣ Scale Test: Features, Configuration, and Discovery Best Practices**](../30-scale-test-features-configuration-and-discovery-best-practic/README.md) · [↪️ Next **3️⃣2️⃣ Data 360 Data Governance and Security**](../32-data-360-data-governance-and-security/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
