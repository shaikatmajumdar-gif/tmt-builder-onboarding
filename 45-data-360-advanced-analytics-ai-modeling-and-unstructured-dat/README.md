# Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag) · 4 sections · 46 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣4️⃣ Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../44-data-360-enterprise-data-modeling-real-time-and-external-col/README.md) · [↪️ Next **4️⃣6️⃣ Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../46-data-360-multi-cloud-activation-troubleshooting-and-storytel/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Architect an AI-Infused Semantic Layer](01-architect-an-ai-infused-semantic-layer/README.md) · 10 questions
   - This unit explains how to expose unified Data 360 data to business users, analysts and AI agents through an AI-infused semantic layer. Tableau Next sits natively on Data 360 and queries it live using a zero-copy architecture, so no ETL pipelines or data copies are needed. Tableau Semantics adds a semantic model that translates technical objects into business terms and metrics, giving one source of truth for dashboards, Flows and Agentforce. You also learn to structure the model with dimension hierarchies and global filters, to separate scope from governance, and to anticipate query billing under Data Services Credits and Flex Credits. Pointing the model at pre-aggregated batch Calculated Insights keeps costs down.
2. [2️⃣ Ingest and Process Unstructured Data](02-ingest-and-process-unstructured-data/README.md) · 13 questions
   - This unit explains how Data 360 ingests, models, processes and displays unstructured data such as PDFs, audio, chat transcripts and web pages. You compare structured DLOs with Unstructured Data Lake Objects (UDLOs) and see how UDLOs map to Unstructured Data Model Objects (UDMOs). You then look at ingestion options (managed Agentforce Data Libraries vs connector-based pipelines) and their file size limits. Document AI extracts structured schemas from documents. Advanced parsers (Docling, LLM-assisted preprocessing) handle complex tables and diagrams. Content Harmonization gives users a consistent Content Viewer and engagement telemetry. A four-step diagnostic sequence helps you troubleshoot missing files.
3. [3️⃣ Ground AI with Search Indexes and Retrievers](03-ground-ai-with-search-indexes-and-retrievers/README.md) · 13 questions
   - This unit explains how to ground AI in unstructured data using Data 360 search indexes and retrievers. You learn how documents are chunked and vectorized, how embedding model context windows affect cost and granularity, and how enriched indexing, hybrid search and Autodrop improve relevance. You then see how retrievers (standard, ensemble, dynamic, SQL and search index) connect indexes to Agentforce, Flow, Apex, Prompt Builder and REST APIs. The unit also covers governance with RBAC, ABAC and RLS, testing in the Retriever Playground, index lifecycle management (incremental sync, cascading deletes, rebuilds) and the billing meters for unstructured processing.
4. [4️⃣ Build Predictive AI Models](04-build-predictive-ai-models/README.md) · 10 questions
   - This unit covers how to add predictive AI to Data 360 using AI Models (the new name for Einstein Studio as of the Spring '26 release). You can connect an external model with Bring Your Own Model (BYOM), for example from Amazon SageMaker or Google Vertex AI. You can also train a model from scratch on unified Data 360 data. You then operationalize the predictions in batch with a Batch Data Transform or in real time with Flow Builder. You also need to know the scale limits and how Inferences billing works.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Architect an AI-Infused Semantic Layer

- [ ] Explain zero-copy and why it removes the need for ETL pipelines.
- [ ] State that data freshness depends on the source, and give the example of batch Calculated Insight vs Real-Time Data Graph.
- [ ] Describe what Tableau Semantics does and why it reduces AI hallucination.
- [ ] Describe the Agentforce 'top campaigns last quarter' example.
- [ ] Distinguish dimension hierarchies (drill-down paths) from global filters (non-overridable constraints).
- [ ] Name the governance tools for sensitive data: RBAC, ABAC, RLS and dynamic data masking.
- [ ] Match the billing usage types: Data Queries for Data Services Credits and Data 360 Queries for Flex Credits.
- [ ] Explain how to cut query cost by pointing the model at batch Calculated Insight Objects, not raw DLOs.

### Ingest and Process Unstructured Data

- [ ] Explain how a UDLO differs from a DLO, and list the UDLO attributes it tracks.
- [ ] State that UDLO-to-UDMO mappings are automatic and read-only, and that N:1 mapping is supported.
- [ ] Recall the three-stage flow: UDLO, then UDMO, then Search Index (CDMO and IDMO).
- [ ] Know that search indexes can be built on Large Text Fields without a UDLO.
- [ ] List the supported connectors: S3, GCS, Azure, SharePoint, Confluence, Google Drive and web crawler or sitemap.
- [ ] Compare managed Data Libraries with connector-based pipelines.
- [ ] Memorize the file limits: TXT/HTML 4 MB, audio/video 1 GB or 1 hour, images 20 MB, PDF 100 MB.
- [ ] Distinguish passage retrieval (chunking) from Document AI structured extraction.
- [ ] Recall Document AI triggers (on-arrival auto-extraction vs Flow/Apex) and limits: real-time 10 MB/25 pages, batch 25 MB/100 pages, 50 requests per minute.
- [ ] Compare the Default Layout Parser, LLM visual preprocessing and Docling, and know that LLM parsing is billed as Intelligent Processing.
- [ ] Explain Content Harmonization, its supported formats, the UDMO-only restriction and the telemetry metrics.
- [ ] Run the four-step diagnostic sequence and remember that SELECT * on CDMO or IDMO returns 0 rows.

### Ground AI with Search Indexes and Retrievers

- [ ] Explain chunking and vectorization, and how they differ from Document AI.
- [ ] Recall the limits: 100 indexes, 10 pre-filter fields and 3 GB per day for enriched indexing.
- [ ] Compare the 512-token and 8,000-token embedding models and the cost trade-off.
- [ ] Describe Metadata and Question chunks and how matches resolve to the plain chunk.
- [ ] Explain hybrid search, the fusion ranker and Autodrop.
- [ ] Distinguish ensemble, dynamic, SQL and search index retrievers.
- [ ] List the four invocation patterns: Flow, Apex, Prompt Builder and REST API.
- [ ] Explain why Trust Layer masking does not cover autonomous agents and how RBAC, ABAC and RLS fill the gap.
- [ ] Define Source Recall, Response Time, Context Recall and Context Precision.
- [ ] Know when to use Rebuild, and how incremental sync and cascading deletes work.
- [ ] Name the billing meters and how hybrid search doubles the query records.

### Build Predictive AI Models

- [ ] BYOM: 100 input variables per tenant, 200 rows per real-time request.
- [ ] From scratch: 400 rows minimum, 20 million rows maximum, XGBoost samples 5 million, 2 concurrent training jobs, 50 input variables.
- [ ] Numeric variables are grouped into up to 10 ranges. Text variables keep the top 100 categories, with the rest in 'Other', plus 'Null' or 'Unspecified' (up to 102).
- [ ] Batch Data Transform is for bulk scoring into a target DMO. Real-Time Predictions in Flow Builder is for event-driven use.
- [ ] An inference is the prediction, prescription and top predictors, and it is billed once.
- [ ] Billing applies equally to internal and BYOM models. Org limits are 2,000 active models and 100 active prediction jobs.
- [ ] Einstein Studio was renamed AI Models as of Spring '26.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣4️⃣ Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../44-data-360-enterprise-data-modeling-real-time-and-external-col/README.md) · [↪️ Next **4️⃣6️⃣ Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../46-data-360-multi-cloud-activation-troubleshooting-and-storytel/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
