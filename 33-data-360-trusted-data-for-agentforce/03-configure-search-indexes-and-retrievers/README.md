# Configure Search Indexes and Retrievers

> [!NOTE]
>
> Section 3 of 3 · Module [Data 360 Trusted Data for Agentforce](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce) · original page: [Configure Search Indexes and Retrievers](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/configure-search-indexes-and-retrievers)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how unstructured data that has already been ingested into Data 360 is made usable by Agentforce. First the system chunks files into small, meaningful pieces and converts them into vector embeddings. You then choose a Vector (semantic) or Hybrid search index. Finally, a Retriever acts as the logical layer between the search service and AI applications. It enables Retrieval Augmented Generation (RAG), which grounds LLM responses in accurate, current and pertinent enterprise data.

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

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

### 1. Why indexing is needed

- Ingesting a file, for example a 50-page PDF, into an Unstructured Data Lake Object (UDLO) is only the first step.
- For an LLM to read and use the document, the content must be translated into a mathematical form and indexed.
- Two concepts do this work: Search Indexes process the data, and Retrievers fetch the data.

### 2. Chunking and vector embeddings

- Chunking breaks large unstructured files into manageable, semantically meaningful pieces.
- After chunking, Data 360 converts the text chunks into vector embeddings. These are numerical representations that machines can read and understand.

### 3. Vector vs. Hybrid Search Index

- Vector Search Index, also called Semantic Search: it retrieves semantically similar content by finding vector embeddings mathematically close to the user's query. It understands meaning rather than relying on exact keyword matches.
- Hybrid Search Index: it combines the semantic understanding of vector search with traditional keyword-based search. This improves search accuracy, and the unit describes it as often positioned as the most accurate index type for enterprise data.
- You choose the index type when you create the search index in Data 360.

### 4. Retrievers and RAG

- A Retriever is the logical layer between the Data 360 search service and your AI applications. It defines the runtime search and retrieval configuration.
- A Retriever is a reusable, packageable artifact that simplifies setting up knowledge retrieval.
- Retrieval Augmented Generation (RAG) grounds LLM prompts by augmenting them with accurate, current and pertinent enterprise information. The LLM does not rely only on its public training data.
- The Retriever fetches the relevant chunks from the Search Index and injects them into Agentforce Data Libraries, Prompt Templates or Flows.
- The result is an agent response that is relevant, accurate and trustworthy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Chunking | Breaking large unstructured files into manageable, semantically meaningful pieces before indexing. |
| Vector Embedding | A numerical representation of unstructured data (a text chunk) that machines can read and compare. |
| Vector Search Index | Also called Semantic Search. It finds chunks whose embeddings are mathematically close to the query, based on meaning rather than exact keywords. |
| Hybrid Search Index | An index that combines semantic vector search with traditional keyword search for higher accuracy. |
| Retriever | The logical layer between the Data 360 search service and AI applications. It defines runtime search and retrieval configuration and is reusable and packageable. |
| Retrieval Augmented Generation (RAG) | A framework that grounds LLM prompts by augmenting them with accurate, current and pertinent enterprise information. |
| Unstructured Data Lake Object (UDLO) | The Data 360 object into which unstructured files, such as PDFs, are ingested before they are chunked and indexed. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why ingesting a file into a UDLO is not enough for AI use.
- [ ] Define chunking and vector embeddings.
- [ ] Contrast Vector (semantic) and Hybrid search indexes.
- [ ] State the role of a Retriever as the logical layer between the search service and AI apps.
- [ ] Define RAG and list where retrieved chunks are injected: Data Libraries, Prompt Templates and Flows.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary advantage of using a Hybrid Search Index over a standard Vector Search Index?

- [x] **A. It enhances search accuracy by combining semantic vector embeddings with traditional keyword search.** ✅
- [ ] B. It bypasses the need to chunk unstructured files.
- [ ] C. It physically copies the raw data into the LLM's training model.
- [ ] D. It permanently encrypts all numerical vector embeddings.

**Answer:** A

> [!TIP]
>
> **Why:** Hybrid search combines semantic (vector) search with keyword search to improve accuracy. Chunking is still required, data is not copied into LLM training, and encryption is not what distinguishes hybrid search.

### Question 2

In a Data 360 architecture, what is the specific function of a Retriever?

- [ ] A. It is a formula used to calculate a customer's total lifetime value.
- [x] **B. It acts as the logical layer between the search service and AI applications to enable RAG.** ✅
- [ ] C. It serves as an external blob store for Amazon S3 files.
- [ ] D. It automatically deletes duplicate contact points across various DLOs.

**Answer:** B

> [!TIP]
>
> **Why:** A Retriever is the logical layer between the search service and AI applications, and it enables RAG. The other options describe calculated insights, storage, or deduplication, which are unrelated.

### Question 3

What happens to unstructured files before they can be searched?

- [x] **A. They are chunked into semantically meaningful pieces and converted to vector embeddings.** ✅
- [ ] B. They are converted into Flows.
- [ ] C. They are deleted from the UDLO.
- [ ] D. They are translated into structured Contact records.

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 chunks the files and then generates vector embeddings from the chunks.

### Question 4

Which describes a Vector Search Index (Semantic Search)?

- [ ] A. It matches only exact keywords.
- [x] **B. It finds chunks whose embeddings are mathematically close to the query, based on meaning.** ✅
- [ ] C. It requires no embeddings.
- [ ] D. It replaces the Retriever.

**Answer:** B

> [!TIP]
>
> **Why:** Vector search understands meaning by comparing embeddings, rather than relying on exact keyword matches.

### Question 5

Into which Agentforce components can a Retriever inject relevant chunks? (Select all that apply.)

- [x] **A. Data Libraries** ✅
- [x] **B. Prompt Templates** ✅
- [x] **C. Flows** ✅
- [ ] D. Page layouts

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit says Retrievers inject relevant chunks into Agentforce Data Libraries, Prompt Templates or Flows. Page layouts are not mentioned.

### Question 6

What does RAG do for an LLM?

- [ ] A. It retrains the LLM on your data.
- [x] **B. It grounds prompts by augmenting them with accurate, current and pertinent enterprise information.** ✅
- [ ] C. It replaces the need for a search index.
- [ ] D. It encrypts the prompt.

**Answer:** B

> [!TIP]
>
> **Why:** RAG augments prompts with retrieved enterprise data so the LLM does not rely only on its public training data. It does not retrain the model.

### Question 7

Which statements about Retrievers are true? (Select all that apply.)

- [x] **A. They define the runtime search and retrieval configuration.** ✅
- [x] **B. They are reusable, packageable artifacts.** ✅
- [ ] C. They perform the chunking of files.
- [ ] D. They are the index type used for keyword-only search.

**Answer:** A, B

> [!TIP]
>
> **Why:** Retrievers define runtime retrieval configuration and are reusable and packageable. Chunking is part of indexing, and the index type is a separate choice.

### Question 8

What are the numerical representations of text chunks called?

- [x] **A. Vector embeddings** ✅
- [ ] B. Contact points
- [ ] C. Calculated Insights
- [ ] D. Data streams

**Answer:** A

> [!TIP]
>
> **Why:** Chunks are converted into vector embeddings so machines can compare them mathematically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | A, B |
| 8 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure Search Indexes and Retrievers](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/configure-search-indexes-and-retrievers)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [⬅️ Previous **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
