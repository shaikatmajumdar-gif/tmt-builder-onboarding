# Implement Data Tagging and Classification

> [!NOTE]
>
> Section 3 of 4 · Module [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security) · original page: [Implement Data Tagging and Classification](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/implement-data-tagging-and-classification)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 governs data at scale by using metadata tags and classifications instead of hard-coded, field-by-field security rules. You learn how a taxonomy groups tags by sensitivity (for example PII, Financial Data) or regulatory purpose (for example GDPR, HIPAA). You also learn how tag propagation extends tags from a source object to related downstream objects, for example from an Individual DMO to the Unified Individual DMO created by Identity Resolution. Finally, you see how Unified Lineage visualizes tags on a relationship graph so you can verify propagation and find policy gaps. The unit takes about 5 minutes and leads into the next unit on data masking.

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **2️⃣ Design Access Control Strategies**](../02-design-access-control-strategies/README.md) · [↪️ Next **4️⃣ Protect Sensitive Information with Dynamic Data Masking**](../04-protect-sensitive-information-with-dynamic-data-masking/README.md)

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

### 1. The challenge of scaling governance

- Customers often have massive data models with thousands of fields across data lake objects (DLOs) and data model objects (DMOs).
- Configuring and managing field-level security manually for every attribute does not scale.
- Data 360 uses metadata tags and classifications to decouple governance from individual objects.
- With a strong tagging taxonomy designed up front, security policies can be applied dynamically based on the tag instead of hard-coding rules field by field.

### 2. Data tagging and classifications

- Data tagging means attaching labels or metadata to data assets (objects, fields, or records) to describe their content, sensitivity, or purpose.
- Custom classifications are designed in the Data Governance tab to group tags logically.
- Classification examples: regulatory compliance (GDPR, HIPAA) or data sensitivity (PII, Financial Data).
- Example: tag Email Address and Phone Number fields as PII. You can then search, filter and apply overarching data policies to all PII data across the platform at once.
- Taxonomy examples from the unit: mark a dataset as Restricted or a field as PII.

### 3. Tag propagation

- Tag propagation keeps classification consistent by extending tags from a primary data object to its related or downstream objects and fields.
- Example: a field tagged Restricted on a source Individual DMO automatically propagates to the generated Unified Individual DMO during Identity Resolution.
- Related objects carry the same metadata labels natively, which reduces repetitive manual tagging by administrators.
- Manual propagation is another option. It pushes tags from a primary DMO down to related downstream DMOs when new tags are added to the source after the related objects were already created.

### 4. Visualizing governance with Unified Lineage

- Unified Lineage is a visual relationship graph showing how data objects are connected.
- It shows how data moves across sources, transformations, and activations.
- Administrators can overlay governance tags directly on the graph.
- Users can visually trace dependencies, confirm how tags propagate across the architecture, and detect gaps in policy enforcement.
- It is recommended to showcase Unified Lineage when demonstrating Data 360 governance to a technical audience.

### 5. Summary

- Tagging and classifications organize and secure data at scale.
- Tag propagation makes sensitivity rules follow the data from raw ingestion to the canonical data model.
- Unified Lineage lets you audit all of this.
- The next unit covers protecting sensitive information with data masking.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data tagging | Attaching labels or metadata to data assets such as objects, fields, or records to describe their content, sensitivity, or purpose. |
| Classification | A custom grouping of tags created in the Data Governance tab, for example for regulatory compliance (GDPR, HIPAA) or sensitivity (PII, Financial Data). |
| Taxonomy | The designed structure of tags and classifications used to organize data by sensitivity and regulatory purpose. |
| Tag propagation | Extending tags from a primary data object to its related or downstream objects and fields to keep classification consistent. |
| Manual propagation | Pushing tags from a primary DMO down to related downstream DMOs when tags are added to the source after the related objects already exist. |
| Unified Lineage | A visual relationship graph showing how data objects connect and how data moves across sources, transformations, and activations. Governance tags can be overlaid on it. |
| DLO | Data lake object, a storage object in Data 360. |
| DMO | Data model object, part of the canonical data model in Data 360. |
| Unified Individual DMO | The DMO generated during Identity Resolution. It receives tags propagated from the source Individual DMO. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why field-by-field security does not scale for DLOs and DMOs.
- [ ] Define data tagging and give examples of taxonomies (sensitivity, regulatory purpose).
- [ ] Know that classifications are designed in the Data Governance tab.
- [ ] Describe tag propagation and the Individual to Unified Individual DMO example.
- [ ] Explain when to use manual propagation.
- [ ] Describe how Unified Lineage shows tag propagation and policy gaps.
- [ ] Know that data masking is covered in the next unit.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary purpose of applying tags and classifications to data assets in Data 360?

