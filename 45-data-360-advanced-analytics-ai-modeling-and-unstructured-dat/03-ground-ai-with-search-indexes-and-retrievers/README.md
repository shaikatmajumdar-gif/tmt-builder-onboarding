# Ground AI with Search Indexes and Retrievers

> [!NOTE]
>
> Section 3 of 4 · Module [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag) · original page: [Ground AI with Search Indexes and Retrievers](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/ground-ai-with-search-indexes-and-retrievers)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to ground AI in unstructured data using Data 360 search indexes and retrievers. You learn how documents are chunked and vectorized, how embedding model context windows affect cost and granularity, and how enriched indexing, hybrid search and Autodrop improve relevance. You then see how retrievers (standard, ensemble, dynamic, SQL and search index) connect indexes to Agentforce, Flow, Apex, Prompt Builder and REST APIs. The unit also covers governance with RBAC, ABAC and RLS, testing in the Retriever Playground, index lifecycle management (incremental sync, cascading deletes, rebuilds) and the billing meters for unstructured processing.

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md) · [↪️ Next **4️⃣ Build Predictive AI Models**](../04-build-predictive-ai-models/README.md)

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

### 1. Chunking and vectorization

- LLMs cannot process whole document repositories in one prompt at runtime, so search indexes chunk and vectorize unstructured data.
- Creating a search index automatically performs chunking (breaking documents into semantically meaningful segments) and vectorization (turning chunks into numerical vector embeddings that measure semantic similarity).
- Document AI extracts specific values from complex files into structured Data Lake Objects. Chunking breaks documents into segments for vector search. They serve different purposes.
- Audio and video files are first transcribed to text, and the transcript is then chunked and vectorized.
- Data 360 generates derived chunk and vector Data Model Objects (DMOs) to store the searchable data.
- Limits: up to 100 search indexes per Data 360 instance, up to 10 fields for pre-filtering, and up to 3 GB of unstructured data per day for enriched indexing.

### 2. Context-window economics and embedding models

- An embedding model's context window is the maximum number of tokens it can vectorize in a single chunk.
- E5-large-v2 and Multilingual-E5-large have 512-token windows. They give compact embeddings for granular passage retrieval and smaller chunks, which reduce prompt token bloat and LLM cost per query. Multi-topic documents may need more chunks.
- SFR-v2-small has an 8,000-token window. It keeps broader context, such as full reports or long policies, in one chunk, but it increases token consumption when chunks are injected into prompts.
- Retrieved chunks are injected into downstream LLM prompts during RAG, so the model choice affects retrieval granularity and inference cost.

### 3. Enriched indexing

- Enriched Indexing can be enabled on vector or hybrid search indexes. An LLM generates two extra derived chunks during indexing.
- Metadata chunks summarize key concepts, title, topic overview, keywords and extracted entities such as dates, organizations and monetary values.
- Question chunks are natural-language questions that the raw chunk answers.
- At runtime, vector and keyword queries match against Plain, Metadata and Question chunks. A match on a derived chunk is resolved back to the original plain text chunk, which is returned to the LLM.
- Enriched indexing is capped at 3 GB per day. It completes within 24 hours, or 2 hours for datasets under 200 MB.

### 4. Hybrid search and Autodrop

- Keyword search finds exact word matches. Vector search finds conceptual similarity. Each alone can return incomplete results.
- Hybrid search merges keyword and vector results, and the Hybrid Search Fusion Ranker reranks the merged results.
- Hybrid Search Autodrop filters out results that show a sharp, sudden drop in relevance score, so only the highest-tier context reaches the LLM.
- Example: keyword matching finds a specific error code in chat logs while vector search finds the most conceptually relevant knowledge article.

### 5. Retrievers

- A Retriever is the logical layer between the Data 360 search service and solutions such as Agentforce, prompt templates and Flow. It is a reusable, versioned, packageable artifact, so search logic is not hardcoded into each agent.
- Ensemble Retrievers run several retrievers, combine and rerank their results, and return one unified response.
- Dynamic Retrievers are used in Prompt Builder. They define a placeholder variable that is resolved at run time.
- Advanced patterns include Dynamic Intent Routing (route queries to domain-specific indexes using runtime prompt variables) and a Web Retriever (query external search APIs when internal indexes return low relevance).
- Custom SQL Retrievers query structured DMOs with SQL for real-time attributes, such as account balances or loan status, from CRM tables or Zero Copy sources like Snowflake and Databricks.
- Search Index Retrievers query vector or hybrid indexes for passages from unstructured documents.
- An ensemble of SQL and search index retrievers merges structured values and unstructured passages into one grounded context block for the LLM.

