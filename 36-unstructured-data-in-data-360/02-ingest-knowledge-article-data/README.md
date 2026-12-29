# Ingest Knowledge Article Data

> [!NOTE]
>
> Section 2 of 3 · Project [Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud) · original page: [Ingest Knowledge Article Data](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/ingest-knowledge-article-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to bring Salesforce Knowledge article data into Data 360 (Data Cloud) from your Salesforce CRM org. Knowledge articles hold both structured and unstructured data in custom text fields, such as process steps and FAQs. That makes them useful for grounding service replies and prompts in a customer's context. You ingest them with the Knowledge data bundle, which comes with default mappings to data model objects (DMOs). You do this in a Data 360 Playground by creating a new data stream from the Salesforce CRM source, deploying it, and checking that each data stream shows Success. The next unit builds a vector search index configuration on the Knowledge article object.

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Unstructured Data in Data 360**](../01-get-started-with-unstructured-data-in-data-360/README.md) · [↪️ Next **3️⃣ Create a Search Index Configuration**](../03-create-a-search-index-configuration/README.md)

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

### 1. Why Knowledge articles matter

- Knowledge articles come from your Salesforce Knowledge base. Experienced service agents and internal writers author them.
- They are documents that can cover processes, such as how to reset a product to its defaults. They can also cover frequently asked questions, such as how much storage a product supports.
- They contain both structured and unstructured data in custom text fields.
- This data is useful for grounding service replies and prompts that are contextualized for a customer's use case.

### 2. How ingestion works

- In Data 360, you use the Knowledge article bundle (the Knowledge data bundle) to ingest Knowledge article data from your Salesforce org.
- The bundle includes default mappings to the relevant data model objects (DMOs) in Data 360.
- Knowledge objects were added in version 3.0 of the Service Cloud data bundle.
- The badge requires a new custom Data 360 Playground. It has limited time. If it expires before you finish, you lose your work and must start over.

### 3. Steps to create the Knowledge data stream

- Launch your Data Cloud custom playground if you haven't already.
- Click the App Launcher, enter `data`, and click the Data Cloud app.
- In Data Cloud, click Connect & Unify, then click Data Streams, then click New.
- Select the Salesforce CRM data source and click Next.
- Leave the default Salesforce org selected, select the Knowledge data bundle, and click Next.
- Review the fields in the data stream. The default selection is fine for this challenge. Click Next.
- Review the new data streams and objects to be deployed from the data stream kit, then click Deploy.

### 4. Verifying your work

- Wait a few minutes, then refresh the page. The Last Run Status for each data stream must say Success before you proceed.
- To verify, select a Knowledge object and review the mappings between the data lake object (DLO) and the data model object (DMO) in the Data Lake Objects tab.
- Next unit: create a vector search index configuration for the Knowledge article object.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Knowledge article | A document in your Salesforce Knowledge base, such as a process guide or FAQ, with structured and unstructured data in custom text fields. |
| Knowledge data bundle | A Salesforce CRM data bundle that ingests Knowledge article data into Data 360. It includes default mappings to DMOs. |
| Data stream | A configured flow that brings data from a source, here Salesforce CRM, into Data 360. |
| Data stream kit | The package of data streams and objects that is deployed when you click Deploy on a bundle. |
| Data lake object (DLO) | The storage object in Data 360 where ingested data lands before it is mapped to a DMO. |
| Data model object (DMO) | A standardized Data 360 object to which ingested data is mapped. |
| Grounding | Supplying relevant, trusted data, such as Knowledge content, to make service replies and prompts specific to a customer's use case. |
| Last Run Status | The data stream status column. It must show Success before you proceed. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain that Knowledge articles hold structured and unstructured data in custom text fields.
- [ ] Say why Knowledge data is useful for grounding replies and prompts.
- [ ] Name the Knowledge data bundle and the Salesforce CRM source.
- [ ] Recall that Knowledge objects came in version 3.0 of the Service Cloud data bundle.
- [ ] Follow the path Connect & Unify > Data Streams > New > Salesforce CRM > Knowledge bundle > Deploy.
- [ ] Confirm that Last Run Status says Success for every data stream.
- [ ] Verify the DLO-to-DMO mappings in the Data Lake Objects tab.
- [ ] Know that the next unit creates a vector search index configuration.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What kind of data do Salesforce Knowledge articles contain?