- [x] **A. To attach labels that describe data content and sensitivity so it can be easily searched, filtered, and governed** ✅
- [ ] B. To permanently encrypt unstructured data files
- [ ] C. To trigger immediate deletion of data subject rights requests
- [ ] D. To automatically generate primary keys for ingested records

**Answer:** A

> [!TIP]
>
> **Why:** Tags and classifications are metadata labels describing content, sensitivity, or purpose, which makes data searchable, filterable, and governable. They don't encrypt files, delete data subject requests, or generate primary keys.

### Question 2

How does Data 360 reduce the effort required to tag thousands of related fields across a complex data model?

- [ ] A. By relying on external master data management (MDM) systems
- [ ] B. By using row-level security (RLS) policies to bypass metadata tagging
- [ ] C. By allowing users to write manual SQL scripts to map tags to specific rows
- [x] **D. By using tag propagation to extend tags from a primary data object to related or downstream objects and fields** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Tag propagation extends tags from a primary object to related or downstream objects and fields, which reduces manual tagging. The other options are not the mechanism described.

### Question 3

Where do you design custom classifications to group tags logically?

- [x] **A. In the Data Governance tab** ✅
- [ ] B. In the Identity Resolution ruleset
- [ ] C. In a data stream mapping
- [ ] D. In Unified Lineage only

**Answer:** A

> [!TIP]
>
> **Why:** The unit says custom classifications are designed within the Data Governance tab. Unified Lineage visualizes tags but is not where classifications are designed.

### Question 4

A field is tagged Restricted on a source Individual DMO. What happens during Identity Resolution?

- [ ] A. The tag is removed so the Unified Individual can be retagged
- [x] **B. The tag automatically propagates to the generated Unified Individual DMO** ✅
- [ ] C. Nothing, the tag must always be reapplied by hand
- [ ] D. The field is automatically masked

**Answer:** B

> [!TIP]
>
> **Why:** Tag propagation carries the Restricted tag down to the Unified Individual DMO generated during Identity Resolution. Masking is a separate topic.

### Question 5

When is manual propagation useful?

- [x] **A. When new tags are added to the source after the related downstream DMOs were already created** ✅
- [ ] B. When you want to delete tags from downstream objects
- [ ] C. When you need to create a DLO
- [ ] D. When you want to avoid using classifications

**Answer:** A

> [!TIP]
>
> **Why:** Manual propagation pushes tags from a primary DMO to related downstream DMOs when tags are added after those related objects already exist.

### Question 6

Which are examples of classifications mentioned in the unit? (Select all that apply.)

- [x] **A. Regulatory compliance such as GDPR or HIPAA** ✅
- [x] **B. Data sensitivity such as PII or Financial Data** ✅
- [ ] C. Page layout assignment
- [ ] D. Report folder sharing

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit gives regulatory purpose (GDPR, HIPAA) and sensitivity (PII, Financial Data) as examples. The other two are unrelated to data classification.

### Question 7

What does Unified Lineage let administrators do with governance tags?

- [x] **A. Overlay them on a relationship graph to trace dependencies, confirm propagation, and detect gaps in policy enforcement** ✅
- [ ] B. Convert them to SQL scripts
- [ ] C. Automatically delete untagged data
- [ ] D. Encrypt tagged fields

**Answer:** A

> [!TIP]
>
> **Why:** Unified Lineage is a visual graph of how data is connected, and tags can be overlaid on it to verify propagation and find policy gaps.

### Question 8

Why is hard-coding security rules field by field a poor approach for large data models?

- [x] **A. It doesn't scale across thousands of fields in DLOs and DMOs** ✅
- [ ] B. Salesforce doesn't allow field-level security
- [ ] C. Fields can't be tagged
- [ ] D. It only works for unstructured data

**Answer:** A

> [!TIP]
>
> **Why:** Manual management for thousands of attributes doesn't scale. Tag-based governance decouples policies from individual objects and applies them dynamically.

### Question 9

What benefit comes from tagging Email Address and Phone Number fields as PII?

- [x] **A. You can search, filter, and apply policies to all PII data across the platform at once** ✅
- [ ] B. The fields are automatically deleted after 30 days
- [ ] C. They become primary keys
- [ ] D. They can no longer be used in Identity Resolution

**Answer:** A

> [!TIP]
>
> **Why:** A shared PII tag lets you find and govern all such fields together with overarching policies.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A, B |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Implement Data Tagging and Classification](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/implement-data-tagging-and-classification)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **2️⃣ Design Access Control Strategies**](../02-design-access-control-strategies/README.md) · [↪️ Next **4️⃣ Protect Sensitive Information with Dynamic Data Masking**](../04-protect-sensitive-information-with-dynamic-data-masking/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
