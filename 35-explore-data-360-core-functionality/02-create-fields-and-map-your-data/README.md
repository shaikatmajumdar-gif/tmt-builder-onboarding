# Create Fields and Map Your Data

> [!NOTE]
>
> Section 2 of 5 · Project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · original page: [Create Fields and Map Your Data](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-fields-and-map-your-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in a Data Cloud Playground (Data 360). You create a formula field named `Is US Based` on the `Lead_Home` data stream, add a matching custom field to the Lead data model object (DMO), and map fields to the Customer 360 Data Model. You map `Phone` to `Formatted E164 Phone Number` because unification requires it. You also map the Case and Case History data streams (`Case_Home` and `CaseHistory2_Home`) to the Case and Case Update DMOs. The unit ends with a Verify Step check that earns 100 points. It takes about 15 minutes.

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **1️⃣ Create Data Streams**](../01-create-data-streams/README.md) · [↪️ Next **3️⃣ Unify Your Data**](../03-unify-your-data/README.md)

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

### 1. Learning objectives and context

- You create a formula field, add a custom field to a DMO, and map fields to the Customer 360 Data Model.
- The badge needs a new custom Data Cloud Playground. The org has limited time. If it expires before you finish, you lose your work and must start over.
- Formula fields are optional extra fields. You can create them while creating a data stream or afterwards. They help you standardize data formatting, update unique identifiers, or add flags for data that meets criteria.

### 2. Create a formula field

- Open the Data Stream tab and click the `Lead_Home` data stream. Choose New Formula Field from the options at the top. It may be in a drop-down.
- Set Field Label to `Is US Based` and confirm the Field API Name is `Is_US_Based`.
- Set Formula Return Type to Text.
- The formula checks the `Country` field of the Lead data lake object (DLO). It returns "TRUE" if the uppercased value is "USA" or "UNITED STATES", and "FALSE" otherwise.
- Test the formula in the Tested Value panel. Entering Japan and clicking Test gives FALSE. Entering USA gives TRUE. Click Save once both tests pass.

### 3. Harmonize and map: custom field

- DLO fields must be mapped to DMOs in the Customer 360 Data Model, the Data 360 standard canonical data model. In the app, DMOs appear as Data Model entities.
- Starter data bundles prepopulate many mappings. Custom fields and some fields required for unification must be mapped manually.
- On the `Lead_Home` data stream page, click Review in the Data Mapping section. DLOs are on one side and Data Model entities are on the other, and both are searchable.
- Under the Lead section of Data Model entities, open the Unmapped dropdown and click Add New Field. Name it `Is US Based`, choose Text as the Data Type, and leave Enable Value Suggestion unchecked. Click Save.
- Select `Is US Based` under `Lead_Home` on the left and `Is US Based` under Lead on the right. A line connects them. Click Save.

### 4. Map phone for unification

- Select `Phone` under `Lead_Home`. Then find Formatted E164 Phone Number under Contact Point Phone in the DMOs.
- If no line connects them, select Formatted E164 Phone Number to draw it. Then click Save & Close.
- This mapping is required for unification.

### 5. Map Case and Case History

- Case was not added with a bundle, so it has no mappings. On `Case_Home`, click Start in the Data Mapping section. Click Select Objects, search for Case, and click + on the Case standard object. The + should turn green. Click Done. Several fields are mapped automatically.
- Manually map Status to Case Status, Account Id to Account, and Contact Id to Individual. Then click Save & Close. These support identity resolution rulesets and segmentation.
- On `CaseHistory2_Home`, click Start and then Select Objects. Search for Case Update, click + on it, and click Done.
- Map Case History2 ID to Case Update Id (Primary Key), Case ID to Case, Owner ID to Related Owner, Last Modified By ID to Last Modified By, and Previous Update to Previous Update Date. Then click Save & Close.

### 6. Verify your work

- Click Verify Step. The check confirms that you created a custom DMO field mapped to the new formula field. It also confirms that the Case and Case History mappings exist.
- The challenge is worth 100 points.
- Resources: Salesforce Help articles on Data Mapping and Supported Library Functions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Formula field | An optional field generated in a data stream, during or after creation. It standardizes formatting, updates identifiers, or flags data that meets criteria. |
| Data lake object (DLO) | The storage object that holds ingested data stream data in Data 360, such as the Lead DLO. |
| Data model object (DMO) | An object in the Customer 360 Data Model that organizes Data 360 data. It appears as a Data Model entity in the app. |
| Customer 360 Data Model | The Data 360 standard canonical data model. |
| Starter data bundle | A bundle that creates data streams with many mappings prepopulated. |
| Formatted E164 Phone Number | A field on the Contact Point Phone DMO. The Lead `Phone` field must be mapped to it for unification. |
| Enable Value Suggestion | A checkbox when adding a DMO field. The project keeps it unchecked. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Is US Based formula