- [ ] A. Only structured data
- [ ] B. Only unstructured data
- [x] **C. Both structured and unstructured data in custom text fields** ✅
- [ ] D. Only image files

**Answer:** C

> [!TIP]
>
> **Why:** Knowledge articles contain both structured and unstructured data in custom text fields. That is why they are useful for grounding.

### Question 2

Which Data 360 feature do you use to ingest Knowledge article data from your Salesforce org?

- [x] **A. The Knowledge data bundle** ✅
- [ ] B. A CSV upload
- [ ] C. A Marketing Cloud connector
- [ ] D. A flow in Flow Builder

**Answer:** A

> [!TIP]
>
> **Why:** You ingest Knowledge article data with the Knowledge article (data) bundle from the Salesforce CRM data source. It includes default DMO mappings.

### Question 3

Which data source do you select when creating the new data stream?

- [ ] A. Amazon S3
- [x] **B. Salesforce CRM** ✅
- [ ] C. Web connector
- [ ] D. Mobile SDK

**Answer:** B

> [!TIP]
>
> **Why:** You select the Salesforce CRM data source, leave the default org selected, and then choose the Knowledge bundle.

### Question 4

In which version of the Service Cloud data bundle were Knowledge objects added?

- [ ] A. 1.0
- [ ] B. 2.5
- [x] **C. 3.0** ✅
- [ ] D. 4.0

**Answer:** C

> [!TIP]
>
> **Why:** Knowledge objects were added in version 3.0 of the Service Cloud data bundle.

### Question 5

Where do you navigate in Data Cloud to start creating the data stream?

- [ ] A. Setup > Users
- [x] **B. Connect & Unify > Data Streams > New** ✅
- [ ] C. Segments > New
- [ ] D. Einstein Studio > Models

**Answer:** B

> [!TIP]
>
> **Why:** In the Data Cloud app, click Connect & Unify, then Data Streams, then New.

### Question 6

What should you check before moving on after deploying?

- [x] **A. That Last Run Status for each data stream says Success** ✅
- [ ] B. That the playground has been deleted
- [ ] C. That all fields were deselected
- [ ] D. That a segment has been published

**Answer:** A

> [!TIP]
>
> **Why:** Wait a few minutes, refresh, and make sure the Last Run Status for each data stream is Success.

### Question 7

How do you verify the mappings after ingestion?

- [ ] A. Run a SOQL query in Developer Console
- [x] **B. Select a Knowledge object and review the DLO-to-DMO mappings in the Data Lake Objects tab** ✅
- [ ] C. Open the Knowledge article in Lightning Experience
- [ ] D. Check Setup Audit Trail

**Answer:** B

> [!TIP]
>
> **Why:** Select a Knowledge object and review the data mappings between the data lake object and the data model object in the Data Lake Objects tab.

### Question 8

What is the recommended field selection for this challenge?

- [ ] A. Deselect all optional fields
- [ ] B. Add every available custom field
- [x] **C. Keep the default selection** ✅
- [ ] D. Include only the title field

**Answer:** C

> [!TIP]
>
> **Why:** The unit says the default selection is perfectly fine for this challenge.

### Question 9

Which are valid purposes of Knowledge article data in Data 360? Select all that apply.

- [x] **A. Grounding service replies** ✅
- [x] **B. Grounding prompts contextualized to a customer's use case** ✅
- [ ] C. Replacing the Salesforce CRM org
- [x] **D. Being the source data for a vector search index in the next unit** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The articles ground replies and prompts, and the next unit creates a vector search index configuration on the Knowledge article object. They do not replace the CRM org.

### Question 10

What happens if your Data 360 Playground expires before you finish the badge?

- [ ] A. Your work is kept indefinitely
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
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A, B, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Ingest Knowledge Article Data](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud/ingest-knowledge-article-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Unstructured Data in Data 360**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Unstructured Data in Data 360**](../01-get-started-with-unstructured-data-in-data-360/README.md) · [↪️ Next **3️⃣ Create a Search Index Configuration**](../03-create-a-search-index-configuration/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
