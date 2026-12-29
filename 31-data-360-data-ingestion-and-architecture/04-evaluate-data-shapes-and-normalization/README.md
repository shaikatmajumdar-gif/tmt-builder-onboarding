# Evaluate Data Shapes and Normalization

> [!NOTE]
>
> Section 4 of 5 · Module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · original page: [Evaluate Data Shapes and Normalization](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/evaluate-data-shapes-and-normalization)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains a common structural mismatch in Data 360 projects. Source systems such as marketing platforms and legacy flat-file exports usually supply denormalized (wide) data, but the Customer 360 Data Model is built on normalized (tall) data. You learn how to tell the two shapes apart. You also learn why mapping wide data straight to a normalized Data Model Object (DMO) risks data loss, inaccurate identity resolution and failed segmentation, and why you must transform the structure before you map.

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **3️⃣ Understand Keys In Data 360**](../03-understand-keys-in-data-360/README.md) · [↪️ Next **5️⃣ Apply Transforms to Cleanse Data**](../05-apply-transforms-to-cleanse-data/README.md)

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

### 1. The data structure disconnect

- Customer source data often arrives denormalized, but the Data 360 Customer 360 Data Model is built on normalized data.
- Mapping denormalized data directly to a normalized model without understanding the difference risks data loss, inaccurate identity resolution and failed segmentation.
- As a Solution Engineer, you should check the shape of the source data before you plan mappings.

### 2. Denormalized (Wide) data

- Denormalized data combines information into a single table to make retrieval faster for specific applications. Think of a wide spreadsheet with everything about a customer in one row.
- Attributes are listed as columns, for example `Email_1`, `Email_2`, `Phone_Home` and `Phone_Work`. Adding another value means adding another column.
- Data often arrives in this shape because it is the native export format of many source systems, such as marketing platforms and flat files.
- Example: one row for `Customer_ID` 101, Sally Smith, with her address, a Home Email column and a Work Email column.

### 3. Normalized (Tall) data

- Normalized data is divided into multiple related tables to reduce redundancy and inconsistency. It is the standard for relational databases and the native structure of the Customer 360 Data Model.
- The structure is tall. To add a 3rd or 4th email, you add rows, not columns.
- Data is split into logical groupings. Profile data lives in an Individual object, and contact information lives in separate Contact Point objects.
- Tables are linked by a key. In the example, Table A (Individual) holds Customer_ID 101, Sally Smith and her address. Table B (Contact Point Email) has rows E1 (sally@home.demo) and E2 (sally@work.demo), each linked to Customer ID 101.
- Data Model Objects (DMOs) are normalized, and your data must fit this structure to use Identity Resolution.

### 4. Why it matters: the mapping mistake

- The most common mistake in data harmonization is mapping a denormalized DLO to a normalized DMO.
- If you map only the Home Email column to the Email Address field of the Contact Point Email DMO, the Work Email has nowhere to go and that data point is lost.
- The fix is to transform the data structure (wide to tall) before mapping, so that each email becomes its own row linked to the individual.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Denormalized data | Data combined into a single wide table, with attributes as columns, to make retrieval faster for specific applications. |
| Normalized data | Data split into multiple related tables to reduce redundancy and inconsistency. It has a tall structure in which new values are added as rows. |
| Wide structure | A layout where each additional attribute is a new column, such as `Email_1` and `Email_2`. |
| Tall structure | A layout where each additional value is a new row in a related table. |
| DLO (Data Lake Object) | The storage object for ingested source data. It often mirrors the denormalized source shape. |
| DMO (Data Model Object) | A normalized object in the Customer 360 Data Model, such as Individual or Contact Point Email. |
| Contact Point objects | Separate DMOs that hold contact information, such as email, linked to the Individual. |
| Identity Resolution | The Data 360 process that matches and unifies profiles. It requires data to fit the normalized structure. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define denormalized (wide) and normalized (tall) data.
- [ ] I can explain that the Customer 360 Data Model and its DMOs are normalized.
- [ ] I can explain why mapping `Home Email` alone loses the Work Email.
- [ ] I can name the risks: data loss, inaccurate identity resolution and failed segmentation.
- [ ] I know to transform the data structure before mapping a denormalized DLO to a normalized DMO.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following best describes Denormalized data?

