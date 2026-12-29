# Build a Segment and Report

> [!NOTE]
>
> Section 5 of 5 · Project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · original page: [Build a Segment and Report](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/build-a-segment-and-report)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in a Data Cloud Playground. You build a segment named `Lead Info` on Unified Individual. It uses a calculated insight and a formula field that you created earlier in the project. You then create an activation target, activate the segment, and publish it. Publishing creates an Audience DMO. Finally, you build a report from the `Unified Individual Case Counts` calculated insight. The challenge only checks that the segment and activation are set up correctly. You don't have to wait for the activation to finish processing.

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **4️⃣ Create an Insight**](../04-create-an-insight/README.md)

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

### 1. Learning objectives and context

- By the end of this unit you will have created a segment, an activation target and an activation, published a segment to a DMO, and built a report.
- Segmentation lets you narrow a large data set to a specific group, so you can understand, target and engage customers precisely.
- This badge needs a new custom Data Cloud Playground. The org has limited time. If it expires before you finish, you lose your work and must start over.

### 2. Create the segment

- Go to Segment & Act, then Segments, then New.
- Leave Use a Visual Builder and Standard Segment selected, then click Next.
- Use the default Data Space. In the Segment On dropdown, select Unified Individual.
- Name the segment `Lead Info`. A description is optional.
- Leave Standard Publish selected and Do Not Schedule selected for the Publish Schedule, then click Save.
- The segment canvas can take a few moments to load.

### 3. Add filters

- The goal is to find US-based leads, or leads with at least one case. The two conditions are joined with Or.
- Filter 1: in the Attributes pane, search for Unified Individual Case Counts under the Calculated Insights category. Drag `# count_case_id_c` to the canvas. Set the operator to Is Greater Than Or Equal To and the value to 1, then click Done.
- Filter 2: search for Is US Based under the Lead category and drag it to the canvas. In the Lead container, set Container Path to Lead.Party > Party.Individual > Unified Individual.Unified Individual Id. Set Measurement to Count, the operator to At Least, and the value to 1. Then set the next operator to Is Equal To with the value True, and click Done.
- Change the operator between the two containers to Or, click Save, wait for the count to update, then click Done.

### 4. Create an activation target

- An activation target stores authentication and authorization information for an activation platform. Examples include Marketing Cloud, Data 360, B2C Commerce, Amazon Ads and Google Audience Insights.
- In this project the target is Data Cloud, so the activated data is stored back in Data 360. This is useful when you have no external target system but still want to use the activated data.
- Go to Segment & Act, then Activation Targets, then New. Select Data Cloud (not Data Cloud (Loyalty)) and click Next.
- Name it `Data Cloud Segments`, select the `default` Data Space, and click Save.
- The target is the where. The activation is the what.

### 5. Create the activation

- Go to Segment & Act, then Activations, then New. Select Segment and click Continue.
- Keep the default data space. Select the `Lead Info` segment and the `Data Cloud Segments` activation target.
- Set Activation Membership to Unified Individual and leave Activation Template blank. Click Continue.
- Next to Email, click + Select and Mark As Complete, then click Next.
- Click Add Attributes. Under Direct Attributes, expand Unified Individual and drag First Name and Last Name next to Unified Individual Id.
- From Related Attributes, expand Case and drag Case Status below the Unified Individual section. Click Save.
- Under Case, sort by Case Status, Descending, then click Mark as Complete.
- Name the activation `Cases`. Confirm Incremental Refresh is selected and click Mark as Complete.

### 6. Publish the segment

- Go to Segment & Act, then Segments, and select `Lead Info`.
- From the dropdown on the segment page, click Publish Now.
- After publishing, an Audience DMO is created with the activated records. Processing can take time.
- To view the records, open the Data Explorer tab and select the corresponding Audience DMO.
- Segments activated to Data 360 can be retrieved using Query API.

### 7. Create a report

- You can create reports on insights and other objects, from the Reports tab or from the Calculated Insights list view.
- Go to Analyze & Predict, then Calculated Insights. In the row for `Unified Individual Case Counts`, open the dropdown at the end and select Create Report.
- Review the Groups and Columns, adjusting the order if you want, then click Save & Run.
- Name the report `Lead Cases`, click Select Folder, choose Public Reports, click Select Folder again, then click Save.

### 8. Verify your work

