# Get Started with Unstructured Data in Data 360

> [!NOTE]
>
> Section 1 of 3 · Project [Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud) · original page: [Get Started with Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/get-started-with-unstructured-data-in-data-cloud)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces unstructured data in Data 360 (formerly Data Cloud, rebranded on October 14, 2025). It explains what unstructured data is, how it improves AI, automation and analytics, and how Data 360 references unstructured files that live in external blob stores such as Amazon S3, Azure Blob Storage and Google Cloud Storage. You connect the blob store, create an unstructured data lake object (UDLO), and map it to an unstructured data model object (UDMO). Data 360 does not import the files. The unit ends with creating a custom Data 360 Playground and a 100-point challenge.

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [↪️ Next **2️⃣ Ingest Knowledge Article Data**](../02-ingest-knowledge-article-data/README.md)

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

### 1. What's unstructured data?

- Organizations collect structured, semistructured and unstructured data. They harness only a small portion of the unstructured data.
- Unstructured data has no specific, consistent format and can't easily be stored in a typical relational database. This makes it hard to search or analyze.
- AI technologies such as large language models (LLMs) can process unstructured data effectively.
- Common forms: chat transcripts, audio and video files, emails, legal documents, and large texts such as books.
- Salesforce examples: Knowledge articles and sales call transcripts.

### 2. Using unstructured data to enhance AI and automation

- Once connected in Data 360, unstructured data supports customer-centric results in generative AI (Prompt Builder and Agentforce), automation (Flow Builder), and analytics (Tableau and CRM Analytics).
- Example: generate service reply recommendations from Knowledge article data.
- Example: build prompt templates that use prior emails to generate personalized messages.
- Example: use Flow Builder and Agentforce to show service agents similar case data to help resolve cases or when logging new cases.

### 3. Connecting unstructured data from external blob stores

- Data 360 can reference unstructured data in formats such as HTML, TXT and PDF.
- Supported blob store connections: Amazon S3, Azure Blob Storage and Google Cloud Storage. If these connections already exist, bringing in unstructured data takes only a few configuration clicks.
- After you create the connection, create a UDLO (unstructured data lake object) and map it to a UDMO (unstructured data model object).
- Field-level mappings between a UDLO and a UDMO are created automatically because their schemas are identical.
- The relationship is 1:1 or N:1. Each UDLO maps to at most one UDMO, but multiple UDLOs can map to a single UDMO.
- Example: the UDLOs CaseRecordingsFromAWSBucket1, CaseRecordingsFromAWSBucket2 and CaseRecordingsfromGCS all map to one UDMO, CaseRecordings.
- Data 360 doesn't import unstructured data. UDMOs reference it from the external blob store.

### 4. Playground and challenge

- This badge needs a new custom Data 360 Playground that includes sample data. Click Create Playground and the org is attached to your Trailhead account automatically.
- Note the org's expiration date and finish before it. If the org expires you lose your work and must start over.
- The custom playground may not work for other badges.
- Click Verify step to earn 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Unstructured data | Data with no specific, consistent format that can't easily be stored in a typical relational database, such as emails, transcripts, audio, video and PDFs. |
| UDLO | Unstructured data lake object. It references unstructured data in an external blob store. |
| UDMO | Unstructured data model object. A UDLO is mapped to it, and it references the data in the blob store without importing it. |
| Blob store | External cloud object storage, such as Amazon S3, Azure Blob Storage or Google Cloud Storage, where unstructured files live. |
| LLM | Large language model. An AI technology that can process unstructured data effectively. |
| Data 360 | The new name for Data Cloud as of October 14, 2025. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define unstructured data and give three examples.
- [ ] Explain why LLMs make unstructured data useful.
- [ ] Name the three supported blob stores.
- [ ] Explain the UDLO and UDMO and the 1:1 or N:1 relationship.
- [ ] Remember that Data 360 references the data and doesn't import it.
- [ ] List the AI, automation and analytics tools that use unstructured data.
- [ ] Note your playground expiration date and complete the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following is an example of unstructured data?

