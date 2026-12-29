# Ingest and Process Unstructured Data

> [!NOTE]
>
> Section 2 of 3 · Module [Data 360 Trusted Data for Agentforce](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce) · original page: [Ingest and Process Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/ingest-and-process-unstructured-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how unstructured data (text documents, PDFs, audio files, emails and other multimedia) is brought into Data 360 so that Agentforce and generative AI can use it. Unstructured data has no consistent format, so it is referenced by Unstructured Data Lake Objects (UDLOs) instead of being copied into tabular rows. You can ingest files in two ways: from external blob storage such as Amazon S3 or Google Cloud Storage, or by uploading files directly into the Agentforce Data Library. Once files are referenced, Document AI uses Large Language Models (LLMs) to extract structured information from complex documents such as invoices, applications and resumes.

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [⬅️ Previous **1️⃣ Ground AI with Unified and Unstructured Data**](../01-ground-ai-with-unified-and-unstructured-data/README.md) · [↪️ Next **3️⃣ Configure Search Indexes and Retrievers**](../03-configure-search-indexes-and-retrievers/README.md)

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

### 1. The unstructured ingestion workflow

- Standard tabular data (CSVs, CRM records) is ingested into standard Data Lake Objects (DLOs). Unstructured data needs a different approach.
- Data 360 does not copy the raw text of a 50-page PDF into a database row. It uses Unstructured Data Lake Objects (UDLOs).
- A UDLO is a container that references unstructured files such as PDFs, audio files and emails. It does not store tabular rows and columns of the file content.
- When you configure an unstructured data connector, the system creates a UDLO. The UDLO holds metadata such as File Path, Content Type and Size. This metadata points to the actual files in an external blob store such as Amazon S3 or Google Cloud Storage.

### 2. Two paths to ingestion

- External Blob Storage (high volume, automated): use connectors to external stores such as Amazon S3 or Google Cloud Storage. The UDLO metadata points to files in those buckets. This path suits enterprise-scale ingestion.
- For external stores, you must configure file notification pipelines so Data 360 knows when new unstructured files arrive.
- Agentforce Data Library (curated, direct): upload local files directly into the Agentforce Data Library. This bypasses external blob stores, so no Amazon S3 bucket is needed.
- The Data Library automatically manages the underlying UDLOs and UDMOs. This speeds up time-to-value for smaller, high-priority AI deployments, curated knowledge bases and proof-of-concept prototyping.

### 3. Processing files and Document AI

- After files are referenced in Data 360, they must be processed so AI agents can read and understand them.
- Search indexes handle the chunking of standard text.
- Document AI uses Large Language Models (LLMs) to parse and extract valuable, structured information from complex unstructured documents such as invoices, applications and resumes.
- The extracted data can be used by Agentforce or in downstream analytics. This turns trapped documents into actionable intelligence for AI agents.

### 4. Resources named in the unit

- Salesforce Help: Using Unstructured Data in Data 360.
- Salesforce Help: Document AI.
- Salesforce Help: Billing Considerations for Unstructured Data and Search Index.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Unstructured data | Data that lacks a consistent format, such as text documents, PDFs, audio files, emails and multimedia. |
| Data Lake Object (DLO) | The standard Data 360 storage object for ingested tabular data such as CSVs or CRM records. |
| Unstructured Data Lake Object (UDLO) | A container that references unstructured files through metadata (File Path, Content Type, Size) instead of storing tabular rows of file content. |
| External blob store | External file storage, such as Amazon S3 or Google Cloud Storage, where the actual unstructured files live and which the UDLO points to. |
| File notification pipeline | A configuration for external stores that tells Data 360 when new unstructured files arrive. |
| Agentforce Data Library | A place to upload local files directly, bypassing external blob stores. It automatically manages the underlying UDLOs and UDMOs. |
| Document AI | A Data 360 capability that uses LLMs to parse and extract structured information from complex documents such as invoices, applications and resumes. |
| Search index | The mechanism that handles chunking of standard text so AI can retrieve it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why unstructured data uses UDLOs instead of standard DLOs.
- [ ] I can name the metadata a UDLO holds: File Path, Content Type and Size.
- [ ] I can contrast external blob storage ingestion with direct upload to the Agentforce Data Library.
- [ ] I know external stores need file notification pipelines.
- [ ] I know the Data Library automatically manages the underlying UDLOs and UDMOs.
- [ ] I can describe how Document AI uses LLMs to extract structured data from invoices, applications and resumes.
- [ ] I can state that search indexes handle chunking of standard text.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does the Agentforce Data Library accelerate the unstructured data ingestion process?

- [ ] A. It automatically translates audio files into SQL code.
- [x] **B. It allows users to upload local files directly, bypassing the need to configure an external Amazon S3 or Google Cloud bucket.** ✅
- [ ] C. It temporarily disables Role-Based Access Controls to speed up data mapping.
- [ ] D. It converts unstructured PDFs into standard relational database rows.

**Answer:** B

> [!TIP]
>
> **Why:** The Data Library lets users upload local files directly, so no external blob store is needed. It also manages the underlying UDLOs and UDMOs. The other options describe behaviors the unit never mentions.

### Question 2

What is the primary method Document AI uses to extract information from complex unstructured documents, such as invoices or resumes?

- [ ] A. It physically copies the raw text of the document directly into standard Data Lake Object (DLO) database rows.
- [ ] B. It relies exclusively on standard keyword-based Search Indexes to highlight relevant terms.
- [x] **C. It utilizes Large Language Models (LLMs) to parse and extract valuable, structured information for downstream use.** ✅
- [ ] D. It automatically translates multimedia audio and video files into standard tabular CSV data.

**Answer:** C

> [!TIP]
>
> **Why:** Document AI uses LLMs to parse and extract structured information for Agentforce or downstream analytics. It does not copy raw text into DLO rows, it does not rely only on search indexes, and it is not a media-to-CSV converter.

### Question 3

What does a UDLO store?

- [ ] A. The full raw text of each file as rows and columns
- [x] **B. Metadata such as File Path, Content Type and Size that points to the files** ✅
- [ ] C. Only the extracted invoice fields
- [ ] D. Encrypted copies of every file

**Answer:** B

> [!TIP]
>
> **Why:** A UDLO is a container that references unstructured files through metadata (File Path, Content Type, Size). It does not hold the file content as tabular rows.

### Question 4

Which file types can a UDLO reference?

- [x] **A. PDFs** ✅
- [x] **B. Audio files** ✅
- [x] **C. Emails** ✅
- [ ] D. Only CSV files

**Answer:** A, B, C

> [!TIP]
>
> **Why:** UDLOs reference unstructured files such as PDFs, audio files and emails. CSV data is tabular and goes into standard DLOs.

### Question 5

What must you configure for external blob stores so Data 360 knows when new unstructured files arrive?

- [x] **A. File notification pipelines** ✅
- [ ] B. A Document AI template
- [ ] C. A Data Library upload
- [ ] D. A SQL trigger

**Answer:** A

> [!TIP]
>
> **Why:** External stores need file notification pipelines so Data 360 is told when new files arrive.

### Question 6

Which scenario best fits uploading directly to the Agentforce Data Library?

- [ ] A. Enterprise-scale automated ingestion of millions of files from Amazon S3
- [x] **B. A proof of concept using a small, curated knowledge base** ✅
- [ ] C. Ingesting CRM account records
- [ ] D. Streaming real-time web events

**Answer:** B

> [!TIP]
>
> **Why:** The Data Library suits curated knowledge bases and rapid prototyping because it needs no external bucket. High-volume automated ingestion uses external blob storage.

### Question 7

Which path is intended for high-volume, automated, enterprise-scale ingestion?

- [x] **A. External blob storage such as Amazon S3 or Google Cloud Storage** ✅
- [ ] B. Agentforce Data Library direct upload
- [ ] C. Manual copy-paste into DLO rows
- [ ] D. Document AI alone

**Answer:** A

> [!TIP]
>
> **Why:** External blob storage connectors with file notification pipelines are the path for enterprise-scale, automated ingestion.

### Question 8

Which are valid uses of Document AI output?

- [x] **A. Use by Agentforce** ✅
- [x] **B. Use in downstream analytics** ✅
- [ ] C. Replacing the need for any file reference in Data 360
- [x] **D. Extracting data from invoices, applications or resumes** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Document AI extracts structured data from complex documents like invoices, applications and resumes so Agentforce or downstream analytics can use it. It does not remove the need to reference files in Data 360.

### Question 9

Which component handles chunking of standard text for AI retrieval, as opposed to Document AI's structured extraction?

- [x] **A. Search indexes** ✅
- [ ] B. UDLO metadata
- [ ] C. File notification pipelines
- [ ] D. Amazon S3

**Answer:** A

> [!TIP]
>
> **Why:** The unit says search indexes handle the chunking of standard text. Document AI separately uses LLMs to extract structured information.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A, B, D |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Ingest and Process Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/ingest-and-process-unstructured-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [⬅️ Previous **1️⃣ Ground AI with Unified and Unstructured Data**](../01-ground-ai-with-unified-and-unstructured-data/README.md) · [↪️ Next **3️⃣ Configure Search Indexes and Retrievers**](../03-configure-search-indexes-and-retrievers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
