# MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide

> [!NOTE]
>
> Link · original page: [MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide](https://docs.google.com/document/d/1HpLNi2EJyjt1aL4n2Z19WySdEDIApGluT6_2umPA58Y)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is the hands-on lab "Data 360 Operational Excellence with Zero Copy and Transforms". It follows Global Gadget Corp (GGC), which already has unified profiles, segments and calculated insights in Data 360. GGC has two remaining problems. The first is that raw data ingestion is slow and costly because of redundant copies, latency and moving huge datasets. The second is that messy source data (misspelled names, inconsistent IDs, non-standard attributes) hurts unification and insights. You prepare a Clean Demo Org (CDO) and remove the Simple Start data streams. Then you work through four builds. Build 1 sets up a Google BigQuery sandbox through Embark, with a service account and an orders table. Build 2 creates a BigQuery connector, a CRM Contact ingest stream, a Zero Copy Orders stream and an empty custom DLO. Build 3 is a Batch Data Transform that builds a join key, joins, aggregates, calculates Loyalty Points and writes to the custom DLO. Build 4 uses a Data Share to push the result back out to BigQuery with zero copy. Build 4 is temporarily blocked because of a BigQuery Omni region incompatibility after the Hyperforce migration. The pattern to remember is Connect, Clean/Join, Calculate, Share Out. Zero Copy addresses ingestion cost and latency. Transforms address data quality before unification.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣6️⃣ Unstructured Data in Data 360**](../36-unstructured-data-in-data-360/README.md) · [↪️ Next **3️⃣8️⃣ Advanced Agentic Workflow Architecture**](../38-advanced-agentic-workflow-architecture/README.md)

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

### 1. Scenario and the two problems

- Global Gadget Corp (GGC) already has Data 360 with unified profiles, segments, activation and calculated insights.
- Problem 1 is inefficient and costly raw data ingestion. It involves latency, redundant data copies and the complexity of moving massive datasets (for example large ERP transaction data and web analytics streams). The lever for this problem is Zero Copy.
- Problem 2 is pre-unification data quality: misspelled names, inconsistent product IDs across legacy systems and non-standardized event attributes. These cause poor matches in unification and imprecise calculated insights. The lever for this problem is Transforms, which clean and prepare data before it reaches unification.
- The lab aims to build the judgment to diagnose which problem you are looking at (ingestion cost or data quality) and pick the right lever.

### 2. Pre-work: CDO and provisioning

- Five pre-work tasks: request a new Clean Demo Org (CDO), provision Data 360 (about 30 minutes of waiting), modify existing Contacts, delete the initial mappings and data streams, and check Embark access.
- Request the CDO from Okta, then the Solutions Workspace tile, then Demos. Find The Clean Demo Org (CDO) and select Spin Up. Tick 'This demo org is not related to a current opportunity', pick a nearby available region, and click Create Demo. Reset the password on the Demo Details screen and note the username.
- Finish the email address change through the link in the QA_SUPPORT email. The login screen may be in a non-English language, which has no impact on the workshop.
- Provision Data 360 by logging in, skipping the demo org setup prompt, then going to Setup, Data Cloud Setup, and Get Started. Continue with the Contact edits while you wait.

### 3. Pre-work: Contact Loyalty Tier field

- Create a custom Text field on Contact (Object Manager, Contact, Fields and Relationships, New). Use Field Label `Loyalty Tier` and Length 18, and leave everything else at the defaults.
- Set the Loyalty Tier values as follows. Marc Benioff, Edward Stamos and Jon Amos are Platinum. Howard Jones is Gold. Leanne Tomlin and Carole White are Silver. Geoff Minor is left blank.
- Use the All Contacts list view and add Loyalty Tier to the visible fields through List View Controls, Select Fields to Display.

### 4. Pre-work: Delete Simple Start streams and mappings

- Data 360 now comes with initial data streams and mappings called Simple Start. It does not appear in the UI as a feature you can turn on or off. You must wait until provisioning completes before removing it.
- Open the Data Cloud app, then Data Streams, and switch the list view to All Data Streams. You will see `Account_Home` and `Contact_Home`.
- For `Account_Home`, open Data Mapping, Review, and remove the mappings with Remove Mappings, then Delete Object. The entities are Account, Contact Point Address, Contact Point Phone, Financial Customer and Party. When it shows 'No objects selected', close it and use Delete Data Stream from the Quick Actions menu.
- For `Contact_Home`, remove the mappings for Account Contact, Contact Point Email and Individual in the same way, then delete the data stream.
- Afterwards `Account_Home` and `Contact_Home` must be gone. `CurrencyType_Home` remains, and that is fine.
- Check Embark access by searching for 'embark' in the Okta dashboard. Embark lets Salesforce employees use public cloud services securely for exploration, proof of concept and development.

### 5. Build 1: BigQuery sandbox and service account

- Provision a Google Sandbox through Embark with Intended Use: Training, Google Sandbox. An existing BigQuery sandbox can be used instead.
- Create a service account named `big-query-service-account`, with the default ID and the description 'For accessing BigQuery from Data 360'. Generate and download a JSON key, which you need in Build 2.
- Grant four roles so Data 360 can view metadata, read data and run jobs: BigQuery Metadata Viewer, BigQuery Job User, BigQuery Data Viewer and BigQuery Read Session User.
- Download the orders CSV and create a table from Upload (file format CSV, default project). Create a new dataset and give the dataset and table recognizable names such as `orders`. Preview the data to confirm it loaded.
- Keep the browser tab open. The checkpoint is a BigQuery sandbox with a previewable orders table and a downloaded key file.

### 6. Build 2: Connector and Zero Copy

- In Data Cloud Setup, create a new Other Connector of type Google BigQuery. Use Connection Name `Google BQ connection` and Connection API Name `Google_BQ_connection`.
- You need three values from BigQuery: the service account email (IAM & Admin, Service accounts), the private key (the JSON file, entered in the SSH Private Key field) and the Project ID.
- Leave Use Unload at the default (Inactive) and leave Enable Large Result Set NOT selected. Test the connection before saving.
- Create a CRM Contact data stream, ingested in batch and categorized as Profile. Select only the fields you need (name, contact info, dates and the custom Loyalty Tier field), and confirm Loyalty Tier is included. Defaults are fine for the DLO label, DLO API name, data stream name and primary key. Processing takes about 10 minutes.
- Create a Zero Copy data stream from the BigQuery connection for the orders object. Use Object Name `Orders`, the default API name, Category Engagement, Event Time Field `order_date` and Primary Key `order_id`. Leave acceleration off.
- Category Engagement is used because order data is transactional/engagement data, not profile data. One stream shows as ingesting (Contact) and the other as direct/external access (Orders). That distinction is the point of the build.
- The two DLOs are `Orders` (references Google BigQuery, so its Storage value is External) and `Contact_Home` (stores records ingested from Salesforce CRM).

### 7. Build 2: Custom target DLO

- Create a Data Lake Object from scratch. It has no source stream and is the target for the transform output. Its Category is Other.
- Fields: `External ID` (Text, Primary Key checked), `Loyalty Tier` (Text), `Total Order Value` (Number) and `Total Points` (Number). Field API names use the defaults.
- The guide's field table repeats Total Order Value in the Total Points step and lists Total Points first. The intent is a Number field called Total Points and a Number field called Total Order Value.
- Zero Copy means GGC can access data directly in its original source without physically copying it into Data 360 primary storage. This gives fresher data, lower storage cost, less ingestion time and less replication complexity.

### 8. Build 3: Batch Data Transform

- Transforms address inconsistencies such as 'Street' vs 'St.', non-standard product categories and messy user text. The goal is one row per contact showing Loyalty Tier, total order value from BigQuery and a calculated Loyalty Points value, landing in the custom DLO.
- Input is the `Contact_Home` DLO. Contacts and Orders share no clean ID, so you build a join key on the Contact side.
- Step 1, formula `Name & Phone`: `concat(Name__c,Phone__c)`, Output Type Text, Column Label `External ID Concat`, API Name `External_ID_Concat`.
- Step 2, formula `Replace`: nested `replace()` calls strip spaces, parentheses and dashes. Column Label `External ID`, API Name `External_ID`. The result must exactly match the format of `Account_id` on the Orders side, so check sample values on both sides.
- Join the Orders DLO to the Contact data on the cleaned `External_ID` = `Account_id`, not on the raw concatenation. Every order must survive even without a contact match, so choose the join type that keeps every Orders row. With Contacts as the left side and Orders as the right, that is a Right join.
- Aggregate node: SUM `total_price` (it appears as `Ord_SUM_total_price__c`), grouped by the calculated ID and Loyalty Tier. This gives one row per unique contact/tier combination.
- Loyalty formula: a CASE/WHEN on `Loyalty_Tier_c__c` multiplies the sum by 1.4 (Platinum), 1.2 (Gold) and 1.1 (Silver). The ELSE branch leaves it unchanged (x1). Output Type Number, Column Label `Loyalty Points`, API Name `Loyalty_Points_c`.
- Output node: target the custom DLO from Build 2. Map the sum to Total Order Value, the points to Total Points and the calculated ID to External ID. Use Upsert so re-runs update instead of duplicating rows. Use `Loyalty Points Calculations` for both the Batch Data Transform Name and the Definition Name.
- Save, then run it manually with a full data load (not incremental), because the target DLO is empty until the transform runs.
- A manually created DLO is not automatically added to the default Data Space (most Data 360 objects are). While the transform runs, add the DLO to the default Data Space so it is usable throughout Data 360.

### 9. Build 4: Data Shares (Zero Copy out)

- Data shares let you share Data 360 objects (DLOs, DMOs, calculated insight objects) with partners such as Snowflake or Google BigQuery. The partner gets live data without copying it into its own system.
- It is a two-part process. First create a Data Share Target pointing at your BigQuery connection. Then create a Data Share exposing the Build 3 output DLO and link it to the target. Wait for it to become Active.
- In BigQuery, find the shared listing, subscribe, and query External ID, Tier, Order value and Points. The checkpoint is seeing the Loyalty Points data in BigQuery without it ever having been copied out.
- As of August 2026, after the Hyperforce migration of demo orgs, this build is temporarily blocked. The cause is region incompatibility between the BigQuery Omni service and the region where Data 360 is deployed. The instructions are kept for reference.
- Pre-check: confirm a compatible region for Google BigQuery Omni.

### 10. Cleanup and wrap-up

- Only run Data Cloud Hibernate on the CDO you spun up for this workshop. Do not hibernate your Capstone Demo Org (wait until the Capstone is confirmed passed) or your Coral Cloud Demo Org (reused for the Context-Aware Agentforce lab).
- The Data Cloud Hibernate QBrix reduces the cost of keeping a Data 360 org. It deactivates the schedules for Calculated Insights, Data Graph, Data Streams and Market Segments. It also disables Data Action Targets, Data Transforms, Identity Resolutions and Model Training.
- Deploy it from Solutions Workspace: Add to Cart, Cart, verify Data Cloud Hibernate is selected, Next, enter your demo org username manually, Next, Deploy Now.
- Reusable pattern: Connect, Clean/Join, Calculate, Share Out. Inbound Zero Copy and outbound data shares address ingestion cost and latency. The Transform addresses pre-unification data quality.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Zero Copy (Data Federation) | Accessing data directly in an external source, such as Google BigQuery, without physically copying it into Data 360 primary storage. It reduces ingestion time, storage cost and replication complexity. |
| Data Share | A way to share Data 360 objects (DLOs, DMOs, calculated insights) with external platforms such as Snowflake or BigQuery without copying data out. It is Zero Copy outbound. |
| Data Share Target | The destination of a data share, such as your BigQuery connection. It is created first, and the data share is then linked to it. |
| Clean Demo Org (CDO) | The Salesforce demo environment requested from Solutions Workspace and used for this lab. |
| Simple Start | Initial data streams and mappings (`Account_Home`, `Contact_Home`) that Data 360 now provisions. They must be deleted before the workshop. |
| Embark | A service that lets Salesforce employees securely use public cloud services, here a Google Sandbox, for exploration, proof of concept and development. |
| Data Lake Object (DLO) | Storage object in Data 360 that holds ingested data or references external data. DLOs can also be created from scratch as transform targets. |
| Batch Data Transform | A no-code/low-code job that reads DLO inputs and applies formulas, joins and aggregates. It writes results to an output DLO and runs on demand or on a schedule. |
| Upsert | A write mode that updates existing rows (matched on the primary key) and inserts new ones, so re-running a transform does not duplicate rows. |
| Default Data Space | The data space where most Data 360 objects are added automatically. A manually created DLO must be added to it by hand. |
| Loyalty Tier | The custom Text(18) field on Contact (Platinum, Gold, Silver or blank) that drives the points multiplier. |
| Data Cloud Hibernate QBrix | Automation that disables scheduled actions and features to reduce the cost of keeping a Data 360 demo org. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Join key: concatenate Name and Phone

```text
concat(Name__c,Phone__c)
```

### Join key: clean to alphanumeric

```text
replace(replace(replace(replace(External_ID_Concat,' ', ''),'(',''),')',''),'-','')
```

### Loyalty Points calculation (CASE/WHEN)

```text
case Loyalty_Tier_c__c
when 'Platinum'
then Ord_SUM_total_price__c * 1.4
when 'Gold'
then Ord_SUM_total_price__c * 1.2
when 'Silver'
then Ord_SUM_total_price__c * 1.1
else
Ord_SUM_total_price__c
End
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain GGC's two problems and which lever (Zero Copy or Transforms) solves each.
- [ ] I can list the pre-work steps, including the Loyalty Tier field and its values and deleting the Simple Start streams.
- [ ] I can name the four BigQuery IAM roles for the service account.
- [ ] I can list the BigQuery connector settings and say what to test before saving.
- [ ] I know the difference between the ingested Contact stream and the Zero Copy Orders stream, and what Storage External means.
- [ ] I can state the Orders stream settings: category Engagement, event time `order_date`, primary key `order_id`, acceleration off.
- [ ] I can list the fields of the custom target DLO and its primary key.
- [ ] I can write the concat, nested replace and CASE formulas and explain each.
- [ ] I can explain the join choice, aggregation, upsert and full-load requirements, and why the DLO must be added to the default Data Space.
- [ ] I can describe the two-part data share process and why Build 4 is currently blocked.
- [ ] I know which org to hibernate with the Data Cloud Hibernate QBrix and what it disables.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When viewing Data Lake Objects, what does the value "External" under Storage indicate?

- [ ] A. The data was ingested and copied into Data 360 storage
- [x] **B. The DLO references data that stays in the external source (Zero Copy), such as Google BigQuery** ✅
- [ ] C. The DLO has been shared out to a third party
- [ ] D. The DLO is stored in an encrypted Salesforce CRM object

**Answer:** B

> [!TIP]
>
> **Why:** The Orders DLO from the Zero Copy BigQuery stream references the data in BigQuery rather than storing it in Data 360. Its Storage value is External. The ingested `Contact_Home` DLO stores its records in Data 360.

### Question 2

After running the transform, a query on the output DLO returns no records. Which are plausible causes, and where would you start investigating?

- [x] **A. The transform has not been run (or has not completed) with a full data load, so the target DLO is still empty. Check the Batch Data Transform run history/status.** ✅
- [x] **B. The output DLO has not been added to the default Data Space, so it is not available to query. Check the data space membership.** ✅
- [ ] C. The BigQuery service account JSON key has expired, so Data 360 cannot ingest any orders
- [ ] D. Loyalty Tier must be filled in for every Contact before any output rows can appear

**Answer:** A, B

> [!TIP]
>
> **Why:** The target DLO is empty until the transform is run manually with a full load, and a manually created DLO is not auto-added to the default Data Space. Start with the transform run status. The key and the Loyalty Tier values are not the reason: the formula's ELSE branch handles a blank tier.

### Question 3

You see unfamiliar numerical formatting in the Loyalty Points output. What is the most likely explanation?

- [x] **A. Total Points is a Number field and the CASE formula multiplies sums by factors like 1.4, 1.2 and 1.1. The values are therefore decimals and are displayed in a numeric format rather than as clean integers.** ✅
- [ ] B. The transform converts all numbers to text
- [ ] C. The Upsert write mode rounds all values to integers
- [ ] D. BigQuery re-encodes numbers when queried

**Answer:** A

> [!TIP]
>
> **Why:** The points are computed with decimal multipliers and stored in a Number field, so you see decimal or numeric formatting. Nothing in the transform converts numbers to text, and Upsert only controls insert/update behaviour.

### Question 4

Which BigQuery IAM roles does the lab grant to the service account Data 360 uses?

- [x] **A. BigQuery Metadata Viewer, BigQuery Job User, BigQuery Data Viewer, BigQuery Read Session User** ✅
- [ ] B. BigQuery Admin only
- [ ] C. BigQuery Data Editor and BigQuery User only
- [ ] D. Owner and Editor

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 needs to view metadata, read data, run jobs and use read sessions, which takes four roles. Broad admin or owner roles are not what the lab prescribes.

### Question 5

Why is the Orders data stream created with Category Engagement, Event Time Field `order_date` and Primary Key `order_id`?

- [x] **A. Orders are transactional/engagement data, not profile data, so they need an event time field and a unique record key** ✅
- [ ] B. Engagement is the only category that supports Zero Copy
- [ ] C. order_date is required to enable acceleration
- [ ] D. Profile category cannot hold dates

**Answer:** A

> [!TIP]
>
> **Why:** Orders are events, so they use the Engagement category with an event time field. `order_id` uniquely identifies each order. Acceleration is left off in this lab.

### Question 6

Why does the transform build a calculated External ID from `concat(Name__c,Phone__c)` and then nested `replace()` calls?

- [x] **A. Contacts and Orders share no clean common ID, so a key is built and cleaned (spaces, parentheses, dashes removed) to match `Account_id` on the Orders side** ✅
- [ ] B. To encrypt the contact's phone number
- [ ] C. To make Loyalty Tier non-null
- [ ] D. To satisfy the primary key requirement of the BigQuery table

**Answer:** A

> [!TIP]
>
> **Why:** The cleaned concatenation must exactly match the format of `Account_id` in Orders so the join works. This is the data quality fix the Transform provides.

### Question 7

Which join choice ensures every Orders row survives even when no Contact matches, given Contacts are the base input and Orders are joined to them?

- [ ] A. Inner join
- [x] **B. Right join** ✅
- [ ] C. Left join
- [ ] D. Cross join

**Answer:** B

> [!TIP]
>
> **Why:** With Contacts on the left and Orders on the right, a Right join keeps all Orders rows regardless of match. An Inner join drops unmatched rows. A Left join keeps all Contacts, not all Orders.

### Question 8

A Gold contact has an aggregated order total of 1000. What does the Loyalty formula return as Loyalty Points, and what about a contact with a blank Loyalty Tier and a total of 1000?

- [x] **A. 1200 for Gold; 1000 for blank** ✅
- [ ] B. 1400 for Gold; 1100 for blank
- [ ] C. 1100 for Gold; 1200 for blank
- [ ] D. 1200 for Gold; 0 for blank

**Answer:** A

> [!TIP]
>
> **Why:** Gold multiplies by 1.2, giving 1200. A blank tier falls to the ELSE branch, which returns the sum unchanged, 1000.

### Question 9

Why is the Upsert write mode chosen on the Output node, and why must the transform be run manually with a full load the first time?

- [x] **A. Upsert updates matching rows on re-runs instead of duplicating them. The target DLO is empty until the first full run populates it.** ✅
- [ ] B. Upsert deletes all existing rows, and a full load is needed to restore them
- [ ] C. Upsert is the only mode that supports Number fields. Incremental loads are not supported by DLOs.
- [ ] D. Upsert makes the DLO External

**Answer:** A

> [!TIP]
>
> **Why:** The External ID is the primary key, so upsert updates existing rows rather than duplicating them. The custom DLO starts empty, so the transform must run (full load) to populate it.

### Question 10

Which statements about the Data Share in Build 4 are correct?

- [x] **A. It sends Data 360 data to BigQuery without copying it (Zero Copy out)** ✅
- [x] **B. You create the Data Share Target first and then link a Data Share to it** ✅
- [x] **C. The share must reach Active status before it can be queried from BigQuery** ✅
- [ ] D. As of August 2026 the build works in every region

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Data shares are zero copy outbound, are created target-first, and need to go Active. The build is temporarily blocked because of the BigQuery Omni region incompatibility after the Hyperforce migration.

### Question 11

Which Simple Start items must be deleted before the workshop, and which may stay?

- [x] **A. Delete `Account_Home` and `Contact_Home` (after removing their mappings); `CurrencyType_Home` can remain** ✅
- [ ] B. Delete all three streams, including `CurrencyType_Home`
- [ ] C. Delete only the mappings and keep all data streams
- [ ] D. Delete only `Contact_Home`

**Answer:** A

> [!TIP]
>
> **Why:** The mappings must be removed (Remove Mappings, Delete Object) before each stream can be deleted. The guide says `CurrencyType_Home` remains and that is fine.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A, B, C |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide](https://docs.google.com/document/d/1HpLNi2EJyjt1aL4n2Z19WySdEDIApGluT6_2umPA58Y)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣6️⃣ Unstructured Data in Data 360**](../36-unstructured-data-in-data-360/README.md) · [↪️ Next **3️⃣8️⃣ Advanced Agentic Workflow Architecture**](../38-advanced-agentic-workflow-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