- [ ] A. Data divided into multiple tables with relationships to reduce redundancy.
- [ ] B. Data where attributes are stacked in rows (Tall structure).
- [x] **C. Data combined into a single table with attributes listed as columns (Wide structure).** ✅
- [ ] D. Data that has been processed by the Identity Resolution engine.

**Answer:** C

> [!TIP]
>
> **Why:** Denormalized data is a wide single table with attributes as columns. The first two options describe normalized data. Identity Resolution output is unrelated to data shape.

### Question 2

Why must you often normalize data before mapping it to the Customer 360 Data Model?

- [ ] A. To encrypt the data for security purposes.
- [x] **B. To prevent data loss when a source record contains multiple values (like two emails) but the target DMO expects distinct rows.** ✅
- [ ] C. To convert all text fields into numeric values.
- [ ] D. To compress the file size for faster ingestion.

**Answer:** B

> [!TIP]
>
> **Why:** The target DMOs are normalized, with one row per value. Without transformation, extra values such as a second email have no place to land and are lost. Normalization is not about encryption, numeric conversion or compression.

### Question 3

A source file has columns `Home Email` and `Work Email`. You map only `Home Email` to the Email Address field of the Contact Point Email DMO. What happens?

- [ ] A. Both emails are mapped automatically.
- [x] **B. The Work Email has no place to go and is effectively lost.** ✅
- [ ] C. The Home Email is rejected.
- [ ] D. Identity Resolution creates the missing row automatically.

**Answer:** B

> [!TIP]
>
> **Why:** One column maps to one field, so the second email is left unmapped and lost unless you transform the data into rows first.

### Question 4

Which are characteristics of normalized data? Select all that apply.

- [x] **A. Tall structure** ✅
- [x] **B. Data split into related tables** ✅
- [ ] C. All attributes in one row
- [x] **D. New values are added as rows** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Normalized data is tall, split into related tables, and grows by adding rows. Putting all attributes in one row is denormalized.

### Question 5

In the example, how are the Individual table and the Contact Point Email table related?

- [ ] A. By the Email_ID in the Individual table
- [x] **B. By the Customer ID (Link) column in the Contact Point Email table** ✅
- [ ] C. They are not related
- [ ] D. By the Name column

**Answer:** B

> [!TIP]
>
> **Why:** Each Contact Point Email row carries the Customer ID (for example 101) that links it to the Individual.

### Question 6

What is the recommended fix when a denormalized DLO must feed a normalized DMO?

- [ ] A. Map only the first column of each type
- [x] **B. Transform the data structure before mapping** ✅
- [ ] C. Skip Identity Resolution
- [ ] D. Delete the extra columns

**Answer:** B

> [!TIP]
>
> **Why:** The data structure must be transformed (wide to tall) before mapping so that no values are lost.

### Question 7

Which risks arise from mapping denormalized data directly to a normalized model? Select all that apply.

- [x] **A. Data loss** ✅
- [x] **B. Inaccurate identity resolution** ✅
- [x] **C. Failed segmentation** ✅
- [ ] D. Automatic encryption of fields

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The source names data loss, inaccurate identity resolution and failed segmentation as the risks. Encryption is not involved.

### Question 8

Why does source data often arrive in denormalized form?

- [ ] A. Data 360 requires it for ingestion
- [x] **B. It is the native export format of many source systems such as marketing platforms and flat files** ✅
- [ ] C. Normalized data cannot be exported
- [ ] D. It reduces redundancy

**Answer:** B

> [!TIP]
>
> **Why:** Many source systems natively export wide, flat data. Denormalized data does not reduce redundancy. That is the purpose of normalization.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | A, B, D |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Evaluate Data Shapes and Normalization](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/evaluate-data-shapes-and-normalization)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **3️⃣ Understand Keys In Data 360**](../03-understand-keys-in-data-360/README.md) · [↪️ Next **5️⃣ Apply Transforms to Cleanse Data**](../05-apply-transforms-to-cleanse-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