- Click Verify Step. The check confirms only that the segment and activation are set up correctly.
- You don't have to wait for the activation to finish processing.
- The wider project covered data streams, formula fields, mapping data, calculated insights, segmentation, activation and reporting.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Segment | A filtered group of profiles in Data 360, created to understand, target and engage a specific part of your customer base. |
| Segment On | The entity the segment is built on. This project uses Unified Individual. |
| Activation target | A store of authentication and authorization information for a given activation platform, such as Marketing Cloud, Data 360 or Amazon Ads. |
| Activation | The configuration that sends a published segment, with chosen attributes, to an activation target. |
| Activation Membership | The entity whose members are activated. This project uses Unified Individual. |
| Audience DMO | A data model object created when a segment is published to a Data 360 activation target. It holds the activated records. |
| Calculated Insight | A metric calculated from your data. In this project, `Unified Individual Case Counts` is used for a segment filter and a report. |
| Incremental Refresh | The activation refresh type used in this project. It is confirmed when naming the activation. |
| Data Explorer | The tab used to view the records in the Audience DMO. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a standard segment on Unified Individual named `Lead Info`.
- [ ] I can add the case count filter and the Is US Based filter and join them with Or.
- [ ] I can create a Data Cloud activation target named `Data Cloud Segments`.
- [ ] I can create the `Cases` activation with Unified Individual membership and Incremental Refresh.
- [ ] I can publish a segment with Publish Now and find the Audience DMO in Data Explorer.
- [ ] I can create the `Lead Cases` report from the `Unified Individual Case Counts` insight and save it in Public Reports.
- [ ] I know that verification checks only the segment and activation setup.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which entity do you select in the Segment On dropdown for the `Lead Info` segment?

- [ ] A. Lead
- [x] **B. Unified Individual** ✅
- [ ] C. Case
- [ ] D. Account

**Answer:** B

> [!TIP]
>
> **Why:** The project builds the segment on Unified Individual. Lead and Case attributes are reached through related paths.

### Question 2

How should the two filters in the `Lead Info` segment be combined?

- [ ] A. And
- [x] **B. Or** ✅
- [ ] C. Not
- [ ] D. Exclude

**Answer:** B

> [!TIP]
>
> **Why:** The goal is leads who have a case or are US-based, so you change the operator between the containers to Or.

### Question 3

Which Data Cloud activation target type do you select when creating the `Data Cloud Segments` target?

- [ ] A. Data Cloud (Loyalty)
- [ ] B. Marketing Cloud
- [x] **C. Data Cloud** ✅
- [ ] D. Amazon Ads

**Answer:** C

> [!TIP]
>
> **Why:** You select Data Cloud, not Data Cloud (Loyalty), so the activated data is stored back in Data 360.

### Question 4

What is created after a segment is published to a Data 360 activation target?

- [x] **A. An Audience DMO with the activated records** ✅
- [ ] B. A new Salesforce org
- [ ] C. A Marketing Cloud journey
- [ ] D. A calculated insight

**Answer:** A

> [!TIP]
>
> **Why:** Publishing creates an Audience DMO holding the activated records. You view it in Data Explorer.

### Question 5

What does an activation target store?

- [ ] A. Segment filter logic
- [x] **B. Authentication and authorization information for an activation platform** ✅
- [ ] C. Report folders
- [ ] D. Formula field definitions

**Answer:** B

> [!TIP]
>
> **Why:** An activation target holds the authentication and authorization information for a given activation platform.

### Question 6

Where do you create the `Lead Cases` report in this project?

- [x] **A. From the Calculated Insights list view, using Create Report on `Unified Individual Case Counts`** ✅
- [ ] B. From Activation Targets
- [ ] C. From the Data Explorer tab only
- [ ] D. From the Segment canvas

**Answer:** A

> [!TIP]
>
> **Why:** In Analyze & Predict > Calculated Insights, use the row dropdown for `Unified Individual Case Counts` and select Create Report.

### Question 7

Which are true of the activation setup? Select all that apply.

- [x] **A. Activation Membership is Unified Individual** ✅
- [x] **B. The Activation Template is left blank** ✅
- [x] **C. Incremental Refresh is confirmed** ✅
- [ ] D. The activation is named `Lead Info`

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The activation is named `Cases`, not `Lead Info`. The other three statements match the steps.

### Question 8

How can segments activated to Data 360 be retrieved programmatically?

- [x] **A. Query API** ✅
- [ ] B. Metadata API only
- [ ] C. Email export
- [ ] D. They can't be retrieved

**Answer:** A

> [!TIP]
>
> **Why:** The unit notes that segments activated to Data 360 can be retrieved using Query API.

### Question 9

To verify the challenge, what must be true?

- [ ] A. The activation must finish processing
- [x] **B. The segment and activation must be set up correctly** ✅
- [ ] C. The report must be shared with all users
- [ ] D. The Audience DMO must contain at least 100 records

**Answer:** B

> [!TIP]
>
> **Why:** The check only confirms that the segment and activation are set up correctly. You don't have to wait for the activation.

### Question 10

In which folder do you save the `Lead Cases` report?

- [ ] A. Private Reports
- [x] **B. Public Reports** ✅
- [ ] C. Unfiled Public Reports
- [ ] D. Dashboards

**Answer:** B

> [!TIP]
>
> **Why:** The steps tell you to select Public Reports as the folder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Segment and Report](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/build-a-segment-and-report)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **4️⃣ Create an Insight**](../04-create-an-insight/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
