# Create a Search Index Configuration

> [!NOTE]
>
> Section 3 of 3 · Project [Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud) · original page: [Create a Search Index Configuration](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/create-a-search-index-configuration)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to ground search on unstructured data in Data 360 (Data Cloud). You learn how a search index configuration chunks text content, turns the chunks into vector embeddings, and makes them searchable from Agentforce, Prompt Builder, Flow Builder and Tableau. You then build a vector search index configuration named `My_kav` on the Knowledge Article Version DMO using Advanced Setup, and inspect the resulting chunk DMO (CDMO) and index DMOs (IDMOs). The work is done in a Data 360 Playground, which expires, so finish while it is active.

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [⬅️ Previous **2️⃣ Ingest Knowledge Article Data**](../02-ingest-knowledge-article-data/README.md)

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

### 1. Why ground search on unstructured data

- Grounded search brings customer-specific data into Agentforce, Tableau, Flow Builder and other tools, so AI output, analytics and automation are more accurate and relevant.
- To ground search you break unstructured data into semantically appropriate chunks, then create vector embeddings (numerical representations) from those chunks.
- The chunked content is stored in the Data 360 search index. Generative AI apps (Prompt Builder, Agentforce), automation (Flow Builder) and analytics (Tableau) can search it.

### 2. Chunking

- You can chunk UDMOs (unstructured data model objects) or any DMOs with text fields, such as Salesforce Knowledge articles.
- Chunking splits content into manageable, semantically meaningful pieces of text. These are stored in chunk data model objects (CDMOs), which are created from DMOs or UDMOs.
- Semantic-based passage extraction uses the meaning of HTML tags. Headings (`<h1>`, `<h2>`), lists (`<ul>`, `<ol>`) and bold text (`<strong>`) used as a subheading are treated as passage boundaries.
- Window-based passage extraction uses block-level elements such as `<div>` and `<p>`, or raw text separated by line breaks. If a paragraph has no HTML, extraction is done at the sentence level.

### 3. Vector embeddings and IDMOs

- A vector embedding is a numerical representation of chunked text that stores relationships between words or phrases and captures semantic meaning.
- Semantically similar chunks have similar vector embeddings.
- Vector embeddings are referenced by index data model objects (IDMOs).

### 4. Search index configurations

- To prepare unstructured data for search you create a search index configuration, which chunks and vectorizes the data.
- Create one for any data object with text fields holding concepts, narratives or detailed descriptions that users search. Examples are Salesforce Knowledge articles, and text documents such as chat transcripts in an external blob store like Amazon S3.
- The Knowledge Article Version object lets you query, retrieve or search across all article types by version.
- Fields worth indexing: Name (the article title), Description (the summary, mapped from Summary), and custom rich text fields (131K limit) that hold unstructured data.
- In the advanced builder, field selection and chunking strategy choices affect result accuracy.

### 5. Steps to create the My_kav index

- Launch the Data Cloud playground. In App Launcher select Data Cloud. Go to Process & Enrich > Search Indexes > New.
- Choose Advanced Setup and click Next. On Select Source Object choose Vector Search and the Knowledge Article Version DMO, then click Next. Ignore any error message.
- On Select Fields to Chunk, click Manage Fields, select all fields and Save. Keep the default chunking strategy and click Next.
- Keep the default vectorization strategy and click Next.
- On Select Related Fields for Search Filtering, add no fields and click Next.
- On Search Index Configuration Details, replace the auto-generated name with `My_kav`. The API name fills in automatically. Click Save.

### 6. Status and inspecting the results

- Status goes Submitted, then In Progress, then Ready if there are no failures. Processing can take several minutes, so click Refresh and check that Search Index Last Run Status is Ready.
- Sample Knowledge articles are usually small, so there is typically one chunk and one vector per record. Longer content can produce more records in the CDMO and IDMO.
- Details page shows the index information and last run status. Configuration tab shows the fields indexed, chunking strategy and chunking configuration. Process History tab shows records processed and chunks created. Data Model tab (search for `My_kav`) shows the chunk and index DMOs.
- The CDMO and IDMOs can be used in Flow Builder, Agentforce, Prompt Builder and Tableau.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Search index configuration | A configuration that chunks and vectorizes data from a DMO or UDMO so it can be searched. |
| UDMO | Unstructured data model object. It references unstructured data in Data 360. |
| CDMO | Chunk data model object. It stores the chunks of text created from a DMO or UDMO. |
| IDMO | Index data model object. It references the vector embeddings of the chunks. |
| Vector embedding | A numerical representation of chunked text that captures its semantic meaning. Similar content has similar embeddings. |
| Semantic-based passage extraction | A chunking strategy that uses the meaning of HTML tags such as headings, lists and bold subheadings as passage boundaries. |
| Window-based passage extraction | A chunking strategy that uses block-level elements (`<div>`, `<p>`) or line breaks. It works at sentence level if there is no HTML. |
| Grounding | Supplying customer-specific data to AI, analytics and automation so outputs fit users' context. |
| Knowledge Article Version DMO | The DMO used in this unit for indexing. It has Name, Description and custom rich text fields. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how grounding with chunks and vector embeddings improves AI, analytics and automation.
- [ ] Distinguish UDMO, CDMO and IDMO.
- [ ] Compare semantic-based and window-based passage extraction.
- [ ] Describe what a vector embedding is.
- [ ] List the Knowledge Article Version fields worth indexing.
- [ ] Recall the Advanced Setup steps and the `My_kav` name.
- [ ] Know the status progression Submitted > In Progress > Ready.
- [ ] Know what the Details, Configuration, Process History and Data Model tabs show.
- [ ] Remember the playground expires, so finish while it is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of creating a search index configuration in Data 360?

