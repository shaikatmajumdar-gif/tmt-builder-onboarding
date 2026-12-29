# Protect Sensitive Information with Dynamic Data Masking

> [!NOTE]
>
> Section 4 of 4 · Module [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security) · original page: [Protect Sensitive Information with Dynamic Data Masking](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/protect-sensitive-information-with-dynamic-data-masking)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how dynamic data masking in Data 360 protects PII, financial records and medical data. Object-level and field-level security decide whether a user can see a field. Dynamic data masking decides how the user sees it. Masking happens at query time and doesn't change the underlying data. The unit covers three masking methods (redaction, nullification, and datetime and numeric rounding) and how masking extends to unstructured data such as PDFs. It also gives the main architectural best practice: don't mask key fields used in joins and queries. Dynamic Masking and AI-Assisted Tagging are premium features that need the Data Masking add-on license.

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **3️⃣ Implement Data Tagging and Classification**](../03-implement-data-tagging-and-classification/README.md)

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

### 1. Why dynamic masking matters

- Customers often object to exposing PII, financial records or medical data. Dynamic data masking helps answer those objections.
- Object-level security and field-level security policies control IF a user can see a field. Dynamic data masking controls HOW they see it.
- Masking conceals sensitive data at query time. It doesn't alter the underlying data's usability or accuracy in the database.
- Authorized users, such as data scientists, can see the raw data. Restricted users, such as service agents, see the same data fully or partially obscured.
- It lets enterprises share a Data 360 instance with broader teams without the risk of PII exposure.
- Dynamic Masking and AI-Assisted Tagging are premium features. They require the Data Masking add-on license.

### 2. Masking methods

- Redaction replaces the data with X to completely hide the original content. Examples are masking a phone number or the first characters of an email.
- Nullification replaces the actual value with NULL, so the value is invisible to the user.
- Datetime and numeric rounding reduces the precision of values but keeps the data generally useful. For example, it shows only the year 2022 instead of 11/15/2022.
- Choose the method that matches the customer's compliance requirements. Use rounding when users need trends but not exact values.

### 3. Unstructured data

- Masking policies also extend to unstructured data.
- If a customer ingests a 50-page PDF, Data 360 automatically tags PII, such as email addresses, within the text.
- Data 360 fully redacts those values in the resulting search index queries.

### 4. Architectural best practices and constraints

- Balance security with system usability when you design a masked architecture.
- Avoid masking key fields used in joins and queries, such as primary keys and foreign keys.
- If a key is masked, row-level security (RLS) policies that rely on joining those values fail and return no results.
- Masked keys also break relationships, so related lists show no data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dynamic data masking | Concealing sensitive data at query time, fully or partially, without changing the underlying stored data. |
| Redaction | A masking method that replaces data with X to completely hide the original content. |
| Nullification | A masking method that replaces the actual value with NULL. |
| Datetime and numeric rounding | A masking method that reduces the precision of values, such as showing only the year instead of the full date. |
| AI-Assisted Tagging | A premium feature that tags PII. It requires the Data Masking add-on license. |
| Data Masking add-on license | The license required for Dynamic Masking and AI-Assisted Tagging. |
| Row-level security (RLS) | Policies that restrict which rows a user can see. They can rely on joins over key values, so masking those keys breaks them. |
| Key field | A primary key or foreign key used in joins and queries. Don't mask these. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that field-level security controls if a user sees a field and masking controls how.
- [ ] I know masking occurs at query time and doesn't alter stored data.
- [ ] I can describe redaction (X), nullification (NULL) and datetime/numeric rounding.
- [ ] I know masking extends to unstructured data such as PDFs, with PII redacted in search index queries.
- [ ] I know not to mask primary or foreign keys used in joins, and I know why (RLS fails and related lists are empty).
- [ ] I remember that Dynamic Masking and AI-Assisted Tagging need the Data Masking add-on license.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A business analyst needs to analyze seasonal purchasing trends without seeing the customer’s exact purchase date. Which masking method should you recommend?

