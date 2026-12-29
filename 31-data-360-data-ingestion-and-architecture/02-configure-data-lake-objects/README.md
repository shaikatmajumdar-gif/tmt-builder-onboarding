# Configure Data Lake Objects

> [!NOTE]
>
> Section 2 of 5 · Module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · original page: [Configure Data Lake Objects](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/configure-data-lake-objects)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> Configure Data Lake Objects (module) has 1 unit(s): Configure Data Lake Objects. A standard data lake object (DLO) for ingested data is a container where data is physically copied and stored within Data 360.

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **1️⃣ Design Your Data Ingestion Strategy**](../01-design-your-data-ingestion-strategy/README.md) · [↪️ Next **3️⃣ Understand Keys In Data 360**](../03-understand-keys-in-data-360/README.md)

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

### 1. Configure Data Lake Objects

- When a Data Stream connects to a source, it does not immediately map data to the Customer 360 Data Model.
- Data Lake Object (DLO): The storage container for the raw data.
- Once a connection to source data has been made with a Data Stream, Data 360 creates a DLO to represent it regardless of whether data is physically ingested or federated (Zero Copy).
- A standard data lake object (DLO) for ingested data is a container where data is physically copied and stored within Data 360.
- The DLO exists in Data 360 to store the schema and metadata, but the actual data rows remain in the external data lake.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Lake Object (DLO) | The storage container for the raw data. |
| Transform | The logic to reshape the data. |
| Salesforce Help | Data Objects in Data 360 |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the key ideas of Configure Data Lake Objects.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When you configure a Data Stream in Data 360, what object is immediately created to serve as the staging table for the raw data?

- [ ] A. Data Model Object (DMO)
- [ ] B. Calculated Insight Object (CIO)
- [x] **C. Data Lake Object (DLO)** ✅
- [ ] D. Data Graph

**Answer:** C

> [!TIP]
>
> **Why:** Offline best-effort pick: this option's wording best matches the badge text. Supporting passage: “This container is the Data Lake Object (DLO), a staging table that mirrors the schema of the source system.”

### Question 2

Which type of Data Lake Object acts as a reference pointer to data remaining physically stored in an external platform, such as Snowflake or Databricks?

- [x] **A. External Data Lake Object** ✅
- [ ] B. Standard Data Lake Object
- [ ] C. Unstructured Data Lake Object
- [ ] D. System Data Lake Object

**Answer:** A

> [!TIP]
>
> **Why:** Offline best-effort pick: this option's wording best matches the badge text. Supporting passage: “An external data lake object is a storage container that acts as a reference pointer to data that remains physically stored in an external platform (e.g., Snowflake, Databricks).”

### Question 3

Fill in the blank: Did this _____ help you with this unit?

- [ ] A. profile
- [ ] B. object
- [x] **C. audio** ✅
- [ ] D. cookies

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Did this audio help you with this unit?”

### Question 4

Fill in the blank: Standard Data Lake _____ (Ingested)

- [ ] A. files
- [ ] B. profile
- [x] **C. object** ✅
- [ ] D. stored

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “Standard Data Lake Object (Ingested)”

### Question 5

Fill in the blank: Unstructured Data Lake _____ (UDLO)

- [ ] A. storage
- [x] **B. object** ✅
- [ ] C. understand
- [ ] D. stored

**Answer:** B

> [!TIP]
>
> **Why:** The badge text states: “Unstructured Data Lake Object (UDLO)”

### Question 6

Fill in the blank: External Data Lake _____ (Virtual DLO)

- [ ] A. examples
- [x] **B. object** ✅
- [ ] C. cookies
- [ ] D. advertising

**Answer:** B

> [!TIP]
>
> **Why:** The badge text states: “External Data Lake Object (Virtual DLO)”

### Question 7

Fill in the blank: After _____ this unit, you’ll be able to:

- [ ] A. understand
- [ ] B. salesforce
- [x] **C. completing** ✅
- [ ] D. physically

**Answer:** C

> [!TIP]
>
> **Why:** The badge text states: “After completing this unit, you’ll be able to:”

### Question 8

Fill in the blank: Define the relationship between Data Streams and Data Lake _____ (DLOs).

- [x] **A. objects** ✅
- [ ] B. examples
- [ ] C. unstructured
- [ ] D. functional

**Answer:** A

> [!TIP]
>
> **Why:** The badge text states: “Define the relationship between Data Streams and Data Lake Objects (DLOs).”


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | C |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure Data Lake Objects](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/configure-data-lake-objects)
- Generated by: Offline extractive summariser

> [!NOTE]
>
> Quiz answers were chosen offline by comparing each option with the badge text (Trailhead does not publish them); verify against the module or re-run with a Claude backend for authoritative explanations.

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **1️⃣ Design Your Data Ingestion Strategy**](../01-design-your-data-ingestion-strategy/README.md) · [↪️ Next **3️⃣ Understand Keys In Data 360**](../03-understand-keys-in-data-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
