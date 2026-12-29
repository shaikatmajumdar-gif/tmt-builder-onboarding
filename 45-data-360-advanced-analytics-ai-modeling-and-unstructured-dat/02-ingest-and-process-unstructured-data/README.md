# Ingest and Process Unstructured Data

> [!NOTE]
>
> Section 2 of 4 · Module [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag) · original page: [Ingest and Process Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/ingest-and-process-unstructured-data-2)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 ingests, models, processes and displays unstructured data such as PDFs, audio, chat transcripts and web pages. You compare structured DLOs with Unstructured Data Lake Objects (UDLOs) and see how UDLOs map to Unstructured Data Model Objects (UDMOs). You then look at ingestion options (managed Agentforce Data Libraries vs connector-based pipelines) and their file size limits. Document AI extracts structured schemas from documents. Advanced parsers (Docling, LLM-assisted preprocessing) handle complex tables and diagrams. Content Harmonization gives users a consistent Content Viewer and engagement telemetry. A four-step diagnostic sequence helps you troubleshoot missing files.

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **1️⃣ Architect an AI-Infused Semantic Layer**](../01-architect-an-ai-infused-semantic-layer/README.md) · [↪️ Next **3️⃣ Ground AI with Search Indexes and Retrievers**](../03-ground-ai-with-search-indexes-and-retrievers/README.md)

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

### 1. Unstructured data architecture: DLO vs UDLO

- Structured pipelines ingest tabular rows into Data Lake Objects (DLOs), which are then mapped to Data Model Objects (DMOs).
- Unstructured pipelines use Unstructured Data Lake Objects (UDLOs). A UDLO does not store raw file text in rows. It is a metadata reference to files in external blob storage (Amazon S3, Google Cloud Storage, Azure) or Salesforce repositories.
- A UDLO tracks Content Type, Total Records, File Path (the primary key), Size and Last Updated timestamps.
- Workloads consume unstructured data through Unstructured Data Model Objects (UDMOs).
- When you map a UDLO to a UDMO, field-level mappings are created automatically because the schemas are identical. These mappings are strictly read-only.
- N:1 mapping is supported. For example, you can map case recordings from three regional AWS buckets (three UDLOs) into one consolidated UDMO.
- When you create a UDLO from a deployed data kit, Data 360 automatically maps all the unstructured fields.

### 2. The unstructured data flow

- The flow has three stages: Unstructured Ingestion (UDLO), then Logical Harmonization (UDMO), then Vector & Hybrid Indexing (Search Index).
- Ingestion: the connector or file upload creates the UDLO, capturing file paths, system attributes and metadata pointers without copying binary content.
- Harmonization: you map the UDLO to a UDMO (1:1 or N:1). The UDMO is the standardized logical object used by workloads, security policies and downstream features.
- Indexing: you point a search index at the UDMO. It parses, chunks and vectorizes the content. It automatically materializes Chunk DMOs (CDMOs) and Index DMOs (IDMOs) that hold searchable passages and embeddings.
- You can also configure search indexes directly on Large Text Fields (such as resolution notes, chat logs or long descriptions) on standard or custom DMOs. This grounds agents in free text inside structured CRM records without creating a UDLO.

### 3. Configuring ingestion

- Blob store connectors exist for Amazon S3, Google Cloud Storage and Azure Storage. You must configure file notification pipelines so Data 360 is alerted when new files arrive.
- Dedicated unstructured connectors cover Confluence, Microsoft SharePoint and Google Drive.
- Web Data Sources ingest web pages and documentation using the Web Content Crawler or Web Content Sitemap connectors.
- Native options: users upload files directly into Agentforce Data Libraries, or you ingest file attachments on standard and custom Salesforce objects. These integrate with Retrievers.
- Managed Agentforce Data Libraries give a rapid, curated setup for specific knowledge bases or proofs of concept. You upload local files with no S3 bucket or notification pipeline, and Data 360 manages the UDLOs and UDMOs for you.
- Connector-based UDLO pipelines give automated, enterprise-scale ingestion. They support file notification triggers, high-volume batch refreshes, complex folder hierarchies and fine-grained metadata control.
- File size limits: TXT and HTML are limited to 4 MB, and larger files are added to the UDLO but not chunked or vectorized. Audio and video are limited to 1 GB or 1 hour. Images (JPEG, PNG) are limited to 20 MB. PDFs can be up to 100 MB.

