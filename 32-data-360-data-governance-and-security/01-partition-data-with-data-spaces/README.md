# Partition Data with Data Spaces

> [!NOTE]
>
> Section 1 of 4 · Module [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security) · original page: [Partition Data with Data Spaces](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/partition-data-with-data-spaces)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how data spaces create logical partitions in Data 360 so that enterprises with multiple brands, subsidiaries or regions can use one centralized instance without letting data intermingle. You learn what a data space is, how the default data space works, how ingestion, querying, calculated insights, segmentation and policy enforcement all operate within a data space, and how source systems such as Salesforce CRM and Marketing Cloud Engagement route data into data spaces. Data spaces are the macro-level foundation of governance, applied before granular user-level permissions (covered in the next unit on access control).

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [↪️ Next **2️⃣ Design Access Control Strategies**](../02-design-access-control-strategies/README.md)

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

### 1. The need for logical boundaries

- Enterprise customers often run multiple brands, subsidiaries or global regions under one corporate umbrella and want a centralized Data 360 instance.
- Privacy regulations, regional compliance laws and internal business rules mean data can't intermingle freely.
- Example: a marketing user for the European division shouldn't be able to query, segment or activate records belonging to the North American division.
- The solution is to architect logical partitions, which Data 360 calls data spaces.

### 2. What is a data space?

- A data space is a logical boundary in the Data 360 instance that segregates data, metadata and processes.
- When Data 360 is first enabled, it automatically creates a default data space. Every Data 360 org starts with it.
- For smaller organizations the default data space may be enough.
- Enterprise architectures may need custom data spaces to isolate data streams and profiles so business units interact only with data relevant to them.

### 3. How data spaces impact the architecture

- Data spaces aren't merely folders for organization. Almost every major object and process in Data 360 operates strictly within the context of a data space.
- Ingestion and querying: when you configure a data stream you select the data space where the data deploys. In Data Explorer you first select the data space to query.
- Calculated insights: whether you build via SQL or the Visual Builder, you select a data space from the dropdown, and the insight calculates only the data within that space.
- Segmentation: marketers define the data space for their segment. The segment canvas exposes only the data model objects (DMOs), such as the account or unified individual DMOs, mapped to that selected space.
- Policy enforcement: data space assignment and security policies control query access, so users see only the metadata and records they're permitted to view.

### 4. Map source systems to data spaces

- When designing an ingestion strategy, define how external source systems route their data into data spaces. Data spaces handle this flexibly depending on the source.
- Salesforce CRM (filtering): ingest a single object, such as Contacts, from a CRM org into a single data lake object (DLO), then use filters to share that DLO across multiple data spaces.
- Example: assign the Contact DLO to a Region 1 data space with the filter Region EQUALS Region 1, and associate the same DLO to a Region 2 data space with a different filter.
- Marketing Cloud Engagement (business units): when configuring data streams, you map business units directly to data spaces. A business unit can be mapped to multiple data spaces, and a single data space can accept data from multiple business units.

### 5. Why data spaces come first

- Data spaces are the foundational layer of governance in Data 360.
- Architecting the right data spaces first ensures enterprise data from CRMs, marketing platforms and external data lakes is partitioned securely before granular user-level permissions are applied.
- Resources: Salesforce Help articles About Data Spaces and Add Data to a Data Space Using Data Lake Objects.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data space | A logical boundary in the Data 360 instance that segregates data, metadata and processes. |
| Default data space | The data space Data 360 creates automatically when first enabled; may be sufficient for smaller organizations. |
| Data lake object (DLO) | The storage object that ingested data lands in; a DLO can be associated with multiple data spaces, each with its own filter. |
| Data model object (DMO) | A model object, such as the account or unified individual DMO, that is mapped to a data space and exposed on the segment canvas for that space. |
| Data stream | The ingestion configuration for a source; you select the data space where its data deploys. |
| Calculated insight | A multidimensional metric built via SQL or Visual Builder that calculates only the data within the selected data space. |
| Marketing Cloud Engagement business unit | A source-side unit that is mapped to data spaces when configuring data streams; many-to-many mapping to data spaces is allowed. |
| Data Explorer | The tool used to query data; you first select the appropriate data space. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why enterprises need logical boundaries in a single Data 360 instance.
- [ ] I can define a data space and state that it segregates data, metadata and processes.
- [ ] I know Data 360 creates a default data space when first enabled.
- [ ] I can list how data streams, Data Explorer, calculated insights, segmentation and policy enforcement depend on a data space.
- [ ] I can describe how one CRM DLO is shared across data spaces using filters.
- [ ] I can explain the many-to-many mapping of Marketing Cloud Engagement business units to data spaces.
- [ ] I understand data spaces come before granular user-level permissions.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How can data spaces segregate data from a single Salesforce CRM org into region-specific partitions?

