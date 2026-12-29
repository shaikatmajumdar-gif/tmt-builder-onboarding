# Harmonize and Unify Data

> [!NOTE]
>
> Section 3 of 4 · Module [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals) · original page: [Harmonize and Unify Data](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/harmonize-and-unify-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the harmonize and unify stage of Data 360, which comes after the connect stage. Data 360 takes raw, disparate data from sources such as Salesforce, Snowflake, and Amazon S3 and turns it into a clean, standardized, single view of the customer. The stage solves two problems. Data inconsistency means different systems label data differently, for example "First Name" versus "F_Name". Identity fragmentation means one customer exists as several separate records across email, loyalty, and ecommerce systems. The stage has three actions: transform (prepare and clean), harmonize (map to the Customer 360 Data Model), and unify (identity resolution). Governance tools sit alongside them. The unit takes about 10 minutes.

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Connect Data from Anywhere**](../02-connect-data-from-anywhere/README.md) · [↪️ Next **4️⃣ Analyze Data and Drive Action**](../04-analyze-data-and-drive-action/README.md)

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

### 1. Transform: prepare and clean the data

- Source systems such as external ERPs, legacy databases, and marketing platforms rarely format data in a reusable way, so data often needs cleaning or reformatting first.
- Bad data can cause data loss. For example, a source record has two email addresses but the destination allows one per row. Without normalization that splits it into two rows, the second email is lost.
- Bad data can cause inaccurate identity resolution. For example, 'John Smith' in sales may not match 'J. Smith' in marketing, which leaves duplicate profiles and fragmented histories.
- Bad data can block segmentation and filtering. For example, a 'Last Purchase Date' stored as text prevents a 'bought in the last 30 days' segment because time-based calculations don't work on text.
- Unprepared data can pollute analytics and waste storage. Junk such as closed tickets, test data, and nulls skews calculated insights like customer lifetime value. Sensitive fields that should have been dropped or masked stay visible. Data 360 also processes and stores useless data, which can affect performance and storage limits.
- Transformation makes data ready for segmentation and activation, which need clean, mapped fields.

### 2. Batch and streaming data transforms

- Batch data transforms give a visual interface to clean, filter, and manipulate large volumes of data as they are ingested. They suit bulk data such as historical records or nightly updates.
- A batch example is splitting a single text field like '123 Main St, San Francisco, CA' into street, city, and state fields. That makes it possible to segment on city. Batch transforms can also filter out test data and null values.
- Streaming data transforms run continuously and reshape data record by record the instant it arrives, in real time.
- A streaming example is normalizing user identifiers or contact details (such as phone number format) as live engagement data flows in from a mobile app.
- Streaming matters for time-sensitive interactions, where waiting for a batch update is too slow. Data is ready to trigger immediate personalized actions or insights.

### 3. Harmonize: standardize the language

- Harmonization maps data from various sources to the Customer 360 Data Model so every system speaks the same language.
- Example: the online store labels email as `User_ID` and the POS system labels it `E_Address`. Both are mapped to the single standard field Email Address in the contact point email data model object.
- A marketer building a segment just selects Email Address and doesn't need to know about the different source names.
- Users map raw source data from data lakes, warehouses, and other systems to standard objects. For example, `loyalty_member_id` maps to the standard party identification object.
- The standard model groups data into subject areas such as party (core customer info), engagement (clicks, opens, activity), and loyalty. This makes data easier for marketers, service agents, and data scientists to find and use.

### 4. Unify: identity resolution

- Identity resolution stitches disparate records into a single unified profile. It decides, for example, whether 'johnsmith@gmail.com' and 'j.smith@yahoo.com' are the same person.
- It gives teams a complete 360-degree view of the customer across all channels instead of fragmented records.
- The configuration is under your control and is made up of match rules and reconciliation rules. You can tune it for high precision matching or high consolidation.
- Match rules determine how records are linked. They can use exact matching (same Party ID), fuzzy matching (Jon vs John) at different precision levels, and normalized matching for phone numbers and emails to handle formatting differences.
- Reconciliation rules decide which value wins in the unified profile when systems disagree (for example NY vs NJ). The options are last updated (newest wins), most frequent (most common value wins), and source priority (trusted system wins).
- Real-time identity resolution lets Data 360 resolve identity in milliseconds for active web or app users, to personalize experiences instantly.