### 4. Document AI

- Document AI reads unstructured or semi-structured documents such as invoices, resumes, purchase orders and lab reports. It extracts data into a structured DLO with a defined schema, which can be mapped to DMOs.
- Two outcomes: passage retrieval (chunking and embeddings for RAG search), and structured schema extraction (key-value pairs, tables and visual elements into DLO fields, or JSON output via API).
- Schema-defined Document AI beats standard LLM OCR because it enforces a strict output schema instead of returning unstructured text dumps. It extracts only the fields you define, not every data point.
- Source Object Auto-Extraction (On Arrival) is configured on a UDMO. When a new document lands in the bucket or Data Library, Document AI parses it and populates the target DLO.
- Flow / Apex On-Demand (Real-Time) is triggered programmatically when a business event occurs.
- Real-time limits: files up to 10 MB and 25 pages per document (PDF, Word or PowerPoint).
- Batch limits: files up to 25 MB and 100 pages per PDF.
- Throughput across all Document AI functions is a maximum of 50 requests per minute.

### 5. Advanced document parsing for search indexes

- Search index pipelines parse documents into text chunks for vectorization and RAG. This is different from Document AI, which extracts schemas into DLOs.
- Default Layout Parser: built-in settings for standard linear, un-nested layouts (PDF, HTML, DOCX, PPTX).
- LLM-Assisted Visual Data Preprocessing: uses LLMs to target and extract context from visual elements, charts and tables rather than processing the whole document.
- Docling Parser: a third-party framework combining multiple open-source models for advanced layout understanding and table extraction across documents, spreadsheets, presentations and web pages.
- Docling plus LLM-based image processing interprets RACI flowcharts and process maps (arrows, decision nodes, swim lanes) as structured sequential processes instead of disconnected labels.
- For nested multi-level tables, it preserves multi-tiered headers, merged cells and column hierarchies across chunk boundaries, so the LLM doesn't misattribute row attributes.
- Billing: LLM-based parsing, LLM visual data preprocessing and LLM-assisted image processing route content to LLMs. They are billed against the Intelligent Processing usage type (Data 360 Intelligent Processing under Flex Credits), not standard unstructured processing.

### 6. Content Harmonization and troubleshooting

- Content Harmonization transforms Word, PDF, HTML and Markdown sources into a single normalized schema. Users read files consistently in the Content Viewer, available in Data Explorer or in the Service Cloud Enterprise Knowledge component.
- Enabling harmonization automatically creates an engagement telemetry data stream and DLO. It tracks Document View, Scroll Depth and Page Exits, which shows whether content is failing users.
- Harmonization is supported only for files ingested through UDMOs. Files ingested through standard DMOs, including file attachment UDMOs, are not harmonized.
- Diagnostic step 1, verify source ingestion: check the UDLO in Data Explorer for File Path, File Size and Content Type.
- Diagnostic step 2, validate processing status: inspect the UDMO processing status in Data Explorer.
- Diagnostic step 3, inspect chunk and vector outputs: check Records Processed and Chunks Created in the search index Process History tab. SELECT * on Chunk and Index DMOs is not supported and returns 0 rows, so run a scoped `vector_search` query in Query Editor filtered by `SourceRecordId__c`.
- Diagnostic step 4, execute a retrieval test: use the Retriever Playground or Query API to confirm relevant chunks come back with appropriate similarity scores and filters.
- The next unit covers configuring search indexes and retrievers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| DLO | Data Lake Object. Stores structured, tabular ingested data and is mapped to DMOs. |
| UDLO | Unstructured Data Lake Object. A metadata reference to files in external blob storage or Salesforce repositories. It tracks Content Type, Total Records, File Path (primary key), Size and Last Updated. |
| UDMO | Unstructured Data Model Object. The standardized logical object that workloads consume. UDLO-to-UDMO field mappings are automatic and read-only. |
| CDMO | Chunk Data Model Object. Created automatically by a search index to store searchable text passages. |
| IDMO | Index Data Model Object. Created automatically by a search index to store numerical embeddings. |
| Agentforce Data Library | A managed, native way to upload files directly in Salesforce. Data 360 manages the underlying UDLOs and UDMOs. |
| Document AI | A Data 360 capability that extracts defined schema fields (key-value pairs, tables) from complex documents into DLOs or JSON. |
| Docling Parser | A third-party parsing framework combining open-source models for advanced layout understanding and table extraction. |
| Content Harmonization | A feature that normalizes Word, PDF, HTML and Markdown into one schema for the Content Viewer. It also creates an engagement telemetry stream. |
| Content Viewer | The viewer for harmonized files, available in Data Explorer and the Service Cloud Enterprise Knowledge component. |
| Intelligent Processing | The usage type billed when LLM-based parsing, visual preprocessing or image processing is used. |
| Large Text Field | A long free-text field on a standard or custom DMO that can be indexed directly without a UDLO. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary architectural difference between a standard DLO and a UDLO?