- [ ] A. Redaction
- [ ] B. Nullification
- [ ] C. AI-Assisted Tagging
- [x] **D. Datetime Rounding** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Datetime rounding reduces precision, for example showing only the year or month. The data stays useful for trend analysis. Redaction and nullification remove the value entirely. AI-Assisted Tagging identifies PII and isn't a masking method.

### Question 2

What is an architectural best practice to follow when you implement dynamic data masking in Data 360?

- [ ] A. Mask all Boolean fields to default them to TRUE.
- [x] **B. Avoid masking key fields used in joins and queries to prevent breaking relationships and returning zero results.** ✅
- [ ] C. Physically alter the raw source data before you apply a masking policy.
- [ ] D. Apply masking policies exclusively to the default data space.

**Answer:** B

> [!TIP]
>
> **Why:** Masking primary or foreign keys breaks joins, makes RLS policies return no results, and empties related lists. Masking happens at query time, so the raw data isn't physically altered. The other options aren't recommended practices.

### Question 3

Which statement best describes the difference between field-level security and dynamic data masking?

- [x] **A. Field-level security controls whether a user can see a field. Dynamic masking controls how they see it.** ✅
- [ ] B. Field-level security obscures values. Dynamic masking hides the field entirely.
- [ ] C. They are the same feature.
- [ ] D. Dynamic masking permanently changes stored data. Field-level security doesn't.

**Answer:** A

> [!TIP]
>
> **Why:** Security policies decide if a field is visible. Masking decides how the data appears, for example fully or partially obscured. Masking doesn't alter stored data.

### Question 4

Which masking method replaces a value with NULL?

- [ ] A. Redaction
- [x] **B. Nullification** ✅
- [ ] C. Rounding
- [ ] D. Tagging

**Answer:** B

> [!TIP]
>
> **Why:** Nullification replaces the actual value with NULL. Redaction replaces it with X.

### Question 5

Which masking method replaces data with X to completely hide the original content?

- [ ] A. Nullification
- [ ] B. Datetime rounding
- [x] **C. Redaction** ✅
- [ ] D. Numeric rounding

**Answer:** C

> [!TIP]
>
> **Why:** Redaction uses X characters, for example on a phone number or the first characters of an email.

### Question 6

What happens if you apply a masking policy to a primary or foreign key?

- [x] **A. RLS policies that join on those values return no results.** ✅
- [x] **B. Related lists show no data.** ✅
- [ ] C. Nothing changes, because masking is cosmetic.
- [ ] D. The underlying data is deleted.

**Answer:** A, B

> [!TIP]
>
> **Why:** Masked keys break joins, so RLS policies fail and return nothing. They also break relationships, so related lists are empty. The underlying data isn't altered or deleted.

### Question 7

What is required to use Dynamic Masking and AI-Assisted Tagging?

- [x] **A. The Data Masking add-on license** ✅
- [ ] B. No license; they are standard
- [ ] C. Only a field-level security policy
- [ ] D. A separate Data 360 org

**Answer:** A

> [!TIP]
>
> **Why:** Both are premium features that require the Data Masking add-on license.

### Question 8

A customer ingests a 50-page PDF containing email addresses. How does Data 360 handle them with masking?

- [ ] A. It ignores unstructured data.
- [x] **B. It automatically tags PII in the text and fully redacts those values in search index queries.** ✅
- [ ] C. It deletes the PDF.
- [ ] D. It rounds the email addresses.

**Answer:** B

> [!TIP]
>
> **Why:** Masking policies extend to unstructured data. PII is tagged automatically and fully redacted in search index query results.

### Question 9

Which are true of dynamic data masking?

- [x] **A. It happens at query time.** ✅
- [x] **B. It lets authorized users such as data scientists see raw data.** ✅
- [x] **C. It lets restricted users such as service agents see obscured data.** ✅
- [ ] D. It reduces the accuracy of the stored data.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Masking is applied at query time based on the user. It doesn't alter the underlying data's usability or accuracy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A, B |
| 7 | A |
| 8 | B |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Protect Sensitive Information with Dynamic Data Masking](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/protect-sensitive-information-with-dynamic-data-masking)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **3️⃣ Implement Data Tagging and Classification**](../03-implement-data-tagging-and-classification/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