### 5. Governance: the guardrails

- Auto-tagging and classification covers both structured and unstructured data, using metadata tags.
- Policy-based data access is enforced across all data sources. Policies can be set at the field, object, or record level and apply automatically across Data 360, including Agentforce, analytics, and segmentation.
- Platform encryption adds an extra layer of security for sensitive data.
- Data spaces let admins partition data logically, for example by brand (NTO vs Cumulus), region (North America vs EMEA), or department, so users only see relevant data.

### 6. Why this matters to the customer

- It solves data messiness and removes the need for complex manual data cleaning projects outside Salesforce.
- It creates an actionable system of reference. All interactions link to one ID (a unified individual), so the business knows who the customer is rather than guessing.
- It prevents bad marketing by resolving duplicates, so the same promo email isn't sent three times to one person under different addresses.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Harmonize | Mapping data from different sources to the Customer 360 Data Model so all systems use the same standard fields. |
| Unify | Using identity resolution to combine disparate records into a single unified profile. |
| Identity resolution | The process that links records for the same person into a unified profile using match rules and reconciliation rules. |
| Match rules | Rules that determine how records are linked, using exact, fuzzy, or normalized matching. |
| Reconciliation rules | Rules that decide which value wins in the unified profile when sources conflict: last updated, most frequent, or source priority. |
| Batch data transform | A visual-interface transform that cleans, filters, and manipulates large volumes of data on ingestion, such as historical or nightly loads. |
| Streaming data transform | A continuous transform that reshapes data record by record in real time as it arrives. |
| Data space | A logical partition of data, for example by brand, region, or department, so users see only relevant data. |
| Subject areas | Logical groupings in the Customer 360 Data Model, such as party, engagement, and loyalty. |
| Platform encryption | An extra layer of security for sensitive data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the two problems this stage solves: data inconsistency and identity fragmentation.
- [ ] I can explain the three actions: transform, harmonize, unify.
- [ ] I can give business consequences of unprepared data: data loss, poor identity resolution, no segmentation, polluted analytics.
- [ ] I can contrast batch transforms (bulk, visual editor) with streaming transforms (real time, record by record).
- [ ] I can explain harmonization with the `User_ID` and `E_Address` to Email Address example.
- [ ] I can name the subject areas: party, engagement, and loyalty.
- [ ] I can describe match rules (exact, fuzzy, normalized) and reconciliation rules (last updated, most frequent, source priority).
- [ ] I can describe real-time identity resolution.
- [ ] I can list the governance tools: auto-tagging, policy-based access, platform encryption, and data spaces.
- [ ] I can explain why this stage matters to customers.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary goal of the harmonize process within Data 360?

- [ ] A. To permanently delete data that does not match a specific format
- [x] **B. To map data from different systems to the Customer 360 Data Model** ✅
- [ ] C. To manually copy all external data into Salesforce to replace the original source
- [ ] D. To create marketing segments based on website clicks

**Answer:** B

> [!TIP]
>
> **Why:** Harmonization maps source fields (such as `User_ID` and `E_Address`) to standard objects and fields in the Customer 360 Data Model so every system speaks the same language. It doesn't delete data, replace sources, or build segments.

### Question 2

Which feature uses match and reconciliation rules to stitch disparate records together?

- [ ] A. Data spaces
- [ ] B. Zero-copy
- [x] **C. Identity resolution** ✅
- [ ] D. Semantic search

**Answer:** C

> [!TIP]
>
> **Why:** Identity resolution is configured with match rules (how records link) and reconciliation rules (which value wins), and it produces a unified profile. Data spaces partition data and aren't used to link records.