### 6. Code RAG, security and governance

- Code RAG, invoked via Apex or APIs, retrieves raw chunks. Its Hybrid Score Breakdown separates the Keyword (BM25) score from the Semantic (Vector Distance) score, so you can write custom deterministic logic based on match quality.
- Retrieved payloads route through the Einstein Trust Layer, which enforces zero-data retention.
- Trust Layer pattern-based and field-based masking is disabled for autonomous agents, including prompt templates invoked through agent actions. Direct user-facing prompt templates can still use masking.
- Enforce security at the data tier with RBAC, ABAC and RLS policies on the underlying DMOs.
- Data 360 checks the user or agent context against object, field and row-level policies before returning passages. Derived chunk and index objects inherit the access policies of their source DMO.

### 7. Invocation patterns

- Flow Builder: use the Get Records element or dedicated RAG flow actions in record-triggered, screen or autolaunched flows.
- Apex: invoke retrievers via ConnectApi or custom invocable methods, pass dynamic filter variables at runtime, and parse the returned chunks.
- Prompt Builder: map retrievers to prompt inputs and apply runtime dynamic filters such as `{!$Record.Category__c}`.
- Connect REST API: execute retrievers from custom web apps, mobile apps or external agentic frameworks.

### 8. Retriever Playground

- Test retrievers in the Retriever Playground within AI Models before production.
- Source Recall Score is the percentage of test data chunks returned in the top results relative to total test chunks.
- Response Time is retrieval latency in milliseconds.
- Context Recall measures whether the retrieved chunks capture all the facts needed to answer the query.
- Context Precision measures how well the retriever ranks relevant chunks above irrelevant ones.
- Standard Citations automatically generate source links, section headers and chunk snippets. Custom Citations map custom URL paths and labels from fields on the source DMO. Both help users verify answers and catch hallucinations.

### 9. Index updates and deletions

- Incremental synchronization: on scheduled refreshes, only added or modified records in the source DMO or UDMO are processed. Chunks and embeddings are updated without reprocessing unchanged files.
- Cascading deletions: deleting a source record automatically removes its transcripts, chunks and vector embeddings from the index.
- Use Rebuild only when you change structural settings such as the chunking strategy, parser or embedding model. Do not use it to troubleshoot ingestion issues, because reprocessing the whole index consumes significant credits.

### 10. Billing for unstructured processing

- Billing applies to both Data Services Credits (legacy) and Flex Credits contracts.
- Unstructured Data Processed is billed in MB without AI extraction. It is metered once across chunking and vectorization, so a 100 MB PDF is billed as 100 MB.
- Intelligent Processing is billed in MB when AI-assisted features are used: LLM parsing, visual preprocessing, image captioning or Intelligent Context prototyping. If any part of a document triggers LLM visual preprocessing, the whole file size goes to this meter.
- Data Queries are billed on records processed. Vector search counts the vector records in the index. Hybrid search counts both vector and keyword records, which doubles the records processed.
- Generative Prompts for enriched indexing are metered as Standard Prompts under Flex Credits in 2,000-token increments, rounded up.
- Code Extension Compute Units are incurred by custom Python (BYO-Python) chunking. They are metered by worker size (Large to 4X-Large) and run time, plus up to 1 hour of standby.
- Chunk DMOs, Index DMOs, audio transcripts and telemetry objects consume Data 360 storage.
- To attribute query costs to agents, templates or integrations, inspect `CorrelationIdentifier__c` in Digital Wallet billing events (the `TenantEnrichedUsageEvent` DLO).

### 11. Intelligent Context prototyping

