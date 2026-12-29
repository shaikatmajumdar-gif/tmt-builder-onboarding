# Data 360 Trusted Data for Agentforce

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Trusted Data for Agentforce](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce) · 3 sections · 26 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣2️⃣ Data 360 Data Governance and Security**](../32-data-360-data-governance-and-security/README.md) · [↪️ Next **3️⃣4️⃣ Data 360 Technical Objection Handling: Quick Look**](../34-data-360-technical-objection-handling-quick-look/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Ground AI with Unified and Unstructured Data](01-ground-ai-with-unified-and-unstructured-data/README.md) · 9 questions
   - This unit explains why Data 360 is the prerequisite for trustworthy AI with Agentforce. Without deep context about the customer and the business, an agent can only give generic answers. Data 360 consolidates disparate data sources into unified customer profiles (structured data grounded in the Customer 360 Data Model). It also ingests and indexes unstructured data such as PDFs, HTML, social content, web content and chat logs, so agents can be grounded with Retrieval Augmented Generation (RAG). Combining both kinds of data turns a generic chatbot into a trusted, context-aware agent that gives accurate, personalized answers.
2. [2️⃣ Ingest and Process Unstructured Data](02-ingest-and-process-unstructured-data/README.md) · 9 questions
   - This unit explains how unstructured data (text documents, PDFs, audio files, emails and other multimedia) is brought into Data 360 so that Agentforce and generative AI can use it. Unstructured data has no consistent format, so it is referenced by Unstructured Data Lake Objects (UDLOs) instead of being copied into tabular rows. You can ingest files in two ways: from external blob storage such as Amazon S3 or Google Cloud Storage, or by uploading files directly into the Agentforce Data Library. Once files are referenced, Document AI uses Large Language Models (LLMs) to extract structured information from complex documents such as invoices, applications and resumes.
3. [3️⃣ Configure Search Indexes and Retrievers](03-configure-search-indexes-and-retrievers/README.md) · 8 questions
   - This unit explains how unstructured data that has already been ingested into Data 360 is made usable by Agentforce. First the system chunks files into small, meaningful pieces and converts them into vector embeddings. You then choose a Vector (semantic) or Hybrid search index. Finally, a Retriever acts as the logical layer between the search service and AI applications. It enables Retrieval Augmented Generation (RAG), which grounds LLM responses in accurate, current and pertinent enterprise data.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Ground AI with Unified and Unstructured Data

- [ ] I can explain why Data 360 is the prerequisite for trustworthy AI.
- [ ] I can describe how unified profiles and the Customer 360 Data Model ground Agentforce.
- [ ] I can give examples of structured and unstructured data.
- [ ] I can say what RAG does and why it improves responses.
- [ ] I can explain the business value of combining structured and unstructured data, using the Auto Policy example.

### Ingest and Process Unstructured Data

- [ ] I can explain why unstructured data uses UDLOs instead of standard DLOs.
- [ ] I can name the metadata a UDLO holds: File Path, Content Type and Size.
- [ ] I can contrast external blob storage ingestion with direct upload to the Agentforce Data Library.
- [ ] I know external stores need file notification pipelines.
- [ ] I know the Data Library automatically manages the underlying UDLOs and UDMOs.
- [ ] I can describe how Document AI uses LLMs to extract structured data from invoices, applications and resumes.
- [ ] I can state that search indexes handle chunking of standard text.

### Configure Search Indexes and Retrievers

- [ ] Explain why ingesting a file into a UDLO is not enough for AI use.
- [ ] Define chunking and vector embeddings.
- [ ] Contrast Vector (semantic) and Hybrid search indexes.
- [ ] State the role of a Retriever as the logical layer between the search service and AI apps.
- [ ] Define RAG and list where retrieved chunks are injected: Data Libraries, Prompt Templates and Flows.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Trusted Data for Agentforce](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣2️⃣ Data 360 Data Governance and Security**](../32-data-360-data-governance-and-security/README.md) · [↪️ Next **3️⃣4️⃣ Data 360 Technical Objection Handling: Quick Look**](../34-data-360-technical-objection-handling-quick-look/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
