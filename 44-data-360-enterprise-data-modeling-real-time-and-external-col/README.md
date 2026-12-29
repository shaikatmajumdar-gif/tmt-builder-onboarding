# Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · 5 sections · 51 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣3️⃣ Data 360 Advanced Architecture, Governance and Packaging**](../43-data-360-advanced-architecture-governance-and-packaging/README.md) · [↪️ Next **4️⃣5️⃣ Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../45-data-360-advanced-analytics-ai-modeling-and-unstructured-dat/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Architect Real-Time Capabilities](01-architect-real-time-capabilities/README.md) · 12 questions
   - This unit explains how to architect real-time capabilities in Data 360. It starts with when to choose batch or real-time processing. It then covers Phase 1, the setup: run batch identity resolution, build a real-time data graph on the Unified Individual DMO, configure caching and session length, and respect relationship constraints (1:N is supported, N:1 is blocked in new real-time graphs). Phase 2 covers the runtime flow: streaming ingestion (about 300 ms latency), real-time identity resolution (Exact or Exact Normalized only), real-time segments, real-time insights, and real-time data actions. The unit ends with an end-to-end retail example (John Smith and cart abandonment) and the licensing differences between Data 360 Flex Credits and legacy Data Cloud Data Services Credits. Learn the numeric limits well, because they are the most testable facts.
2. [2️⃣ Navigate Complex Data Models](02-navigate-complex-data-models/README.md) · 10 questions
   - This unit covers three advanced Data 360 data modeling topics. First, how marking a Root Key metadata indicator on an indirectly related child DMO lets a data graph refresh without multi-step lookups. Second, how data graphs are secured by tag-based controls (tag propagation) instead of row-level security. Third, how 1:N related attributes are packaged as a JSON block in a data extension field when you activate a segment, plus the limits to design within. It takes about 10 minutes.
3. [3️⃣ Architect Data Clean Rooms](03-architect-data-clean-rooms/README.md) · 10 questions
   - This unit explains how Data 360 clean rooms move from the traditional centralized model to a zero-copy, federated model. A clean room is an execution and governance layer on top of your existing data architecture. It intercepts each query, enforces privacy policies at execution time, and returns only approved, aggregated outputs. The unit covers the prerequisites you must build before provisioning (zero-copy connections, Unified Individuals, Data Spaces) and the provisioning steps. It then covers the Privacy-Enhancing Technologies (PETs): SHA-256 hashing with private joins, aggregation thresholds, and query rate limits. It also covers the Immutable Audit Trail, AI governance with the Einstein Trust Layer, and industry use cases in retail/CPG, financial services, and healthcare and life sciences.
4. [4️⃣ Expose Data with Zero-Copy Data Shares](04-expose-data-with-zero-copy-data-shares/README.md) · 9 questions
   - This unit explains how Data Shares let Data 360 expose data to external platforms such as Snowflake, Databricks and Amazon Redshift without copying it. You learn what a Data Share contains, the platform limits to design around (100 data shares, 20 targets, 250 objects per share), how network authentication differs between Snowflake and Redshift, and how external queries are billed. You also learn how to remove the compute cost by keeping the target and Data 360 on the same cloud (AWS) and in the same region.
5. [5️⃣ Architect Zero Copy Integrations](05-architect-zero-copy-integrations/README.md) · 10 questions
   - This unit covers Zero Copy data federation in Data 360. Zero Copy lets Data 360 read data from external systems without moving or duplicating the raw data. It is the opposite of Data Shares, which push insights out. The unit explains the two federation methods (query federation and file federation), what federated data can and cannot do, and how to use Acceleration (caching) to improve performance and reduce credit consumption. A worked Cumulus Financial scenario shows the cost difference between live queries and a cached approach.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Architect Real-Time Capabilities

