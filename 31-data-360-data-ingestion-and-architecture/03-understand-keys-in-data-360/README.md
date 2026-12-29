# Understand Keys In Data 360

> [!NOTE]
>
> Section 3 of 5 · Module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · original page: [Understand Keys In Data 360](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/understand-keys-in-data-360)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the key types you need to model data correctly in Data 360. It covers three universal relational-database concepts: Primary Key, Foreign Key and Composite Key. It also covers one concept specific to Data 360, the Fully Qualified Key (FQK). You learn what each key does, when to use it and where you configure it. Used correctly, keys give you data uniqueness, integrity and good performance. Primary keys drive upsert logic. Foreign keys enable relationships for segmentation. Composite keys make non-unique source fields unique. Key qualifiers prevent ID collisions between sources.

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **2️⃣ Configure Data Lake Objects**](../02-configure-data-lake-objects/README.md) · [↪️ Next **4️⃣ Evaluate Data Shapes and Normalization**](../04-evaluate-data-shapes-and-normalization/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Learning objectives

- Differentiate between the key types in Data 360.
- Apply the correct key strategy to ensure data uniqueness, integrity and performance.

### 2. Primary Key (PK)

- A Primary Key is a field that uniquely identifies a record within a Data Lake Object (DLO) or Data Model Object (DMO).
- It is the basis for the system's upsert logic. When new data arrives, Data 360 uses the PK to decide whether to create a new record or update an existing one.
- It is a universal RDBMS concept, not specific to Data 360.

### 3. Foreign Key (FK)

- A Foreign Key is a field in one object that refers to the Primary Key of another object. It is the standard way to create relationships, such as linking an Order to a Customer.
- Example: the `IndividualId` field in the Sales Order object is an FK pointing to the `IndividualId` PK in the Individual object.
- Without FKs you cannot traverse relationships for segmentation, such as finding all Individuals who bought Product X.

### 4. Composite Key (formula-based)

- Use a composite key when no single source field is unique. For example, in an Order Details file `Order_ID` repeats for every line item in an order.
- A composite key combines two or more fields into a new unique value, which can then be used as the Primary Key.
- You create it during Data Stream configuration using a Formula Field.
- Example formula: `CONCAT(sourceField['OrderId'], "_", sourceField['SKU'])`. It produces a value such as `1001_Sock`.
- Composite keys are formulas for file-based sources.

### 5. Fully Qualified Key (FQK)

- The FQK is the Data 360-specific key type. It prevents key conflicts when different sources share the same ID values. For example, Org A and Org B may both have a contact with ID `001`.
- Without a key qualifier, Data 360 does not merge those records. It stores both with the same ID, so it misinterprets relationships during joins (segmentation, calculated insights and queries).
- Data 360 adds a separate key qualifier field (such as `KQ_Id`) to the DLO and DMO to identify each record's source. It does not modify the source ID itself.
- FQK = Source Key + Key Qualifier. The source key (such as `001`) is the original ID from the source system, for example a CRM contact ID or a Marketing Cloud Engagement subscriber key. It stays in its own field. The key qualifier (such as OrgA or OrgB) is the value you configure to identify the data source.
- You configure key qualifiers on individual DLO fields from the Data Lake Objects tab, not through formulas.
- Configure a key qualifier for every DLO field that contains a primary or foreign key.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Primary Key (PK) | A field that uniquely identifies a record in a DLO or DMO and drives upsert logic. |
| Foreign Key (FK) | A field in one object that refers to the Primary Key of another object, creating a relationship. |
| Composite Key | A new unique value created by combining two or more fields with a formula field in the Data Stream, usable as a Primary Key. |
| Fully Qualified Key (FQK) | A Data 360-specific key made of the source key plus a key qualifier, which avoids ID conflicts across sources. |
| Key Qualifier | A configured value identifying the data source, stored in a separate field (such as `KQ_Id`) that Data 360 adds to the DLO and DMO. |
| Upsert | Logic that creates a new record or updates an existing one, based on the Primary Key. |
| Data Lake Object (DLO) | The object that stores ingested data. Key qualifiers are configured on its fields. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Composite key formula for Order Details

```text
CONCAT(sourceField['OrderId'], "_", sourceField['SKU'])
-- e.g. OrderId 1001 + SKU Sock => "1001_Sock" (use as Primary Key)
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define Primary Key and explain its role in upsert logic.
- [ ] I can explain how a Foreign Key enables relationships and segmentation.
- [ ] I know when to use a composite key and can write a CONCAT formula for one.
- [ ] I can explain why overlapping IDs from different sources cause problems.
- [ ] I know that FQK = Source Key + Key Qualifier.
- [ ] I know key qualifiers are configured on DLO fields in the Data Lake Objects tab, for every field holding a primary or foreign key.
- [ ] I know composite keys are formulas, while key qualifiers are not.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

You are ingesting customer data from both Salesforce CRM (Contacts) and Marketing Cloud Engagement (Subscribers). Because Engagement uses the CRM Contact ID as its primary Subscriber Key, both data streams share the exact same ID values. When mapping both of these data streams to the Individual DMO, which key strategy should you apply to prevent Data 360 from misinterpreting the combined data due to overlapping identifiers?

- [ ] A. Create a Composite Key using a formula field in the Data Stream
- [x] **B. Configure a Key Qualifier on the Data Lake Object (DLO) fields** ✅
- [ ] C. Map the Contact ID to the Party Identifier field.
- [ ] D. Use the Root Key from the Data Graph.

**Answer:** B

> [!TIP]
>
> **Why:** Key qualifiers are configured on DLO fields so each record's source is identified, giving a Fully Qualified Key (source key + key qualifier). A composite key combines fields to make a row unique within one file and does not distinguish sources. Party Identifier and Data Graph Root Key are not the mechanism for resolving ID collisions.

### Question 2

You are setting up a Data Stream for a file containing Order Details. In this file, the OrderId column repeats multiple times because each row represents a different product purchased within that single order. How must you configure the keys to ensure the Data Lake Object (DLO) accepts the data?

- [ ] A. Map the OrderId directly to the Primary Key.
- [ ] B. Map the OrderId to a Foreign Key.
- [x] **C. Create a Composite Key formula combining OrderId and SKU.** ✅
- [ ] D. Use the Party Identifier as the Primary Key.

**Answer:** C

> [!TIP]
>
> **Why:** OrderId is not unique, so it cannot be the Primary Key. Combining OrderId and SKU with a formula field gives a unique value to use as the Primary Key. Mapping OrderId as an FK does not give a unique PK, and Party Identifier is unrelated.

### Question 3

What is the Primary Key used for in the system's upsert logic?

- [ ] A. To encrypt records
- [x] **B. To decide whether to create a new record or update an existing one** ✅
- [ ] C. To join data across orgs
- [ ] D. To qualify the source of the data

**Answer:** B

> [!TIP]
>
> **Why:** When new data arrives, Data 360 uses the Primary Key to decide whether to insert or update. Key qualifiers, not PKs, identify sources.

### Question 4

In the Sales Order object, `IndividualId` points to the `IndividualId` Primary Key in the Individual object. What type of key is it in Sales Order?

- [ ] A. Primary Key
- [ ] B. Composite Key
- [x] **C. Foreign Key** ✅
- [ ] D. Key Qualifier

**Answer:** C

> [!TIP]
>
> **Why:** A field in one object that refers to the Primary Key of another object is a Foreign Key.

### Question 5

Which statements about Fully Qualified Keys are true?

- [x] **A. FQK = Source Key + Key Qualifier** ✅
- [ ] B. Data 360 modifies the original source ID to make it unique
- [x] **C. Data 360 adds a separate key qualifier field such as `KQ_Id` to the DLO and DMO** ✅
- [ ] D. FQKs are created with a CONCAT formula in the Data Stream

**Answer:** A, C

> [!TIP]
>
> **Why:** The FQK is the source key plus a key qualifier, held in a separate field that Data 360 adds. The source ID is not modified, and key qualifiers are configured on DLO fields rather than by formula.

### Question 6

Where do you configure key qualifiers?

- [ ] A. In a Formula Field during Data Stream configuration
- [x] **B. On individual DLO fields from the Data Lake Objects tab** ✅
- [ ] C. In the Segment builder
- [ ] D. Only in the source CRM org

**Answer:** B

> [!TIP]
>
> **Why:** Key qualifiers are configured on individual DLO fields from the Data Lake Objects tab. Formulas are used for composite keys.

### Question 7

Org A and Org B both have a contact with ID 001, and both are mapped to the Individual DMO with no key qualifier. What happens?

- [ ] A. Data 360 merges them automatically into one record
- [ ] B. Data 360 rejects the second record
- [x] **C. Data 360 stores both with the same ID, which can cause misinterpreted relationships in joins** ✅
- [ ] D. Data 360 renames the IDs automatically

**Answer:** C

> [!TIP]
>
> **Why:** Without a key qualifier, Data 360 does not merge the records. It stores both with the same ID, which breaks segmentation, calculated insights and queries.

### Question 8

For which DLO fields should you configure a key qualifier?

- [ ] A. Only the Primary Key field
- [ ] B. Only Foreign Key fields
- [x] **C. Every field that contains a primary or foreign key** ✅
- [ ] D. Every field in the DLO

**Answer:** C

> [!TIP]
>
> **Why:** Configure a key qualifier for every DLO field containing a primary or foreign key.

### Question 9

Why are Foreign Keys important for segmentation?

- [x] **A. They let you traverse relationships, e.g. find all Individuals who bought Product X** ✅
- [ ] B. They generate unique composite values
- [ ] C. They identify the data source
- [ ] D. They speed up file uploads

**Answer:** A

> [!TIP]
>
> **Why:** Without FKs you cannot traverse relationships between objects for segmentation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, C |
| 6 | B |
| 7 | C |
| 8 | C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand Keys In Data 360](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/understand-keys-in-data-360)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **2️⃣ Configure Data Lake Objects**](../02-configure-data-lake-objects/README.md) · [↪️ Next **4️⃣ Evaluate Data Shapes and Normalization**](../04-evaluate-data-shapes-and-normalization/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