- [ ] A. Rows in a relational database table
- [x] **B. Sales call transcripts** ✅
- [ ] C. A numeric Opportunity Amount field
- [ ] D. A picklist value

**Answer:** B

> [!TIP]
>
> **Why:** Sales call transcripts, chat transcripts, emails, audio and video have no consistent format. Tabular fields and picklist values are structured.

### Question 2

Which external blob stores does Data 360 support connections from for unstructured data?

- [x] **A. Amazon S3** ✅
- [x] **B. Azure Blob Storage** ✅
- [x] **C. Google Cloud Storage** ✅
- [ ] D. Microsoft Excel desktop files

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names Amazon S3, Azure Blob Storage and Google Cloud Storage. Desktop Excel files are not listed.

### Question 3

What do you create and map to reference unstructured data from a blob store?

- [x] **A. A UDLO mapped to a UDMO** ✅
- [ ] B. A DLO mapped to a Contact
- [ ] C. A Flow mapped to a Prompt
- [ ] D. A UDMO mapped to a Knowledge article

**Answer:** A

> [!TIP]
>
> **Why:** After the connection exists, you create an unstructured data lake object (UDLO) and map it to an unstructured data model object (UDMO).

### Question 4

Does Data 360 import unstructured data from the external blob store?

- [ ] A. Yes, it copies all files into Salesforce storage
- [x] **B. No, UDMOs reference the data in the blob store** ✅
- [ ] C. Only PDF files are imported
- [ ] D. Only when using Amazon S3

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 doesn't import unstructured data. The UDMOs reference it from the external blob store.

### Question 5

Which statement about the UDLO-to-UDMO relationship is correct?

- [ ] A. Each UDLO can map to many UDMOs
- [x] **B. Each UDLO maps to at most one UDMO, and multiple UDLOs can map to one UDMO** ✅
- [ ] C. Only 1:1 mappings are allowed
- [ ] D. UDMOs can't have more than one UDLO

**Answer:** B

> [!TIP]
>
> **Why:** The relationship is 1:1 or N:1. Each UDLO maps to at most one UDMO, and several UDLOs can map to the same UDMO.

### Question 6

Why does Data 360 create field-level mappings between a UDLO and a UDMO automatically?

- [x] **A. The schemas of the two objects are identical** ✅
- [ ] B. Admins must always approve them
- [ ] C. The files are converted to CSV
- [ ] D. The objects are in different clouds

**Answer:** A

> [!TIP]
>
> **Why:** Because the UDLO and UDMO schemas are identical, the field-level mappings are created automatically.

### Question 7

Which are applications where unstructured data in Data 360 can drive results?

- [x] **A. Prompt Builder and Agentforce** ✅
- [x] **B. Flow Builder** ✅
- [x] **C. Tableau and CRM Analytics** ✅
- [ ] D. Only Marketing Cloud emails

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists generative AI (Prompt Builder, Agentforce), automation (Flow Builder), and analytics (Tableau, CRM Analytics).

### Question 8

Three UDLOs reference case recordings from two AWS buckets and one GCS bucket. How should they be mapped?

- [ ] A. To three separate UDMOs only
- [x] **B. To one UDMO, CaseRecordings** ✅
- [ ] C. They can't be mapped
- [ ] D. To one UDMO per cloud provider only

**Answer:** B

> [!TIP]
>
> **Why:** The sources are logically the same object, so the UDLOs map N:1 to the single UDMO CaseRecordings.

### Question 9

Which file formats can Data 360 reference as unstructured data?

- [x] **A. HTML** ✅
- [x] **B. TXT** ✅
- [x] **C. PDF** ✅
- [ ] D. Only video

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists HTML, TXT and PDF formats.

### Question 10

What happens if your custom Data 360 Playground expires before you finish the badge?

- [ ] A. You keep your work indefinitely
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. Points are doubled
- [ ] D. The org is extended automatically

**Answer:** B

> [!TIP]
>
> **Why:** If you don't complete all units before the org expires, you lose access to your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | B |
| 9 | A, B, C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/get-started-with-unstructured-data-in-data-cloud)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [↪️ Next **2️⃣ Ingest Knowledge Article Data**](../02-ingest-knowledge-article-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