- [ ] I can state when to use batch and when to use real-time, with an example of each.
- [ ] I know the real-time data graph must be rooted on the Unified Individual DMO from a batch identity resolution ruleset.
- [ ] I can recall the data graph limits: 25 objects, 5 nested levels, 100 million records, 200 KB, 200 fields and measures, and 100 engagement events or 30 days (720 hours).
- [ ] I can explain the record cache (100 million records, 180 days), its cost trade-off, Disable Record Caching, and session length (30 minutes standard, 48 hours max).
- [ ] I can explain why N:1 is blocked in new real-time data graphs, why 1:N is supported, and how the legacy exception behaves.
- [ ] I know streaming latency is 300 ms and which connectors are used.
- [ ] I know real-time identity resolution forces Exact or Exact Normalized matching, and that fuzzy rules apply later in the next batch run.
- [ ] I can recall the limits for real-time segments (35, no exclusion logic), insights (20, 15 fields, 10 relatedDMOs, sum and count only, Visual Insight Builder only), and data actions (10 per graph).
- [ ] I can describe the licensing difference between Flex Credits and legacy Data Services Credits.

### Navigate Complex Data Models

- [ ] I can define a root key and explain what the Root Key metadata indicator does.
- [ ] I can contrast the legacy multi-step lookup with the optimized root key method.
- [ ] I know where to set the root key (the indirectly related DMO) and which field to pick.
- [ ] I can explain when to use Individual versus Unified Individual as the root.
- [ ] I know that data graphs can nest related objects up to 5 levels deep.
- [ ] I know that RLS is not automatically enforced and that tag-based controls are used instead.
- [ ] I remember that CIOs are all-or-none, while other DMOs and fields are enforced granularly.
- [ ] I know that tags added after graph creation need manual propagation.
- [ ] I can explain how 1:N related attributes are packaged as JSON and parsed with SSJS or AMPscript.
- [ ] I can recall the activation limits: 300 attributes, 4 DMOs in a path, 5 levels, and 150 million records.

### Architect Data Clean Rooms

- [ ] I can contrast centralized clean rooms (copy data to a third party) with the federated, zero-copy model.
- [ ] I know Data 360 does not auto-create zero-copy connections or Data Spaces, so they must be prepared first.
- [ ] I remember clean rooms support accelerated data streams only, not file federation or live-query federation.
- [ ] I can explain why Identity Resolution accuracy affects overlap rates.
- [ ] I can list the provisioning steps: scope to a Data Space, secure connectivity, collaboration templates, Golden Path activation, and consumption monitoring.
- [ ] I know the connectivity options: an AgentExchange package (required for AWS Clean Rooms providers) or the Data Cloud Org Allowlist.
- [ ] I remember Digital Wallet alerts at 50%, 75%, and 90%.
- [ ] I can match each PET to the threat it prevents: SHA-256 and private join for raw PII, aggregation thresholds (for example 100) for small populations, and rate limit (100 queries per 24 hours) for differencing attacks.
- [ ] I can describe what the Immutable Audit Trail DMO captures and why it matters to regulators.
- [ ] I can name the three Einstein Trust Layer protections: zero data retention, toxicity scanning, and dynamic PII masking.
- [ ] I can give one use case each for retail/CPG, financial services, and healthcare.

### Expose Data with Zero-Copy Data Shares

- [ ] Name the three object types a Data Share can contain: DLOs, DMOs and CIOs.
- [ ] Recall the limits: 100 data shares, 20 targets (excluding Data 360 targets), 250 objects per share.
- [ ] Explain why you consolidate into DMOs or CIOs rather than sharing raw DLOs 1:1.
- [ ] Know that new Snowflake targets use Snowflake V2 with an Enrollment ID.
- [ ] Know that legacy Snowflake targets needed Private Connect for Data 360 or temporary IP allowlisting.
- [ ] Know that Redshift doesn't require Private Connect for Data 360.
- [ ] Explain that billing is based on rows returned, not rows stored.
- [ ] Know that same cloud (AWS) plus same region means no rows-accessed credits.

### Architect Zero Copy Integrations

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

## 🔗 Source

- [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣3️⃣ Data 360 Advanced Architecture, Governance and Packaging**](../43-data-360-advanced-architecture-governance-and-packaging/README.md) · [↪️ Next **4️⃣5️⃣ Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../45-data-360-advanced-analytics-ai-modeling-and-unstructured-dat/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