- Prompt-driven prototyping in Intelligent Context validates chunking boundaries and prepended metadata before tenant-wide deployment.
- Metadata prepending attaches parent fields, such as Document Title and Category, to chunk text before vectorization. This gives chunks the context from parent document headers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Chunking | Breaking large unstructured documents into manageable, semantically meaningful segments. |
| Vector embedding | A numerical representation of text that measures semantic similarity between pieces of content. |
| Context window (embedding model) | The maximum number of tokens an embedding model can vectorize in a single chunk. |
| Enriched Indexing | An option on vector or hybrid indexes where an LLM generates Metadata and Question chunks that point back to the original plain chunk. |
| Hybrid search | Search that merges keyword and vector results and reranks them with a fusion ranker. |
| Autodrop | A hybrid search feature that removes results after a sharp, sudden drop in relevance score. |
| Retriever | A reusable, versioned, packageable logical layer between Data 360 search and Agentforce, prompt templates or Flow. |
| Ensemble Retriever | A retriever that runs multiple retrievers, combines and reranks their results, and returns a unified response. |
| Dynamic Retriever | A retriever for Prompt Builder with a placeholder variable resolved at run time. |
| Custom SQL Retriever | A retriever that queries structured DMOs with SQL, including Zero Copy sources. |
| Hybrid Score Breakdown | A Code RAG output that separates the Keyword (BM25) score from the Semantic (Vector Distance) score. |
| Context Precision | A Retriever Playground metric for how well relevant chunks are ranked above irrelevant ones. |
| Context Recall | A Retriever Playground metric for whether the retrieved chunks contain all the facts needed to answer the query. |
| Source Recall Score | The percentage of test data chunks returned in the top results relative to total test chunks. |
| ABAC / RLS / RBAC | Attribute-based, row-level and role-based access controls enforced on DMOs, which derived chunk and index objects inherit. |
| Metadata prepending | Attaching parent fields such as Document Title and Category to chunk text before vectorization. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

During retrieval testing, an LLM generates inaccurate responses because text chunks lack context from parent document headers. Which configuration resolves this?

- [ ] A. Increase the search index candidate pool size from 100 to 500.
- [x] **B. Configure metadata prepending to automatically attach parent fields (such as Document Title and Category) to chunk text before vectorization.** ✅
- [ ] C. Enable LLM-based visual preprocessing on all text-only files.
- [ ] D. Rebuild the search index using standard fixed-size chunking with zero overlap.

**Answer:** B

> [!TIP]
>
> **Why:** Metadata prepending attaches parent fields such as title and category to each chunk before vectorization, so each chunk carries its document context. A bigger candidate pool does not add context. Visual preprocessing is for tables and images, not text-only files, and it adds cost. Fixed-size chunking with zero overlap would not add header context.

### Question 2

An Agentforce Service Agent must resolve customer inquiries by simultaneously querying live external records (via Zero Copy) and unstructured PDF policy documents. Which retriever architecture should you deploy?

- [ ] A. Configure a single standard Vector Search Index spanning both Snowflake DMOs and PDF UDMOs.
- [ ] B. Rely on Einstein Trust Layer prompt masking to synthesize the structured and unstructured data.
- [x] **C. Configure an Ensemble Retriever that combines an authorized structured query (zero-copy DMO) with an unstructured document retriever into a unified context payload.** ✅
- [ ] D. Export Snowflake data into flat CSV files and upload them to an Agentforce Data Library.

**Answer:** C

> [!TIP]
>
> **Why:** An Ensemble Retriever combines a SQL retriever on the zero-copy DMO with a search index retriever on the PDFs and merges them into one grounded context. A vector index is for unstructured text. Trust Layer masking does not synthesize data. Exporting to CSV loses the live, real-time access.

### Question 3

In the Retriever Playground, all source passages needed to answer a query were retrieved, but irrelevant passages were ranked at the top of the context window. Which metric diagnoses this ranking issue?

- [ ] A. Source Recall
- [ ] B. Response Latency
- [x] **C. Context Precision** ✅
- [ ] D. Keyword Score (BM25)

**Answer:** C

> [!TIP]
>
> **Why:** Context Precision measures whether relevant chunks are ranked above irrelevant ones. Recall is already satisfied here, because everything needed was retrieved. Latency measures speed. BM25 is only a keyword score component.

### Question 4

Which embedding model has an 8,000-token context window and suits long policy documents, at the cost of more tokens injected into prompts?

- [ ] A. E5-large-v2
- [ ] B. Multilingual-E5-large
- [x] **C. SFR-v2-small** ✅
- [ ] D. None of these

**Answer:** C

> [!TIP]
>
> **Why:** SFR-v2-small has an 8,000-token window. The two E5 models have 512-token windows.

### Question 5

Which statements about enriched indexing are true? (Select all that apply.)

- [x] **A. It generates Metadata chunks and Question chunks using an LLM.** ✅
- [x] **B. A match on a derived chunk returns the original plain text chunk.** ✅
- [x] **C. It is capped at 3 GB of unstructured data per day.** ✅
- [ ] D. It is available only for keyword-only indexes.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Enriched indexing uses an LLM to make Metadata and Question chunks, resolves matches back to the plain chunk, and is limited to 3 GB per day. It applies to vector or hybrid indexes, not keyword-only ones.

