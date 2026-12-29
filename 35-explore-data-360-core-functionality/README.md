# Explore Data 360 Core Functionality

> [!NOTE]
>
> Study guide for the Trailhead project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · 5 sections · 50 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣4️⃣ Data 360 Technical Objection Handling: Quick Look**](../34-data-360-technical-objection-handling-quick-look/README.md) · [↪️ Next **3️⃣6️⃣ Unstructured Data in Data 360**](../36-unstructured-data-in-data-360/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Create Data Streams](01-create-data-streams/README.md) · 10 questions
   - This unit is a hands-on project in which you bring Salesforce CRM data into Data 360 (Data Cloud) by creating data streams. You get a custom Data Cloud Playground, use the already-connected Sales Cloud and Service Cloud org as a source, and deploy the Sales data bundle. You then add Case and Case History streams, choosing the correct object category for each. Data from each stream is stored in data lake objects (DLOs). The category you pick affects how data is unified later and can't be changed. You finish by verifying your work in the challenge. The next step in the project adds formula fields and maps data to the Customer 360 Data Model.
2. [2️⃣ Create Fields and Map Your Data](02-create-fields-and-map-your-data/README.md) · 9 questions
   - This unit is a hands-on project in a Data Cloud Playground (Data 360). You create a formula field named `Is US Based` on the `Lead_Home` data stream, add a matching custom field to the Lead data model object (DMO), and map fields to the Customer 360 Data Model. You map `Phone` to `Formatted E164 Phone Number` because unification requires it. You also map the Case and Case History data streams (`Case_Home` and `CaseHistory2_Home`) to the Case and Case Update DMOs. The unit ends with a Verify Step check that earns 100 points. It takes about 15 minutes.
3. [3️⃣ Unify Your Data](03-unify-your-data/README.md) · 10 questions
   - This unit walks you through unifying data in Data 360 (Data Cloud) using identity resolution. You map a missing required field (Home Phone to Formatted E164 Phone Number on the Contact Point Phone entity), create an identity resolution ruleset named Individual Match on the Individual object, configure two match rules, fix a reconciliation rule warning for Individual Id using Source Priority, run the ruleset, and then click Verify step to earn 100 points. You complete the work in a new custom Data Cloud Playground, which expires, so finish while it is active.
4. [4️⃣ Create an Insight](04-create-an-insight/README.md) · 11 questions
   - This unit is a hands-on project in a Data Cloud (Data 360) Playground. You confirm that the identity resolution ruleset from the previous project has finished, then use the Visual Insights Builder to create a calculated insight named `Unified Individual Case Counts`. The insight joins `Unified Individual` to `Case`, counts case IDs, and groups the results by unified individual, case status and last name. You then run the insight, view it in Data Explorer and verify your work in Trailhead. Calculated insights are used to evaluate performance, understand customer behavior, speed up queries and simplify segmentation.
5. [5️⃣ Build a Segment and Report](05-build-a-segment-and-report/README.md) · 10 questions
   - This unit is a hands-on project in a Data Cloud Playground. You build a segment named `Lead Info` on Unified Individual. It uses a calculated insight and a formula field that you created earlier in the project. You then create an activation target, activate the segment, and publish it. Publishing creates an Audience DMO. Finally, you build a report from the `Unified Individual Case Counts` calculated insight. The challenge only checks that the segment and activation are set up correctly. You don't have to wait for the activation to finish processing.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Create Data Streams

- [ ] Explain what a data stream is and what a DLO is.
- [ ] Create the Sales bundle data streams from Salesforce CRM using the default data space, which gives six streams.
- [ ] Create the Case and Case History streams with the right names, categories and event time field.
- [ ] State the difference between Profile, Engagement and Other, and remember the category can't be changed.
- [ ] Remember the playground expires, so finish before then.
- [ ] Click Verify Step to complete the challenge.

### Create Fields and Map Your Data

- [ ] Create the `Is US Based` formula field (Text) on `Lead_Home` and test it with Japan and USA.
- [ ] Add the custom Lead DMO field `Is US Based` (Text) and map it.
- [ ] Map `Phone` to Formatted E164 Phone Number.
- [ ] Add the Case DMO to `Case_Home` and map Status, Account Id and Contact Id.
- [ ] Add the Case Update DMO to `CaseHistory2_Home` and map the five listed fields.
- [ ] Click Verify Step.

### Unify Your Data

- [ ] Map Home Phone from Contact_Home to Formatted E164 Phone Number on Contact Point Phone.
- [ ] Create the Individual Match ruleset on the Individual object with the Ruleset Id blank.
- [ ] Disable Run jobs automatically and case sensitive matching.
- [ ] Rule 1: Fuzzy Name and Normalized Address, with City set to Fuzzy - Medium Precision.
- [ ] Rule 2: Fuzzy Name and Normalized Phone and Normalized Email, with Last Name removed.
- [ ] Set Individual Id reconciliation to Source Priority: Contact_Home first, then Lead_Home.
- [ ] Click Run Ruleset, then Verify step for 100 points.
- [ ] Understand that unified link objects keep source traceability.

### Create an Insight

- [ ] Confirm identity resolution is complete (Resolution Summary shows data).
- [ ] Know the path: Analyze & Predict > Calculated Insights > New > Visual Builder.
- [ ] Start from the Unified Individual DMO and join to Case.
- [ ] Click Apply after the join to save your work.
- [ ] Add the Count of Case Id measure named Count Case ID (API name Count_Case_ID).
- [ ] Add three dimensions: Unified Individual, Case Status and Last Name.
- [ ] Save and Run as Unified Individual Case Counts, with schedule Not Scheduled, then Enable and Run Now.
- [ ] Wait for Status Active and Last Run Status Success.
- [ ] View results in Explore & Optimize > Data Explorer > Calculated Insights.
- [ ] Click Verify to finish the challenge (+100 points).

### Build a Segment and Report

- [ ] I can create a standard segment on Unified Individual named `Lead Info`.
- [ ] I can add the case count filter and the Is US Based filter and join them with Or.
- [ ] I can create a Data Cloud activation target named `Data Cloud Segments`.
- [ ] I can create the `Cases` activation with Unified Individual membership and Incremental Refresh.
- [ ] I can publish a segment with Publish Now and find the Audience DMO in Data Explorer.
- [ ] I can create the `Lead Cases` report from the `Unified Individual Case Counts` insight and save it in Public Reports.
- [ ] I know that verification checks only the segment and activation setup.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣4️⃣ Data 360 Technical Objection Handling: Quick Look**](../34-data-360-technical-objection-handling-quick-look/README.md) · [↪️ Next **3️⃣6️⃣ Unstructured Data in Data 360**](../36-unstructured-data-in-data-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
