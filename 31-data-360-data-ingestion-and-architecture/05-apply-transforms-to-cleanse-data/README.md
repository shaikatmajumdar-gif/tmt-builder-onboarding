# Apply Transforms to Cleanse Data

> [!NOTE]
>
> Section 5 of 5 · Module [Data 360 Data Ingestion and Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture) · original page: [Apply Transforms to Cleanse Data](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/apply-transforms-to-cleanse-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to cleanse and reshape raw data after it lands in Data 360 as Data Lake Objects (DLOs) and before it is mapped to the data model. Raw data is often inconsistent or denormalized (for example, a wide row holding every phone number for a customer), which can cause data loss or inaccurate identity resolution and segmentation. You learn two tools. Formula Fields are lightweight, row-level calculations configured in the Data Stream during ingestion. Data Transforms, either Streaming (SQL, near real-time) or Batch (visual canvas with nodes, scheduled), do heavier work after ingestion and write to a target DLO or DMO. You also learn use cases: composite keys, constants, UNION normalization, split, bucket, aggregate, format dates, flatten and filter. The guiding rule is: ingest raw data, transform it to clean and reshape it, then map it to the data model.

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **4️⃣ Evaluate Data Shapes and Normalization**](../04-evaluate-data-shapes-and-normalization/README.md)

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

### 1. Why transform data

- After Data Streams are configured, raw source data sits in Data 360 as Data Lake Objects (DLOs).
- Raw data is often inconsistent or denormalized, so it may not fit the standardized structure needed for identity resolution or segmentation.
- Denormalized data combines information into a single table for faster retrieval, like a wide spreadsheet with everything about a customer in one row.
- Transforms ensure schema compatibility and data hygiene and prevent issues like data loss or inaccurate identity resolution.
- Two tools: Formula Fields (simple, row-level, at ingestion) and Data Transforms (clean, reshape, normalize data in DLOs).

### 2. Formula Fields: lightweight transformations

- Formula Fields do simple, row-level manipulation immediately upon ingestion.
- They are configured directly in the Data Stream settings, with no separate pipeline.
- They create new, supplemental fields in the DLO, derived from other fields in the stream or from hard-coded values, and are calculated row by row as data is ingested.
- Use them to make data compatible with a Data Model Object (DMO) or to generate a valid Primary Key when you do not need to join or aggregate data.

### 3. Formula Field use cases

- Composite key: Order Details rows share the same `Order_ID`, so there is no primary key. Create `Order_SKU_Composite` using `CONCAT(sourceField['Order_ID'], "_", sourceField['SKU'])` and set it as the DLO Primary Key.
- Hard-coded static value: a Finance file has no Source System column, so create `Business_Unit` returning the string "Finance Department" to tell this data apart from other sources later.
- Standardizing formats: a source gives hours (0-23); use IF statements to convert them into a text Day Part (Morning, Afternoon or Evening).

### 4. Streaming Data Transforms

- Process and reshape data in near real-time as it flows in.
- Read one record from a source object, modify it, and write one or more records to a target object.
- Run continuously as a streaming process, picking up new or changed data immediately.
- Logic is defined with SQL statements.
- Choose them when data must be handled record by record as it arrives to trigger immediate actions.

### 5. Batch Data Transforms

- Used for complex operations on large datasets that do not need sub-second latency.
- Use a Visual Builder drag-and-drop canvas with nodes (Join, Aggregate, Filter and so on) instead of only SQL.
- Run as a repeatable series of operations on a schedule (hourly, daily) or manually.
- Many tasks can be done with either method; the implementation differs (SQL for Streaming, visual nodes for Batch).

### 6. Normalizing with UNION (streaming)

- Problem: the target DMO (Contact Point Phone) needs each phone number as a distinct row, but the source has `MobilePhone` and `WorkPhone` columns in one row.
- Solution: a streaming transform with the `UNION` operator splits one source record into separate records, one per phone type.
- The source example with two customers and two phone columns produces four rows in the target DLO, each with `Customer_ID`, `PhoneNumber` and `PhoneType` (Mobile or Work). The NULL work phone for customer 102 still appears as a row in the source example.

### 7. Split transforms

- Field-level Split is an operation in Batch Data Transforms. It breaks one text column into several columns based on a delimiter such as a comma or space. You select the column, specify the delimiter and define the new column labels. To split into more than two parts, add multiple split instances. Example: `123 Main St, San Francisco, CA` becomes Street, City and State.
- Object-level Split is an architectural pattern with Streaming Data Transforms. There is no single split node. You create multiple streaming transforms that read the same source DLO and write to different target DLOs, for example Transform A writes customer attributes to a Customer Profile DLO and Transform B writes transaction attributes to a Purchase Engagement DLO.