- [ ] A. A UDLO physically stores audio files in the local database, while a DLO deletes them.
- [ ] B. A DLO is restricted to 4 MB files, while a UDLO can store unlimited relational data.
- [x] **C. A standard DLO physically stores ingested data, while a UDLO acts as a reference to files stored in an external blob store.** ✅
- [ ] D. A UDLO requires manual SQL queries to build, while a DLO is generated randomly by AI.

**Answer:** C

> [!TIP]
>
> **Why:** A UDLO is a metadata reference (file path, size, content type and so on) to files in external blob storage or Salesforce repositories. A DLO stores the ingested tabular data. The other options invent behaviors that don't exist.

### Question 2

How does Data 360 handle field-level mappings when you map an Unstructured Data Lake Object (UDLO) to an Unstructured Data Model Object (UDMO)?

- [ ] A. You must write a custom data transform to map the fields.
- [x] **B. Data 360 automatically maps all identical fields, and the field-level mappings are strictly read-only.** ✅
- [ ] C. The system maps the fields, but allows you to overwrite the primary key.
- [ ] D. Data 360 forces the user to utilize the Auto Mapping ML model to guess the fields.

**Answer:** B

> [!TIP]
>
> **Why:** The UDLO and UDMO schemas are identical, so mappings are created automatically. They are read-only, so no custom transform or key overwrite is possible.

### Question 3

When Content Harmonization is enabled, what information does the automatically generated engagement telemetry DLO track?

- [ ] A. The exact geographic coordinates of the external blob store where the file resides.
- [ ] B. The total number of rows extracted by Document AI.
- [ ] C. The IP addresses of the internal Data 360 processing servers.
- [x] **D. User interaction metrics inside the Content Viewer, such as Document View, Page Exit, and Scroll Depth.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Telemetry tracks how users interact with the Content Viewer: Document View, Scroll Depth and Page Exits. The other options are unrelated to engagement.

### Question 4

When architecting a real-time solution that uses Document AI to extract structured data from PDF files, what hard platform limit must you enforce?

- [ ] A. The PDF must be uploaded directly from a MuleSoft Direct connector.
- [x] **B. The PDF cannot exceed 10 MB in size or a maximum of 25 pages.** ✅
- [ ] C. The PDF must first be harmonized into an HTML file.
- [ ] D. The PDF can only be processed if it contains a verified customer email address.

**Answer:** B

> [!TIP]
>
> **Why:** Real-time (transactional) Document AI processing supports files up to 10 MB and 25 pages. Batch allows 25 MB and 100 pages. The other options are not requirements.

### Question 5

Which sequence describes the unstructured data flow for AI grounding?

- [ ] A. Search Index, then UDMO, then UDLO
- [x] **B. UDLO, then UDMO, then Search Index** ✅
- [ ] C. UDMO, then UDLO, then Search Index
- [ ] D. DLO, then DMO, then UDLO

**Answer:** B

> [!TIP]
>
> **Why:** Files are ingested as a UDLO, harmonized logically into a UDMO, and then a search index is pointed at the UDMO to chunk and vectorize.

### Question 6

A 6 MB HTML file is ingested. What happens?

- [ ] A. It is chunked and vectorized normally.
- [x] **B. It is added to the UDLO but not chunked or vectorized for search indexing.** ✅
- [ ] C. Ingestion fails and no UDLO record is created.
- [ ] D. It is automatically split into two 3 MB files.

**Answer:** B

> [!TIP]
>
> **Why:** TXT and HTML files are limited to 4 MB. Larger files are added to the UDLO but are not chunked or vectorized.

