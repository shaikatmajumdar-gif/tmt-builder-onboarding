# Enrich CRM with Unified Data

> [!NOTE]
>
> Section 1 of 4 · Module [Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling) · original page: [Enrich CRM with Unified Data](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling/enrich-crm-with-unified-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to operationalize unified Data 360 data inside Sales Cloud and Service Cloud (CRM). You learn the enrichment types (Copy Field, Related List, Direct-DMO Related List), supported objects and data types, how copy field execution and security work, matching options, architectural and security constraints (limits, overwrite risk, merge issues, currency and Person Account restrictions), and how to embed data on Lightning pages using the Dynamic Related List - Single component and the native Data 360 Profile Related Records, Profile Insights and Profile Engagements components. Note: Data Cloud was rebranded to Data 360 on October 14, 2025, but the UI still shows Data Cloud labels such as Data Cloud Copy Field and Data Cloud Related List.

---
---

[↩️ Back to **Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../README.md) · [↪️ Next **2️⃣ Automate Workflows with Flow Builder**](../02-automate-workflows-with-flow-builder/README.md)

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

### 1. Value of in-platform activation

- Resolving identities and calculating insights is only half the work; you must put unified data in front of sales and service teams in the CRM.
- Example scenario: Contact data lives in CRM while purchase history sits in a third-party ecommerce system. You can calculate an aggregated Lifetime Value from external orders and show both the metric and the underlying sales orders on the CRM Contact record.
- The UI still shows Data Cloud names (for example, Data Cloud Copy Field, Data Cloud Related List) after the rebrand to Data 360.

### 2. Types of enrichments

- Copy field enrichment: physically copies data from Data 360 objects to target CRM objects, for example a calculated lifetime value into a custom number field on Contact.
- Related list enrichment: does not copy data; users view related Data 360 records on a CRM page through unified or individual objects, for example ecommerce purchases from a Sales Order object. Configuring related list metadata requires the Data Cloud Architect permission set (includes View All and Modify All).
- Direct-DMO related list enrichment: shows records from any DMO connected directly to a Salesforce object, with no identity resolution required.
- Both Copy Field and Related List enrichments are supported in the Data 360 home org and in Data Cloud One companion orgs.

### 3. Supported target objects and data types

- Related lists can only be created on Account, Contact, and Lead.
- Copy fields support Account, Asset, Case, Collection Plan, Contact, Contract, Custom Object, Lead, Opportunity, Order, Product, and Quote.
- You manually map source field formats to compatible target CRM fields. Text, DateTime, Email, Phone, URL, Percent, Boolean, and Currency map to the same type.
- Exceptions: Number source maps to Double target; Date source maps to DateOnly target.
- Related list enrichments accept any data format except Array of Floats.

### 4. Copy field execution and security

- Runs via integration is the 'who': an automated integration user (not a human) does the copying, so that user needs CRM object and field permissions to write to the target.
- Executes in system mode is the 'how': the privilege level. Copy Field enrichments ignore Data 360 row-level security, so all designated records are copied.
- Example: a territory row-level policy in Data 360 is ignored during the copy, so Lifetime Value for all customers lands in CRM. You then apply standard CRM security and sharing rules on the target object to govern who sees it.
- This is the key security consideration for Copy Field: govern access with CRM sharing after the copy.

### 5. Copy field enrichment matching

- Enrichments use associations to other objects to match CRM records to Data 360 data; you create a Unified Individual or Unified Account object for these associations.
- Via Primary Key: if the Individual DMO has a field, copy data for individuals matching the Contact object's primary key values.
- Via Unified DMO: with a Unified Individual DMO, use the Unified Link Individual DMO to match the UID to the Contact primary key.
- Via Calculated Insight Object Lookup: if a calculated insight has a relationship on its dimension with an Individual, Account, Unified Individual, or Unified Account DMO, use it to match records with the same primary key as a Contact.

### 6. Related list access and maintenance

- To let users see external data without full Data 360 or unified profile access, configure permission sets to grant Controlled by Parent access on a data space.
- With Controlled by Parent, users can see the related list data if they can view the parent record (for example the Contact); no direct Data 360 access is needed.

### 7. Scale, latency, and limits

- A data graph used as the foundation for enrichments has a hard limit of 10 million data graph profile records enriching the primary object.
- Related list data displays in near real time and by default returns the last 7 days; a longer date range can cause significant latency depending on volume.
- Copy Field uses a batch job: initial load takes hours or days; later incremental syncs are quicker. A full sync can run up to 24 hours and process 60 to 100 million records depending on environment.
- Each Copy Field enrichment consumes exactly one Data Action and one Data Target; monitor license limits.
- The maximum fields per enrichment without performance impact equals the maximum custom fields allowed on that CRM entity.

### 8. Data loss and merge risks

- Mapping a Copy Field to an existing user-edited CRM field overwrites user input and can cause unrecoverable data loss (for example a last name update overwritten by older Data 360 data). Best practice: map to a new dedicated custom field.
- Standard duplicate rules that merge CRM records can break Direct-DMO related list enrichments because they rely on the Salesforce record ID, which may belong to the deleted merged record. Fix: refresh the data stream if using a Salesforce CRM Connector, or update the IDs for an external source.

### 9. Object-specific restrictions

- Currency fields: multi-currency orgs are not supported; a mismatch between org currency and Data 360 currency means records are not copied; if org currency changes while a currency enrichment is active, redo the setup.
- Person Accounts: person account fields that are strictly contact fields (Person prefix or _pc suffix) cannot be used in Copy Field enrichments. Starting Winter '26, Person Account fields can be selected in Direct-DMO Related List enrichments in a Person Account enabled org, using fields from the underlying Account or Contact as matching fields.
- Case object: adding a copy field enrichment means standard auto-assignment and feed tracking aren't supported.
- The unified contact point DMO is the only derived DMO usable in related list enrichments.

### 10. Embedding data in Lightning pages

- Copy Field enrichments just populate CRM fields; use Lightning App Builder to configure UI for Related List enrichments and to embed native Data 360 components on Contact and Lead record pages.
- Best practice for Related List enrichments: the standard Dynamic Related List - Single component, which allows UI-level filters, for example Order Start Date &lt;= today and Sales Order Status = Completed, so reps see only finalized, actionable orders.
- Data 360 Profile Related Records: shows data from a related DMO tied to the unified profile; choose the primary DMO and related DMO and up to 10 fields; Contact record home page only.
- Data 360 Profile Insights: shows measures from a Calculated Insight that has a single dimension only; numeric measures can be graphed and money amounts formatted as currency; Contact and Lead pages.
- Data 360 Profile Engagements: shows recent records from up to five related unified engagement DMOs; default last 7 days, expandable to 30 or 90 days via a filter icon; Contact and Lead pages.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Copy field enrichment | Enrichment that physically copies Data 360 data into fields on a target CRM object, using a batch job. |
| Related list enrichment | Enrichment that displays Data 360 records on a CRM Account, Contact, or Lead page without copying the data. |
| Direct-DMO related list enrichment | Related list showing records from any DMO connected directly to a Salesforce object, with no identity resolution needed. |
| System mode | Privilege level at which Copy Field enrichments run, ignoring Data 360 row-level security so all designated records are copied. |
| Runs via integration | Means an automated integration user, not a human user, performs the copy and needs CRM object and field permissions. |
| Controlled by Parent | Access granted on a data space so users can see related list data if they can view the parent CRM record. |
| Dynamic Related List - Single | Standard Lightning component recommended for surfacing related list enrichments with UI-level filters. |
| Data 360 Profile Insights | Native component showing measures from a single-dimension Calculated Insight on Contact and Lead pages. |
| Data 360 Profile Engagements | Native component showing recent records from up to five unified engagement DMOs; 7 days by default, up to 30 or 90. |
| Data 360 Profile Related Records | Native component showing up to 10 fields from a related DMO; Contact record home page only. |
| Data Cloud Architect permission set | Permission set (View All, Modify All) required to configure related list metadata. |
| Data graph limit | Hard limit of 10 million data graph profile records that can enrich the primary object. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three enrichment types and what each does
- [ ] List target objects for Related Lists vs Copy Fields
- [ ] Recall data type mappings (Number to Double, Date to DateOnly; Array of Floats not allowed in related lists)
- [ ] Explain 'runs via integration' (who) vs 'executes in system mode' (how)
- [ ] Describe the three copy field matching options
- [ ] Explain Controlled by Parent access
- [ ] State key limits: 10 million data graph profiles, 7 day default, 24 hour full sync, 60 to 100 million records, one Data Action and one Data Target per enrichment
- [ ] Explain why to map Copy Field to a new custom field
- [ ] Know merge, currency, Person Account, and Case restrictions
- [ ] Know Dynamic Related List - Single and its filtering use
- [ ] Distinguish Profile Related Records (Contact only, 10 fields), Profile Insights (single dimension), and Profile Engagements (up to five DMOs, 7/30/90 days)

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool provides the best architectural solution for surfacing Data 360 Sales Orders on a CRM Contact record while ensuring users only see orders where the status equals Completed?

- [ ] A. The native Data 360 Profile Engagements app
- [x] **B. The standard Dynamic Related List - Single component** ✅
- [ ] C. A Copy Field enrichment mapping all orders to a single field
- [ ] D. The CDP Highlights Panel component

**Answer:** B

> [!TIP]
>
> **Why:** The standard Dynamic Related List - Single component supports UI-level filtering (such as Sales Order Status equals Completed). Profile Engagements shows engagement DMOs, not filtered orders; a Copy Field cannot sensibly hold many orders; the CDP Highlights Panel is not a component described in this unit.

### Question 2

What is a strict security consideration you must account for when configuring a Copy Field enrichment?

- [x] **A. The data is physically copied via integration, which requires you to apply standard CRM security and sharing rules on the target object to govern access.** ✅
- [ ] B. The enrichment forces all targeted CRM fields to be temporarily masked.
- [ ] C. The enrichment must be configured by a user who possesses the Marketing Cloud Admin permission set.
- [ ] D. The enrichment automatically deletes the CRM data after 30 days.

**Answer:** A

> [!TIP]
>
> **Why:** Copy Field runs via integration in system mode, ignoring Data 360 row-level security, so you must govern access with CRM sharing rules on the target. The other options describe behavior not in the source.

### Question 3

What is a strict architectural constraint when configuring the Data 360 Profile Insights component on a Lightning page?

- [x] **A. It can only display measures from a calculated insight that has a single dimension.** ✅
- [ ] B. It is restricted to displaying a maximum of 10 fields from an engagement DMO.
- [ ] C. It can only be placed on a Data Cloud One companion org, not the home org.
- [ ] D. It forces data to display as a 30-day timeline and cannot be formatted as currency.

**Answer:** A

> [!TIP]
>
> **Why:** Profile Insights only shows measures from a single-dimension calculated insight. The 10 fields limit belongs to Profile Related Records, the timeline to Profile Engagements; currency formatting is supported, and enrichments work in both home and companion orgs.

### Question 4

Which target objects support Related List enrichments?

- [x] **A. Account, Contact, and Lead** ✅
- [ ] B. Opportunity, Case, and Quote
- [ ] C. Any custom object
- [ ] D. Contact only

**Answer:** A

> [!TIP]
>
> **Why:** Related lists can only be created on Account, Contact, and Lead. Copy Fields support a much wider list including Opportunity, Case, Quote, and custom objects.

### Question 5

A Data 360 Number field is being copied to CRM. Which target field type must it map to, and what about a Date field?

- [x] **A. Number to Double; Date to DateOnly** ✅
- [ ] B. Number to Integer; Date to DateTime
- [ ] C. Number to Text; Date to Text
- [ ] D. Number to Double; Date to DateTime

**Answer:** A

> [!TIP]
>
> **Why:** Number maps to Double and Date maps to DateOnly; other listed types (Text, DateTime, Email, etc.) map to the same type.

### Question 6

Why are Data 360 row-level security policies not respected during a Copy Field enrichment?

- [x] **A. The enrichment executes in system mode via an integration user, copying all designated records** ✅
- [ ] B. Row-level security only applies to Related Lists
- [ ] C. The enrichment runs as the logged-in regional manager
- [ ] D. Row-level security is disabled in companion orgs

**Answer:** A

> [!TIP]
>
> **Why:** Execution in system mode means all designated records are copied regardless of Data 360 row-level security; CRM sharing then controls access.

### Question 7

What is the best practice to avoid unrecoverable data loss with Copy Field enrichments?

- [x] **A. Map the enrichment to a new, dedicated custom field** ✅
- [ ] B. Map to existing fields where users edit data so they stay current
- [ ] C. Increase the date range to 90 days
- [ ] D. Enable multi-currency

**Answer:** A

> [!TIP]
>
> **Why:** Mapping to an existing user-edited field lets the sync overwrite user entries (possibly with older data). A dedicated custom field prevents this.

### Question 8

Which statements about Related List enrichment behavior are true? (Select all that apply.)

- [x] **A. Data displays in near real time** ✅
- [x] **B. By default, data from the last 7 days is returned** ✅
- [x] **C. Specifying a range beyond 7 days can cause significant latency** ✅
- [ ] D. Data is copied in a nightly batch with a 24-hour max job

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Related lists are near real time, default to 7 days, and longer ranges add latency. The batch job with a 24-hour full sync describes Copy Field enrichments.

### Question 9

Which are valid limits or constraints for Copy Field enrichments? (Select all that apply.)

- [x] **A. Each enrichment consumes one Data Action and one Data Target** ✅
- [x] **B. Multi-currency orgs are not supported for currency fields** ✅
- [x] **C. Person account fields with a Person prefix or _pc suffix can't be used** ✅
- [ ] D. They fully support auto-assignment and feed tracking on Case

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are stated constraints. For Case, standard auto-assignment and feed tracking aren't supported.

### Question 10

How can users see enriched related list data without full Data 360 access?

- [x] **A. Grant Controlled by Parent access on a data space via permission sets** ✅
- [ ] B. Assign the Data Cloud Architect permission set to all users
- [ ] C. Copy the data into Contact fields
- [ ] D. Give them View All on all data graphs

**Answer:** A

> [!TIP]
>
> **Why:** With Controlled by Parent, users who can view the parent record (e.g., Contact) can see the related list data. The Architect permission set is for configuring metadata.

### Question 11

Which Data 360 component can be placed only on the Contact record home page and displays up to 10 fields from a related DMO?

- [x] **A. Data 360 Profile Related Records** ✅
- [ ] B. Data 360 Profile Insights
- [ ] C. Data 360 Profile Engagements
- [ ] D. Dynamic Related List - Single

**Answer:** A

> [!TIP]
>
> **Why:** Profile Related Records is Contact-only with up to 10 fields. Insights and Engagements work on both Contact and Lead pages.

### Question 12

What is true of the Data 360 Profile Engagements component?

- [x] **A. Shows up to five engagement DMOs, last 7 days by default, expandable to 30 or 90** ✅
- [ ] B. Shows up to 10 engagement DMOs for 30 days only
- [ ] C. Is Lead-only
- [ ] D. Displays only calculated insight measures

**Answer:** A

> [!TIP]
>
> **Why:** Profile Engagements supports up to five unified engagement DMOs, defaulting to 7 days with a filter to 30 or 90 days, on Contact and Lead pages.

### Question 13

A Direct-DMO related list stops showing data after duplicate rules merged Contacts. What is the cause and fix?

- [x] **A. It relies on the Salesforce record ID of the deleted record; refresh the data stream (CRM Connector) or update IDs (external source)** ✅
- [ ] B. The 10 million profile limit was exceeded; delete profiles
- [ ] C. Currency mismatch; redo setup
- [ ] D. The integration user lost permissions; reassign the permission set

**Answer:** A

> [!TIP]
>
> **Why:** The enrichment references the Salesforce record ID; merging deletes one record so the ID becomes invalid. Refresh the stream or update IDs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A, B, C |
| 10 | A |
| 11 | A |
| 12 | A |
| 13 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enrich CRM with Unified Data](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling/enrich-crm-with-unified-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../README.md) · [↪️ Next **2️⃣ Automate Workflows with Flow Builder**](../02-automate-workflows-with-flow-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
