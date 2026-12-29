# Unify Your Data

> [!NOTE]
>
> Section 3 of 5 · Project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · original page: [Unify Your Data](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/unify-your-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through unifying data in Data 360 (Data Cloud) using identity resolution. You map a missing required field (Home Phone to Formatted E164 Phone Number on the Contact Point Phone entity), create an identity resolution ruleset named Individual Match on the Individual object, configure two match rules, fix a reconciliation rule warning for Individual Id using Source Priority, run the ruleset, and then click Verify step to earn 100 points. You complete the work in a new custom Data Cloud Playground, which expires, so finish while it is active.

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **2️⃣ Create Fields and Map Your Data**](../02-create-fields-and-map-your-data/README.md) · [↪️ Next **4️⃣ Create an Insight**](../04-create-an-insight/README.md)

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

### 1. Why identity resolution matters

- Identity resolution turns bits of data into a unified profile. First you define the rules Data 360 uses to decide which records match and which data goes into a customer's unified profile.
- When you set up a ruleset, you decide how data is matched and reconciled. You can prioritize high consolidation rates or take a more conservative approach.
- Unified link objects act as a bridge between source data and unified profile data. They let you trace each piece of a unified profile back to its original source.
- Learning objectives: create an identity resolution ruleset and validate the output data.

### 2. Map required fields

- On the Data Mapping screen, a warning icon shows that a required field for identity resolution is missing.
- Go to Data Streams and select the Contact_Home data stream. Under Data Mapping, click Review.
- Map Home Phone from the Contact_Home DLO to Formatted E164 Phone Number under the Contact Point Phone entity. Then click Save & Close.

### 3. Create the ruleset

- Go to Data Cloud, then Connect & Unify, then Identity Resolution, and click New.
- Select Create New Ruleset and click Next. Keep the default Data Space. Choose Individual as the Primary Data Model Object, which is also preselected in the next field.
- Leave the Ruleset Id blank, because only one ruleset runs in this practice org. Click Next.
- Name the ruleset Individual Match.
- To reduce costs by limiting jobs, make sure Run jobs automatically is disabled. Also disable the Use case sensitive matching to link Individual ID and Fully Qualified Key option. Then click Save.
- Running the ruleset creates unified individual profiles, the Unified Individual object, unified link objects, and unified contact point objects.

### 4. Configure match rules

- In the Ruleset Properties panel under Match Rules, click Configure. Read the instructions and click Next.
- Rule 1: click Configure and select Fuzzy Name and Normalized Address. Change the Match Method for City from Exact to Fuzzy - Medium Precision, because cities can be misspelled. Click Next.
- Rule 2: click Add Match Rule and select Fuzzy Name and Normalized Phone and Normalized Email. Remove Last Name with the trashcan icon to find more matches. Click Next, then Save.
- Fuzzy matching tolerates variation, such as misspellings. Normalized matching standardizes formats before comparing.

### 5. Reconciliation rules

- Reconciliation rules decide which matched record supplies the value for a single-value field, such as First Name, in the unified profile.
- Example: Liz, Elizabeth, and Eliza Berkeley share the email eberkeley@example.com and match through Fuzzy Name and Normalized Email. They become one unified profile, and the reconciliation rule picks which first name to use.
- Source data is not altered. The unified link object still links the profile to all three first names.
- Reconciliation can be based on frequency of a value, recency (Most Recent), or the source object. Source priority can help standardize IDs.
- If fields have similar data, such as an ID, you get a warning to choose which source to use.

### 6. Update reconciliation rules and run

- Open the Warnings tab and click Individual.Individual Id. Select the checkbox next to Individual ID and click Update Selected, or click the field link.
- Disable the Default Reconciliation Rule and set the Field Reconciliation Rule to Source Priority.
- Use the arrows so Contact_Home has first priority, followed by Lead_Home. Click Save, then click Run Ruleset.
- Click Verify step to earn 100 points. It only checks that the rule was set up correctly, so you don't have to wait for identity resolution to finish running.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Identity resolution | The process that uses match and reconciliation rules to combine source records into unified profiles. |
| Ruleset | A set of match rules and reconciliation rules that controls how records are matched and unified. This unit's ruleset is named Individual Match. |
| Match rule | A rule that determines which records are considered the same person, for example Fuzzy Name and Normalized Address. |
| Reconciliation rule | A rule that determines which matched record supplies the value for a single-value field in the unified profile. Options include Most Recent, frequency, and Source Priority. |
| Unified link object | An object that bridges source data and unified profile data so each value can be traced to its source. |
| Source Priority | A reconciliation method that ranks source objects. In this unit, Contact_Home comes first and Lead_Home second. |
| Fuzzy match | A match method that tolerates variations such as misspellings, for example Fuzzy - Medium Precision for City. |
| Contact Point Phone | The data model entity that holds phone numbers. Home Phone is mapped to its Formatted E164 Phone Number field. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Map Home Phone from Contact_Home to Formatted E164 Phone Number on Contact Point Phone.
- [ ] Create the Individual Match ruleset on the Individual object with the Ruleset Id blank.
- [ ] Disable Run jobs automatically and case sensitive matching.
- [ ] Rule 1: Fuzzy Name and Normalized Address, with City set to Fuzzy - Medium Precision.
- [ ] Rule 2: Fuzzy Name and Normalized Phone and Normalized Email, with Last Name removed.
- [ ] Set Individual Id reconciliation to Source Priority: Contact_Home first, then Lead_Home.
- [ ] Click Run Ruleset, then Verify step for 100 points.
- [ ] Understand that unified link objects keep source traceability.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Contact_Home DLO field must you map to fix the required-field warning, and where does it map?