### Question 3

A source system stores a full address like '123 Main St, San Francisco, CA' in one text field. Which capability best lets you split it into street, city, and state during bulk ingestion?

- [x] **A. Batch data transforms** ✅
- [ ] B. Reconciliation rules
- [ ] C. Data spaces
- [ ] D. Platform encryption

**Answer:** A

> [!TIP]
>
> **Why:** Batch data transforms offer a visual editor to clean and split fields in bulk loads. Reconciliation rules resolve conflicting values, data spaces partition data, and encryption secures it.

### Question 4

Which reconciliation rule options are described in this unit for choosing the winning value in a unified profile?

- [x] **A. Last updated** ✅
- [x] **B. Most frequent** ✅
- [x] **C. Source priority** ✅
- [ ] D. Alphabetical order

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Reconciliation can use last updated (newest wins), most frequent (most common value wins), or source priority (trusted system wins). Alphabetical order isn't an option.

### Question 5

Why can a 'Last Purchase Date' stored as text be a problem?

- [ ] A. It makes the record impossible to ingest
- [x] **B. It prevents time-based segments such as 'bought in the last 30 days'** ✅
- [ ] C. It forces identity resolution to use fuzzy matching
- [ ] D. It automatically encrypts the field

**Answer:** B

> [!TIP]
>
> **Why:** The system can't perform time-based calculations on text fields, so date-based segments can't be built. Transforming the field to a date format fixes this.

### Question 6

The online store labels email as `User_ID` and the POS system labels it `E_Address`. What does harmonization do?

- [ ] A. Merges the two source systems into one
- [x] **B. Maps both fields to the standard Email Address field in the contact point email data model object** ✅
- [ ] C. Deletes one of the fields
- [ ] D. Encrypts both fields

**Answer:** B

> [!TIP]
>
> **Why:** Both source fields are mapped to a single standard field, so marketers just select Email Address when building a segment.

### Question 7

Which statements about streaming data transforms are correct?

- [x] **A. They process data record by record as it arrives** ✅
- [ ] B. They only run on nightly bulk loads
- [x] **C. They support time-sensitive use cases by cleaning data the moment it's captured** ✅
- [ ] D. They require a visual editor to handle large historical files

**Answer:** A, C

> [!TIP]
>
> **Why:** Streaming transforms run continuously in real time. Nightly or historical bulk loads are the use case for batch transforms.

### Question 8

Which matching type helps account for formatting differences in phone numbers and emails?

- [x] **A. Normalized matching** ✅
- [ ] B. Exact matching on Party ID
- [ ] C. Source priority
- [ ] D. Subject area matching

**Answer:** A

> [!TIP]
>
> **Why:** Normalized matching accounts for formatting differences in phone numbers and emails. Exact matching needs identical values, and source priority is a reconciliation option.

### Question 9

Which governance capability lets admins segregate data by brand, region, or department so users see only relevant data?

- [ ] A. Auto-tagging
- [x] **B. Data spaces** ✅
- [ ] C. Fuzzy matching
- [ ] D. Streaming transforms

**Answer:** B

> [!TIP]
>
> **Why:** Data spaces partition data logically, for example NTO vs Cumulus or North America vs EMEA.

### Question 10

What business problem does resolving duplicates help prevent?

- [x] **A. Sending the same promo email three times to one person under different addresses** ✅
- [ ] B. Losing the Snowflake connection
- [ ] C. Exceeding API limits for Agentforce
- [ ] D. Removing the need for the Customer 360 Data Model

**Answer:** A

> [!TIP]
>
> **Why:** Unifying records into one profile prevents duplicate, embarrassing marketing messages to the same person.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | A, C |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Harmonize and Unify Data](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/harmonize-and-unify-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **2️⃣ Connect Data from Anywhere**](../02-connect-data-from-anywhere/README.md) · [↪️ Next **4️⃣ Analyze Data and Drive Action**](../04-analyze-data-and-drive-action/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