- [ ] A. By deploying separate standard data bundles for each region
- [x] **B. By using filters on the data lake object when associating it to different data spaces** ✅
- [ ] C. By creating separate Data 360 instances for each region
- [ ] D. By applying different fully qualified keys to the data model object

**Answer:** B

> [!TIP]
>
> **Why:** A single object such as Contacts is ingested into one DLO, which is then associated with multiple data spaces, each with a filter (for example Region EQUALS Region 1). Separate bundles, separate instances or different fully qualified keys aren't how data spaces partition the data.

### Question 2

Before a user can build a segment or a calculated insight, what architectural context must they select first?

- [x] **A. The data space** ✅
- [ ] B. The external data lake
- [ ] C. The target data model object (DMO)
- [ ] D. The data stream

**Answer:** A

> [!TIP]
>
> **Why:** Segments and calculated insights both operate within a data space. The marketer defines the data space for a segment, and a data space is chosen from the dropdown for a calculated insight. The available DMOs depend on that selection.

### Question 3

What does Data 360 do when it is first enabled?

- [x] **A. Creates a default data space automatically** ✅
- [ ] B. Requires you to create at least three custom data spaces
- [ ] C. Creates one data space per region
- [ ] D. Creates no data spaces until a segment is built

**Answer:** A

> [!TIP]
>
> **Why:** Every Data 360 org starts with an automatically created default data space, which may be enough for smaller organizations.

### Question 4

Which best describes a data space?

- [ ] A. A folder used only to organize assets
- [x] **B. A logical boundary that segregates data, metadata and processes** ✅
- [ ] C. A physical copy of the Data 360 instance
- [ ] D. A permission set assigned to users

**Answer:** B

> [!TIP]
>
> **Why:** A data space is a logical boundary segregating data, metadata and processes. It's more than a folder, it isn't a separate instance, and it isn't a permission set, although it works with security policies.

### Question 5

A calculated insight is built in a particular data space. What data does it calculate?

- [ ] A. Data from all data spaces in the org
- [x] **B. Only the data within that selected data space** ✅
- [ ] C. Only data from the default data space
- [ ] D. Only data from Marketing Cloud Engagement

**Answer:** B

> [!TIP]
>
> **Why:** The insight only calculates the data within the data space selected from the dropdown, whether it is built with SQL or the Visual Builder.

### Question 6

What determines the DMOs a marketer sees on the segment canvas?

- [ ] A. The user's profile only
- [x] **B. The data space selected for the segment, and the DMOs mapped to it** ✅
- [ ] C. All DMOs in the org, regardless of data space
- [ ] D. The data stream's refresh schedule

**Answer:** B

> [!TIP]
>
> **Why:** The segment canvas exposes only the DMOs mapped to the data space selected for the segment.

### Question 7

Which statements about mapping Marketing Cloud Engagement business units to data spaces are true? (Select all that apply.)

- [x] **A. A business unit can be mapped to multiple data spaces** ✅
- [x] **B. A single data space can accept data from multiple business units** ✅
- [ ] C. Business units can only be mapped one-to-one
- [x] **D. Mapping is done when configuring data streams** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Business units are mapped to data spaces when configuring data streams, and the mapping is flexible in both directions. It isn't restricted to one-to-one.

### Question 8

Why is a European marketing user kept from querying North American records in a multi-region enterprise?

- [x] **A. Data spaces and security policies partition data and control query access** ✅
- [ ] B. Data Explorer cannot query regional data
- [ ] C. European users are always given the default data space
- [ ] D. Calculated insights block cross-region records

**Answer:** A

> [!TIP]
>
> **Why:** Data space assignment and security policies control query access, so users only see the metadata and records they're permitted to view. This supports compliance with privacy and regional rules.

### Question 9

In what order should governance be applied in Data 360?

- [ ] A. Granular user-level permissions first, then data spaces
- [x] **B. Data spaces first, then granular user-level permissions** ✅
- [ ] C. Only data spaces; user-level permissions aren't needed
- [ ] D. Segments first, then data spaces

**Answer:** B

> [!TIP]
>
> **Why:** Data spaces are the foundational macro-level layer. Partition data with the right data spaces first, then apply granular user-level rules, which the next unit covers.

### Question 10

When configuring a data stream, what must you select?

- [x] **A. The data space where the data deploys** ✅
- [ ] B. Only the segment that will use the data
- [ ] C. The calculated insight to populate
- [ ] D. The Marketing Cloud business unit's password

**Answer:** A

> [!TIP]
>
> **Why:** Ingestion operates within a data space, so you select the data space where the data stream's data deploys.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, D |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Partition Data with Data Spaces](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/partition-data-with-data-spaces)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [↪️ Next **2️⃣ Design Access Control Strategies**](../02-design-access-control-strategies/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