- [x] **A. Home Phone to Formatted E164 Phone Number on Contact Point Phone** ✅
- [ ] B. Email to Email Address on Contact Point Email
- [ ] C. Home Phone to Individual Id on Individual
- [ ] D. Last Name to Formatted E164 Phone Number

**Answer:** A

> [!TIP]
>
> **Why:** The unit maps Home Phone from Contact_Home to Formatted E164 Phone Number under the Contact Point Phone entity. The other options map the wrong fields.

### Question 2

Which Primary Data Model Object do you choose for the Individual Match ruleset?

- [ ] A. Account
- [x] **B. Individual** ✅
- [ ] C. Lead
- [ ] D. Contact Point Email

**Answer:** B

> [!TIP]
>
> **Why:** The ruleset matches source records from the Individual object, which is chosen as the Primary Data Model Object.

### Question 3

Why is Run jobs automatically disabled in this unit?

- [ ] A. It is not supported in Data 360
- [x] **B. To reduce costs by limiting jobs** ✅
- [ ] C. It would delete the source data
- [ ] D. It is required to verify the step

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to disable it to reduce costs by limiting jobs.

### Question 4

Why do you change the City match method to Fuzzy - Medium Precision?

- [x] **A. Cities can be misspelled** ✅
- [ ] B. Cities are always blank
- [ ] C. Exact matching is not available
- [ ] D. It is required for phone matching

**Answer:** A

> [!TIP]
>
> **Why:** Because some cities can be misspelled, fuzzy matching finds more matches than exact matching.

### Question 5

What change do you make to the second match rule (Fuzzy Name and Normalized Phone and Normalized Email)?

- [x] **A. Remove Last Name** ✅
- [ ] B. Remove Email
- [ ] C. Change Phone to exact
- [ ] D. Add Address

**Answer:** A

> [!TIP]
>
> **Why:** You remove Last Name with the trashcan icon to customize the rule and find more matches.

### Question 6

What does a reconciliation rule decide?

- [ ] A. Which source records are deleted
- [x] **B. Which matched record's value is used for a single-value field in the unified profile** ✅
- [ ] C. Which data stream refreshes first
- [ ] D. Which users can see the profile

**Answer:** B

> [!TIP]
>
> **Why:** Reconciliation rules pick which matched record contributes the value, such as which first name to use. Source data is not changed.

### Question 7

How do you configure the Individual.Individual Id reconciliation rule?

- [ ] A. Default rule, Most Recent
- [x] **B. Source Priority with the default rule disabled, Contact_Home first, then Lead_Home** ✅
- [ ] C. Source Priority with Lead_Home first
- [ ] D. Frequency with the default rule enabled

**Answer:** B

> [!TIP]
>
> **Why:** You disable the Default Reconciliation Rule, set Source Priority, and order Contact_Home first, then Lead_Home.

### Question 8

Which are created when the ruleset runs? (Select all that apply.)

- [x] **A. Unified Individual object** ✅
- [x] **B. Unified link objects** ✅
- [x] **C. Unified contact point objects** ✅
- [ ] D. A new Salesforce org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Running the ruleset creates unified individual profiles, the Unified Individual object, unified link objects, and unified contact point objects. It does not create an org.

### Question 9

What is the purpose of unified link objects?

- [x] **A. They bridge source data and unified profiles so each value can be traced to its source** ✅
- [ ] B. They store ruleset names
- [ ] C. They replace data streams
- [ ] D. They send data to external systems

**Answer:** A

> [!TIP]
>
> **Why:** Unified link objects let you trace each piece of a unified profile back to its original source.

### Question 10

Do you need to wait for identity resolution to finish before clicking Verify step?

- [ ] A. Yes, it must finish first
- [x] **B. No, the check only confirms the rule was set up correctly** ✅
- [ ] C. Yes, but only for fuzzy rules
- [ ] D. No, because the ruleset is never run

**Answer:** B

> [!TIP]
>
> **Why:** The unit says you don't have to wait for identity resolution to run your ruleset before you check your work.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A, B, C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Unify Your Data](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/unify-your-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **2️⃣ Create Fields and Map Your Data**](../02-create-fields-and-map-your-data/README.md) · [↪️ Next **4️⃣ Create an Insight**](../04-create-an-insight/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