- [x] **A. To chunk and vectorize unstructured data so it can be searched** ✅
- [ ] B. To delete duplicate Knowledge articles
- [ ] C. To create a new data stream from the CRM connector
- [ ] D. To export data to Amazon S3

**Answer:** A

> [!TIP]
>
> **Why:** A search index configuration chunks the data and creates vector embeddings so it is ready for search and grounding. The other options are not what it does.

### Question 2

Where are the chunks of text stored after chunking a DMO or UDMO?

- [ ] A. Index data model objects (IDMOs)
- [x] **B. Chunk data model objects (CDMOs)** ✅
- [ ] C. Data lake objects only
- [ ] D. Data streams

**Answer:** B

> [!TIP]
>
> **Why:** Chunks are stored in CDMOs. IDMOs reference the vector embeddings.

### Question 3

What do IDMOs reference?

- [ ] A. Raw documents in blob storage
- [x] **B. Vector embeddings of chunked content** ✅
- [ ] C. Data stream schedules
- [ ] D. Knowledge article categories

**Answer:** B

> [!TIP]
>
> **Why:** Vector embeddings are referenced by index data model objects.

### Question 4

Which HTML elements does semantic-based passage extraction treat as logical boundaries?

- [x] **A. Headings, lists and bold text acting as a subheading** ✅
- [ ] B. Only `<div>` tags
- [ ] C. Only line breaks
- [ ] D. Only images

**Answer:** A

> [!TIP]
>
> **Why:** Semantic-based extraction uses headings (`<h1>`, `<h2>`), lists (`<ul>`, `<ol>`) and `<strong>` subheadings. `<div>`, `<p>` and line breaks belong to window-based extraction.

### Question 5

Which setup option do you choose in the challenge to get more control over chunking and vectorization?

- [ ] A. Quick Setup
- [x] **B. Advanced Setup** ✅
- [ ] C. Import Setup
- [ ] D. Flow Setup

**Answer:** B

> [!TIP]
>
> **Why:** The challenge uses Advanced Setup, which gives more control over chunking and vectorization. You mostly keep the defaults.

### Question 6

Which are fields of the Knowledge Article Version object worth indexing for search? Select all that apply.

- [x] **A. Name** ✅
- [x] **B. Description (mapped from Summary)** ✅
- [x] **C. Custom rich text fields** ✅
- [ ] D. Playground expiration date

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Name, Description and custom rich text fields (131K limit) are the recommended fields. The expiration date is not a field of the object.

### Question 7

In the challenge, what should you do on the Select Related Fields for Search Filtering page, and what name do you give the configuration?

- [ ] A. Add all fields; name it `Knowledge_Search`
- [x] **B. Add no fields; name it `My_kav`** ✅
- [ ] C. Add Name only; name it `My_kav`
- [ ] D. Skip the page; keep the auto-generated name

**Answer:** B

> [!TIP]
>
> **Why:** You add no related fields and replace the auto-generated name with `My_kav`.

### Question 8

What is the normal status progression of a search index after you save it?

- [ ] A. Ready, Submitted, In Progress
- [x] **B. Submitted, In Progress, Ready** ✅
- [ ] C. In Progress, Ready, Submitted
- [ ] D. Draft, Active, Ready

**Answer:** B

> [!TIP]
>
> **Why:** The status goes Submitted, then In Progress, then Ready when there are no failures.

### Question 9

Which tab shows the number of records processed and chunks created for a search index?

- [ ] A. Details
- [ ] B. Configuration
- [x] **C. Process History** ✅
- [ ] D. Data Model

**Answer:** C

> [!TIP]
>
> **Why:** Process History shows records processed and chunks created. Configuration shows fields, chunking strategy and configuration. Data Model shows the CDMO and IDMOs.

### Question 10

Why do the sample Knowledge articles usually produce one record in the CDMO and one in the IDMO each?

- [ ] A. Data 360 only supports one chunk per article
- [x] **B. The sample articles are small enough to fit in a single chunk** ✅
- [ ] C. Vectorization is disabled by default
- [ ] D. IDMOs only store one record

**Answer:** B

> [!TIP]
>
> **Why:** Sample articles are small, so there is one chunk and one vector per record. Longer content can create more records.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, C |
| 7 | B |
| 8 | B |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Search Index Configuration](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/create-a-search-index-configuration)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [⬅️ Previous **2️⃣ Ingest Knowledge Article Data**](../02-ingest-knowledge-article-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