### 8. Other batch transform use cases

- Bucketing: a Bucket Transformation in a batch transform turns numeric values into ranges such as High, Medium and Low (for example above 100 is High Yield), and can group text values (CA, OR, WA into West Coast).
- Aggregating: an Aggregate Node groups rows (for example by Account Name) and calculates a Sum to create account-level metrics from transaction records.
- Format Dates: standardizes inconsistent text dates (such as 01/06/2023, which could be MM/DD or DD/MM) to a format like yyyy-MM-dd so they are recognized as dates for filtering and sorting.
- Flatten: the Flatten Transformation converts nested hierarchies (reporting structures, subsidiaries) into a list, tracking each node and its ancestors.
- Filter: a Filter Node removes rows that do not meet criteria (for example `Status == 'Escalated'`) before writing to the target object.

### 9. Formula Fields vs. Data Transforms

- Complexity: Formula Fields are simple row-level logic (concatenate, replace, IF/THEN). Transforms handle complex logic (joins, aggregations, unions, filtering).
- Timing: Formula Fields run during ingestion. Transforms run after ingestion.
- Usage: Formula Fields suit primary keys, fixing formats and hard-coding constants. Transforms suit normalizing structures, merging sources and calculating aggregations.
- Output: Formula Fields add fields to the current DLO. Transforms write data to a different target DLO or DMO.
- Remember: ingest raw data, transform to clean and reshape, then map to the data model.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Lake Object (DLO) | The storage object in Data 360 that holds raw ingested source data. |
| Denormalized data | Data combined into a single wide table (for example all of a customer's information in one row) to speed retrieval for specific applications. |
| Formula Field | A row-level calculated field defined in Data Stream settings that adds a new field to the DLO at ingestion. |
| Streaming Data Transform | A SQL-based transform that runs continuously, reading one record and writing one or more records to a target object in near real-time. |
| Batch Data Transform | A visual, node-based transform for complex operations on large datasets, run on a schedule or manually. |
| UNION | A SQL operator that combines results of queries; used to split one wide record into multiple rows. |
| Bucket Transformation | A batch transform that groups numeric ranges or text values into categories. |
| Aggregate Node | A batch node that groups and summarizes data, for example summing purchase amounts per account. |
| Flatten Transformation | A batch transform that converts nested hierarchical data into a list that tracks each node and its ancestors. |
| Composite key | A primary key built by concatenating multiple fields, for example Order_ID plus SKU. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Composite key formula field

```
CONCAT(sourceField['Order_ID'], "_", sourceField['SKU'])
```

### Normalize phone columns with UNION in a streaming transform

```sql
SELECT CustomerId, MobilePhone as PhoneNumber, "Mobile" as PhoneType FROM Source
UNION
SELECT CustomerId, WorkPhone as PhoneNumber, "Work" as PhoneType FROM Source
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why raw or denormalized data needs transforming before identity resolution and segmentation.
- [ ] I can describe what Formula Fields are and give three use cases (composite key, constant, format or IF logic).
- [ ] I can choose between Streaming and Batch transforms based on latency needs.
- [ ] I know Streaming uses SQL and runs continuously, while Batch uses a node canvas and runs on a schedule or manually.
- [ ] I can explain how UNION in a streaming transform normalizes wide phone columns into rows.
- [ ] I can distinguish field-level Split (batch) from object-level Split (multiple streaming transforms).
- [ ] I can name the batch operations for bucketing, aggregating, formatting dates, flattening and filtering.
- [ ] I can compare Formula Fields and Data Transforms on complexity, timing, usage and output.
- [ ] I remember the flow: ingest raw data, transform, then map to the data model.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

You’re designing a solution for a retailer that requires data to be processed record-by-record as it arrives to trigger immediate, real-time actions. Which transformation tool should you select?

- [ ] A. Batch Data Transform
- [ ] B. Zero Copy Federation
- [ ] C. Data Cloud One
- [x] **D. Streaming Data Transform** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Streaming Data Transforms run continuously and process each record in near real-time as it arrives. Batch transforms run on a schedule or manually. Zero Copy Federation and Data Cloud One are not transformation tools for this need.

### Question 2

A source system exports customer data in a denormalized wide format, where Home_Phone and Work_Phone exist as separate columns in a single row. What transformation logic should you apply to fix this?

- [ ] A. Use a JOIN operator to combine columns
- [ ] B. Use an AGGREGATE node to summarize the phone numbers
- [x] **C. Use a UNION operator in a Streaming Transform to split the single record into two distinct rows** ✅
- [ ] D. Use a Filter node to remove the Work Phone column

**Answer:** C

> [!TIP]
>
> **Why:** Normalizing wide data into one row per phone number is done with UNION in a streaming transform. JOIN combines sources, AGGREGATE summarizes, and Filter removes rows (not columns), so none of them reshape the data.

### Question 3

Order Details data has no primary key because multiple rows share the same Order_ID. What is the lightest-weight solution?

- [x] **A. Create a formula field that concatenates Order_ID and SKU and set it as the Primary Key** ✅
- [ ] B. Build a batch transform with an Aggregate node
- [ ] C. Use a Flatten transformation
- [ ] D. Use a Filter node on Order_ID

**Answer:** A

> [!TIP]
>
> **Why:** A formula field in the Data Stream can build a composite key with CONCAT at ingestion, and it can be set as the DLO primary key. Aggregation, flattening and filtering do not create a key.

### Question 4

Which statements about Formula Fields are true? (Select all that apply.)

- [x] **A. They are configured in the Data Stream settings** ✅
- [x] **B. They are calculated row by row during ingestion** ✅
- [ ] C. They write output to a different target DLO
- [ ] D. They are used for joins and aggregations

**Answer:** A, B

> [!TIP]
>
> **Why:** Formula Fields are configured in the stream and calculated row by row at ingestion, adding fields to the current DLO. Writing to a different target and doing joins or aggregations are features of Data Transforms.

### Question 5

Which transform type uses a drag-and-drop canvas with nodes and runs on a schedule?

- [ ] A. Streaming Data Transform
- [x] **B. Batch Data Transform** ✅
- [ ] C. Formula Field
- [ ] D. Zero Copy Federation

**Answer:** B

> [!TIP]
>
> **Why:** Batch Data Transforms use the Visual Builder canvas with nodes (Join, Aggregate, Filter) and run on a schedule or manually. Streaming transforms use SQL.

### Question 6

Marketing wants to segment customers as High, Medium or Low based on a numeric Customer Spend field. Which option fits best?

- [x] **A. A Bucket Transformation in a batch transform** ✅
- [ ] B. A UNION in a streaming transform
- [ ] C. A Format Dates transformation
- [ ] D. A Flatten transformation

**Answer:** A

> [!TIP]
>
> **Why:** Bucket transformations categorize numeric values into defined ranges (such as High Yield above 100) within a batch transform.

### Question 7

A single text column contains `123 Main St, San Francisco, CA`. How do you separate it into Street, City and State?

- [x] **A. Use the Split transformation in a batch transform with a comma delimiter, adding multiple instances for more than two parts** ✅
- [ ] B. Use a Filter node
- [ ] C. Use an Aggregate node grouped by address
- [ ] D. Use a hard-coded formula field

**Answer:** A

> [!TIP]
>
> **Why:** The field-level Split transformation in Batch Data Transforms breaks a text column on a delimiter. For more than two parts, you add multiple split instances.

### Question 8

How do you perform an object-level split, so customer attributes and transaction attributes from one source DLO go to different target DLOs?

- [ ] A. Use a single split node in a streaming transform
- [x] **B. Create multiple streaming data transforms that read the same source DLO and write to different target DLOs** ✅
- [ ] C. Use a formula field in the Data Stream
- [ ] D. Use a Bucket Transformation

**Answer:** B

> [!TIP]
>
> **Why:** Object-level split is a pattern, not a single node: several streaming transforms read the same source and each writes to a different target DLO.

### Question 9

You need total purchase amount per account from individual sales transactions. Which tool should you use?

- [ ] A. Formula Field
- [x] **B. Aggregate Node in a batch transform** ✅
- [ ] C. Filter Node
- [ ] D. Format Dates transformation

**Answer:** B

> [!TIP]
>
> **Why:** An Aggregate Node groups by a field such as Account Name and calculates a Sum. Formula Fields are row-level only and cannot aggregate.

### Question 10

Which comparisons between Formula Fields and Data Transforms are correct? (Select all that apply.)

- [x] **A. Formula Fields occur during ingestion; transforms occur after ingestion** ✅
- [x] **B. Formula Fields add fields to the current DLO; transforms write to a different target DLO or DMO** ✅
- [ ] C. Formula Fields are best for complex joins
- [x] **D. Transforms are best for normalizing structures and merging sources** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Formula Fields are simple, at ingestion, and add fields to the same DLO. Transforms are post-ingestion, handle complex logic like joins and merging, and write to a target. Complex joins are not a Formula Field use.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | A |
| 4 | A, B |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Apply Transforms to Cleanse Data](https://trailhead.salesforce.com/content/employee/modules/data-360-data-ingestion-and-architecture/apply-transforms-to-cleanse-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Ingestion and Architecture**](../README.md) · [⬅️ Previous **4️⃣ Evaluate Data Shapes and Normalization**](../04-evaluate-data-shapes-and-normalization/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