```
IF(UPPER(sourceField['Country']) == "USA" || UPPER(sourceField['Country']) == "UNITED STATES", "TRUE" , "FALSE")
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the `Is US Based` formula field (Text) on `Lead_Home` and test it with Japan and USA.
- [ ] Add the custom Lead DMO field `Is US Based` (Text) and map it.
- [ ] Map `Phone` to Formatted E164 Phone Number.
- [ ] Add the Case DMO to `Case_Home` and map Status, Account Id and Contact Id.
- [ ] Add the Case Update DMO to `CaseHistory2_Home` and map the five listed fields.
- [ ] Click Verify Step.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What Formula Return Type do you choose for the Is US Based formula field?

- [ ] A. Boolean
- [x] **B. Text** ✅
- [ ] C. Number
- [ ] D. Date

**Answer:** B

> [!TIP]
>
> **Why:** The formula returns the strings "TRUE" or "FALSE", so the return type is Text.

### Question 2

Which source field does the Is US Based formula evaluate?

- [ ] A. Phone
- [ ] B. Status
- [x] **C. Country** ✅
- [ ] D. Account Id

**Answer:** C

> [!TIP]
>
> **Why:** The formula uses `sourceField['Country']` from the Lead DLO.

### Question 3

What output do you expect when you test the formula with the value Japan?

- [ ] A. TRUE
- [x] **B. FALSE** ✅
- [ ] C. An error
- [ ] D. Null

**Answer:** B

> [!TIP]
>
> **Why:** Japan is neither "USA" nor "UNITED STATES", so the IF returns "FALSE". USA returns TRUE.

### Question 4

Why must the Is US Based field be mapped manually?

- [ ] A. Starter bundles never map anything
- [x] **B. It is a custom field not covered by prepopulated mappings** ✅
- [ ] C. DMOs cannot be mapped automatically
- [ ] D. It is a primary key

**Answer:** B

> [!TIP]
>
> **Why:** Bundles prepopulate many mappings, but custom fields and some fields required for unification must be mapped manually.

### Question 5

Which field must the Lead Phone field be mapped to, as required for unification?

- [x] **A. Formatted E164 Phone Number** ✅
- [ ] B. Case Status
- [ ] C. Individual
- [ ] D. Previous Update Date

**Answer:** A

> [!TIP]
>
> **Why:** Phone maps to Formatted E164 Phone Number under Contact Point Phone.

### Question 6

Which are correct manual mappings for Case_Home? Select all that apply.

- [x] **A. Status to Case Status** ✅
- [x] **B. Account Id to Account** ✅
- [x] **C. Contact Id to Individual** ✅
- [ ] D. Contact Id to Case Update Id

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the mappings listed in the project. Case Update Id belongs to the Case Update DMO, not Case.

### Question 7

Which DMO do you add for the CaseHistory2_Home data stream?

- [ ] A. Case
- [x] **B. Case Update** ✅
- [ ] C. Lead
- [ ] D. Individual

**Answer:** B

> [!TIP]
>
> **Why:** Case History is mapped to the Case Update standard object.

### Question 8

In the Case Update mapping, which DLO field maps to the primary key Case Update Id?

- [ ] A. Case ID
- [ ] B. Owner ID
- [x] **C. Case History2 ID** ✅
- [ ] D. Previous Update

**Answer:** C

> [!TIP]
>
> **Why:** Case History2 ID maps to Case Update Id (Primary Key). Case ID maps to Case, and Previous Update maps to Previous Update Date.

### Question 9

When adding the new DMO field Is US Based, what do you do with Enable Value Suggestion?

- [ ] A. Check it
- [x] **B. Leave it unchecked** ✅
- [ ] C. Check it only for text fields
- [ ] D. Delete it

**Answer:** B

> [!TIP]
>
> **Why:** The project says to keep the Enable Value Suggestion box unchecked.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | A, B, C |
| 7 | B |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Fields and Map Your Data](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-fields-and-map-your-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **1️⃣ Create Data Streams**](../01-create-data-streams/README.md) · [↪️ Next **3️⃣ Unify Your Data**](../03-unify-your-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