### Question 6

What does Hybrid Search Autodrop do?

- [ ] A. Deletes old chunks from the index automatically.
- [x] **B. Filters out results that show a sharp, sudden drop in relevance score.** ✅
- [ ] C. Halves the number of records billed for hybrid queries.
- [ ] D. Disables keyword search when vector scores are high.

**Answer:** B

> [!TIP]
>
> **Why:** Autodrop removes results after a sharp relevance drop so only the top-tier context reaches the LLM. It does not delete chunks or change billing.

### Question 7

Trust Layer masking is disabled for autonomous agents. How should you protect sensitive data retrieved for agents?

- [x] **A. Enforce RBAC, ABAC and RLS policies on the underlying DMOs in Data 360.** ✅
- [ ] B. Rely on zero-data retention to hide fields from the agent.
- [ ] C. Use Rebuild on the index regularly.
- [ ] D. Use a larger embedding model.

**Answer:** A

> [!TIP]
>
> **Why:** Governance is enforced at the data tier with policy-based controls, and derived chunk and index objects inherit the source DMO policies. Zero-data retention concerns model providers storing data, not access. Rebuild and model size are unrelated to security.

### Question 8

A source record is deleted from the DMO. What happens in the search index?

- [ ] A. Nothing until you click Rebuild.
- [ ] B. Its chunks remain but are hidden.
- [x] **C. Deletion cascades and removes its transcripts, chunks and vector embeddings.** ✅
- [ ] D. Only the vector embeddings are removed.

**Answer:** C

> [!TIP]
>
> **Why:** Data 360 cascades deletions automatically, removing all associated transcripts, chunks and embeddings.

### Question 9

When should you use the Rebuild action on a search index?

- [ ] A. To troubleshoot ingestion issues.
- [x] **B. After changing structural settings such as the chunking strategy, parser or embedding model.** ✅
- [ ] C. After every scheduled refresh.
- [ ] D. Whenever a new file is added.

**Answer:** B

> [!TIP]
>
> **Why:** Rebuild reprocesses the whole index and uses significant credits, so use it only for structural changes. New or updated files are handled by incremental synchronization.

### Question 10

A 100 MB PDF is chunked and vectorized with no AI extraction. How much is billed under Unstructured Data Processed?

- [ ] A. 50 MB
- [x] **B. 100 MB** ✅
- [ ] C. 200 MB
- [ ] D. It is billed only as Intelligent Processing

**Answer:** B

> [!TIP]
>
> **Why:** The data is metered once across chunking and vectorization, so it is billed as 100 MB, not 200 MB.

### Question 11

Why does hybrid search cost more than vector search under Data Queries?

- [ ] A. It uses the 8,000-token model.
- [x] **B. It counts both vector and keyword records, doubling the records processed.** ✅
- [ ] C. It always triggers Intelligent Processing.
- [ ] D. It uses Code Extension Compute Units.

**Answer:** B

> [!TIP]
>
> **Why:** Vector search counts the vector records in the index. Hybrid search counts both vector and keyword records.

### Question 12

Which field helps attribute search query costs to specific agents, templates or integrations?

- [x] **A. `CorrelationIdentifier__c` in Digital Wallet billing events** ✅
- [ ] B. `TenantEnrichedUsageEvent` name only
- [ ] C. The chunk DMO name
- [ ] D. The retriever API name

**Answer:** A

> [!TIP]
>
> **Why:** `CorrelationIdentifier__c`, recorded in the `TenantEnrichedUsageEvent` DLO, lets you attribute consumption to Agentforce sessions, users and workflows.

### Question 13

What does Code RAG's Hybrid Score Breakdown provide?

- [ ] A. A single blended score only.
- [x] **B. Separate Keyword (BM25) and Semantic (Vector Distance) scores.** ✅
- [ ] C. Billing totals per query.
- [ ] D. Citations for each chunk.

**Answer:** B

> [!TIP]
>
> **Why:** It isolates the BM25 and vector distance scores so you can build custom deterministic logic based on match quality.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | C |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | A |
| 8 | C |
| 9 | B |
| 10 | B |
| 11 | B |
| 12 | A |
| 13 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Ground AI with Search Indexes and Retrievers](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/ground-ai-with-search-indexes-and-retrievers)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md) · [↪️ Next **4️⃣ Build Predictive AI Models**](../04-build-predictive-ai-models/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
