# Unstructured Data in Data 360

> [!NOTE]
>
> Study guide for the Trailhead project [Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud) · 3 sections · 30 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣5️⃣ Explore Data 360 Core Functionality**](../35-explore-data-360-core-functionality/README.md) · [↪️ Next **3️⃣7️⃣ MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide**](../37-master-pbo-data-360-operational-excellence-hands-on-lab-part/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Unstructured Data in Data 360](01-get-started-with-unstructured-data-in-data-360/README.md) · 10 questions
   - This unit introduces unstructured data in Data 360 (formerly Data Cloud, rebranded on October 14, 2025). It explains what unstructured data is, how it improves AI, automation and analytics, and how Data 360 references unstructured files that live in external blob stores such as Amazon S3, Azure Blob Storage and Google Cloud Storage. You connect the blob store, create an unstructured data lake object (UDLO), and map it to an unstructured data model object (UDMO). Data 360 does not import the files. The unit ends with creating a custom Data 360 Playground and a 100-point challenge.
2. [2️⃣ Ingest Knowledge Article Data](02-ingest-knowledge-article-data/README.md) · 10 questions
   - This unit shows how to bring Salesforce Knowledge article data into Data 360 (Data Cloud) from your Salesforce CRM org. Knowledge articles hold both structured and unstructured data in custom text fields, such as process steps and FAQs. That makes them useful for grounding service replies and prompts in a customer's context. You ingest them with the Knowledge data bundle, which comes with default mappings to data model objects (DMOs). You do this in a Data 360 Playground by creating a new data stream from the Salesforce CRM source, deploying it, and checking that each data stream shows Success. The next unit builds a vector search index configuration on the Knowledge article object.
3. [3️⃣ Create a Search Index Configuration](03-create-a-search-index-configuration/README.md) · 10 questions
   - This unit shows how to ground search on unstructured data in Data 360 (Data Cloud). You learn how a search index configuration chunks text content, turns the chunks into vector embeddings, and makes them searchable from Agentforce, Prompt Builder, Flow Builder and Tableau. You then build a vector search index configuration named `My_kav` on the Knowledge Article Version DMO using Advanced Setup, and inspect the resulting chunk DMO (CDMO) and index DMOs (IDMOs). The work is done in a Data 360 Playground, which expires, so finish while it is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Unstructured Data in Data 360

- [ ] Define unstructured data and give three examples.
- [ ] Explain why LLMs make unstructured data useful.
- [ ] Name the three supported blob stores.
- [ ] Explain the UDLO and UDMO and the 1:1 or N:1 relationship.
- [ ] Remember that Data 360 references the data and doesn't import it.
- [ ] List the AI, automation and analytics tools that use unstructured data.
- [ ] Note your playground expiration date and complete the challenge.

### Ingest Knowledge Article Data

- [ ] Explain that Knowledge articles hold structured and unstructured data in custom text fields.
- [ ] Say why Knowledge data is useful for grounding replies and prompts.
- [ ] Name the Knowledge data bundle and the Salesforce CRM source.
- [ ] Recall that Knowledge objects came in version 3.0 of the Service Cloud data bundle.
- [ ] Follow the path Connect & Unify > Data Streams > New > Salesforce CRM > Knowledge bundle > Deploy.
- [ ] Confirm that Last Run Status says Success for every data stream.
- [ ] Verify the DLO-to-DMO mappings in the Data Lake Objects tab.
- [ ] Know that the next unit creates a vector search index configuration.

### Create a Search Index Configuration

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

## 🔗 Source

- [Unstructured Data in Data 360](https://trailhead.salesforce.com/content/learn/projects/unstructured-data-in-data-cloud)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣5️⃣ Explore Data 360 Core Functionality**](../35-explore-data-360-core-functionality/README.md) · [↪️ Next **3️⃣7️⃣ MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide**](../37-master-pbo-data-360-operational-excellence-hands-on-lab-part/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