### Question 7

Which are valid ways to ingest unstructured data into Data 360? (Select all that apply.)

- [x] **A. Amazon S3, Google Cloud Storage or Azure connectors** ✅
- [x] **B. Microsoft SharePoint, Confluence or Google Drive unstructured connectors** ✅
- [x] **C. Uploading files directly into an Agentforce Data Library** ✅
- [x] **D. Web Content Crawler or Web Content Sitemap connectors** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are described ingestion approaches: blob store connectors, enterprise repository connectors, native Data Library uploads and web data source connectors.

### Question 8

Which statement about Document AI is correct?

- [ ] A. It extracts every data point in a file automatically.
- [x] **B. It extracts only the fields you define in your schema and enforces a strict output schema.** ✅
- [ ] C. It can only be triggered through Flow, not on file arrival.
- [ ] D. It has no throughput limits.

**Answer:** B

> [!TIP]
>
> **Why:** Document AI is schema-defined and pulls only the explicitly defined fields. It can also run on arrival via a UDMO, and it is limited to 50 requests per minute across all functions.

### Question 9

Which parsing option best preserves multi-tiered headers and merged cells in nested tables, and interprets RACI flowcharts as sequential processes?

- [ ] A. Default Layout Parser alone
- [x] **B. Docling Parser combined with LLM-based image processing** ✅
- [ ] C. A SELECT * query on the Chunk DMO
- [ ] D. Content Harmonization

**Answer:** B

> [!TIP]
>
> **Why:** Docling with LLM-based image processing reconstructs complex visuals. The default layout parser suits linear, un-nested layouts.

### Question 10

Under which usage type is LLM-based parsing or LLM visual data preprocessing billed?

- [ ] A. Standard unstructured processing
- [x] **B. Intelligent Processing (Data 360 Intelligent Processing under Flex Credits)** ✅
- [ ] C. Segmentation
- [ ] D. Data Storage

**Answer:** B

> [!TIP]
>
> **Why:** These features route content to LLMs, so consumption is billed against Intelligent Processing instead of standard unstructured processing.

### Question 11

Which files can be harmonized by Content Harmonization?

- [x] **A. Files ingested through UDMOs, in Word, PDF, HTML or Markdown formats** ✅
- [ ] B. Any file ingested through a standard DMO, including file attachment UDMOs
- [ ] C. Only audio and video files
- [ ] D. Only images

**Answer:** A

> [!TIP]
>
> **Why:** Harmonization supports Word, PDF, HTML and Markdown files ingested through UDMOs. Files ingested through standard DMOs, including file attachment UDMOs, are not harmonized.

### Question 12

A file isn't appearing in agent responses, and you've confirmed the UDLO and UDMO processing status are fine. How do you inspect the generated chunks?

- [ ] A. Run SELECT * on the Chunk DMO
- [x] **B. Run a scoped `vector_search` query in Query Editor filtered by `SourceRecordId__c`** ✅
- [ ] C. Delete and re-create the UDLO
- [ ] D. Check the Content Viewer telemetry

**Answer:** B

> [!TIP]
>
> **Why:** Direct SELECT * queries on Chunk and Index DMOs are unsupported and return 0 rows. Use a scoped `vector_search` filtered by `SourceRecordId__c`, and check Records Processed and Chunks Created in Process History.

### Question 13

When is a managed Agentforce Data Library a better fit than a connector-based UDLO pipeline?

- [ ] A. High-volume batch refreshes with complex folder hierarchies
- [x] **B. A rapid, curated knowledge base or proof of concept with no external bucket or notification pipeline** ✅
- [ ] C. Automated file notification triggers from S3
- [ ] D. Fine-grained metadata control

**Answer:** B

> [!TIP]
>
> **Why:** Data Libraries let you upload files locally and Data 360 manages the UDLOs and UDMOs. The other options describe strengths of connector-based pipelines.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | D |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, C, D |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | A |
| 12 | B |
| 13 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Ingest and Process Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/ingest-and-process-unstructured-data-2)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **1️⃣ Architect an AI-Infused Semantic Layer**](../01-architect-an-ai-infused-semantic-layer/README.md) · [↪️ Next **3️⃣ Ground AI with Search Indexes and Retrievers**](../03-ground-ai-with-search-indexes-and-retrievers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
