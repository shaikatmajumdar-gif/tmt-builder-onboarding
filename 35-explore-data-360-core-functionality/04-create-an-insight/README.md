# Create an Insight

> [!NOTE]
>
> Section 4 of 5 · Project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · original page: [Create an Insight](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-an-insight)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in a Data Cloud (Data 360) Playground. You confirm that the identity resolution ruleset from the previous project has finished, then use the Visual Insights Builder to create a calculated insight named `Unified Individual Case Counts`. The insight joins `Unified Individual` to `Case`, counts case IDs, and groups the results by unified individual, case status and last name. You then run the insight, view it in Data Explorer and verify your work in Trailhead. Calculated insights are used to evaluate performance, understand customer behavior, speed up queries and simplify segmentation.

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **3️⃣ Unify Your Data**](../03-unify-your-data/README.md) · [↪️ Next **5️⃣ Build a Segment and Report**](../05-build-a-segment-and-report/README.md)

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

### 1. About Data 360 Insights

- Once data is unified and harmonized, Data 360 offers tools for analysis, insight generation and prediction.
- This project focuses on calculated insights.
- Calculated insights are used to evaluate performance, understand customer behavior, speed up queries and simplify segmentation.
- Calculated insights can define segment criteria and personalization attributes for activation, using metrics, dimensions and filters.
- You can use them to build segments, to clean data before you segment, and to add attributes to activations. Those attributes support journey decisions and message personalization in Marketing Cloud Engagement.
- The related module Insights Builder in Data 360 covers the builder in more depth.

### 2. Verify Unification

- Before you build the insight, confirm the identity resolution ruleset from the previous project has completed.
- Go to Data Cloud, then Connect & Unify, then Identity Resolution, and select your ruleset.
- The ruleset is done when data shows in the Resolution Summary section. This can take some time.
- A warning in the Last Job Status field saying some records were skipped is expected in this scenario.

### 3. Create the calculated insight: setup and join

- The goal is to calculate the number of cases for each unified individual. This is most useful when cases come from several service systems, such as Zendesk.
- Go to Analyze & Predict, then Calculated Insights, then click New.
- With the default data space preselected, choose Calculated Insight and Use Visual Builder, then click Next.
- In the Select Input Data modal, search for and select `Unified Individual` as the first object. This is the DMO created after identity resolution rulesets run and unify individual data. Click Next.
- In the Visual Insights Builder, click the + next to Unified Individual and select Join. Select `Case` and click Next.
- The builder automatically adds and joins the intermediate objects needed to link Unified Individual to Case.
- Click Apply (1) to confirm the join. Nothing visibly changes, but Apply saves your work.

### 4. Add the aggregate (measure)

- Click the + on the last Join. If it doesn't work, click the ellipses. Select Aggregate.
- Under Measures, click +. In the Count section, search for and select `Case Id`, then click Next.
- Set Metric Name to `Count Case ID`. The Metric API Name auto-populates as `Count_Case_ID`. Click Apply.
- Enter or copy the values in advance. If you click out of the builder window, it closes and you must start again.

### 5. Add dimensions

- Dimensions group the data in the insight.
- Under Dimensions, click + and add `Unified Individual Id` from the Unified Individual source. This is the first one listed, and it doesn't have Link in the API name. Name it `Unified Individual`.
- Add `Case Status` as a dimension named `Case Status`.
- Add `Last Name` from the Unified Individual source, named `Last Name`.
- Click Apply for the Aggregate selections.

### 6. Save, run and view

- Select Save and Run and name the insight `Unified Individual Case Counts`. Click Next.
- Leave the schedule at the default, Not Scheduled, and click Enable.
- On the Calculated Insights tab, choose Run Now from the dropdown. If you don't see Run Now, refresh the browser and use the dropdown on the Insights home page.
- The insight is ready when Status is Active and Last Run Status is Success.
- To view results, go to Explore & Optimize, then Data Explorer. Choose Calculated Insights from the dropdown and select `Unified Individual Case Counts`. Results can take a few minutes to appear even after the insight is active.
- Click Verify in Trailhead to check the insight was set up correctly. The next project builds a segment and a report. The challenge is worth 100 points.
- This badge requires a new custom Data Cloud Playground. If the org expires before you finish, you lose your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Calculated insight | A metric defined from your unified and harmonized data, built with SQL or the Visual Builder. It is used to evaluate performance, speed up queries and support segmentation and personalization. |
| Unified Individual | The DMO created after identity resolution rulesets run and unify individual data. It is the first object in this insight. |
| Join | A builder step that links two objects. Here it links Unified Individual to Case. |
| Aggregate | A builder step that defines measures (such as a count) and dimensions. |
| Measure | The calculated metric, here a count of `Case Id` named `Count Case ID`. |
| Dimension | A field used to group the metric. Here they are Unified Individual, Case Status and Last Name. |
| Data Explorer | The tool under Explore & Optimize used to view data, including calculated insight results. |
| Resolution Summary | The section of an identity resolution ruleset page that shows results. Data appearing here means the ruleset has finished. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do you know the identity resolution ruleset from the previous project has completed?

- [x] **A. Data appears in the Resolution Summary section** ✅
- [ ] B. The ruleset name turns green in the list
- [ ] C. You receive an email from Salesforce
- [ ] D. The Unified Individual DMO is deleted

**Answer:** A

> [!TIP]
>
> **Why:** The project says the ruleset is done when data shows in the Resolution Summary section. The other options are not mentioned as indicators.

### Question 2

A warning in Last Job Status says some records were skipped. What should you do?

- [ ] A. Delete the ruleset and recreate it
- [x] **B. Nothing. This is expected behavior in this scenario** ✅
- [ ] C. Re-ingest all data streams
- [ ] D. Stop the project

**Answer:** B

> [!TIP]
>
> **Why:** The project states that the warning about skipped records is expected for this scenario.

### Question 3

Which object do you select as the first input object for the calculated insight?

- [ ] A. Case
- [ ] B. Individual
- [x] **C. Unified Individual** ✅
- [ ] D. Account Contact

**Answer:** C

> [!TIP]
>
> **Why:** Unified Individual is the DMO created after identity resolution unifies individual data. You then join it to Case.

### Question 4

Which option do you choose when starting a new calculated insight in this project?

- [ ] A. Streaming Insight with SQL
- [x] **B. Calculated Insight and Use Visual Builder** ✅
- [ ] C. Data Transform
- [ ] D. Segment

**Answer:** B

> [!TIP]
>
> **Why:** You select Calculated Insight and Use Visual Builder, then click Next.

### Question 5

What does the measure in this insight calculate, and what are its name and API name?

- [ ] A. Sum of case amounts, Sum_Case
- [x] **B. Count of Case Id, named Count Case ID with API name Count_Case_ID** ✅
- [ ] C. Average case age, Avg_Case
- [ ] D. Count of individuals, Count_Individual

**Answer:** B

> [!TIP]
>
> **Why:** You add a Count measure on Case Id. The Metric Name is Count Case ID and the API name auto-populates as Count_Case_ID.

### Question 6

Which fields are added as dimensions? Select all that apply.

- [x] **A. Unified Individual Id (named Unified Individual)** ✅
- [x] **B. Case Status** ✅
- [x] **C. Last Name from Unified Individual** ✅
- [ ] D. Case Id

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The dimensions are Unified Individual Id, Case Status and Last Name. Case Id is used as the measure, not a dimension.

### Question 7

Which schedule setting do you use when enabling the insight?

- [ ] A. Hourly
- [ ] B. Daily
- [x] **C. Not Scheduled (default), then run it manually with Run Now** ✅
- [ ] D. Weekly

**Answer:** C

> [!TIP]
>
> **Why:** You leave the schedule at the default, Not Scheduled, click Enable, then choose Run Now.

### Question 8

When is the calculated insight ready to use?

- [ ] A. As soon as you click Save and Run
- [x] **B. When Status is Active and Last Run Status is Success** ✅
- [ ] C. When Status is Draft
- [ ] D. After the next scheduled run at midnight

**Answer:** B

> [!TIP]
>
> **Why:** The insight is ready when Status is Active and Last Run Status changes to Success.

### Question 9

Where do you view the results of the calculated insight?

- [ ] A. Connect & Unify > Identity Resolution
- [x] **B. Explore & Optimize > Data Explorer, choosing Calculated Insights** ✅
- [ ] C. Analyze & Predict > Segments
- [ ] D. Setup > Debug Logs

**Answer:** B

> [!TIP]
>
> **Why:** You view results in Data Explorer under Explore & Optimize by selecting Calculated Insights and then your insight. It may take a few minutes to return results.

### Question 10

Which are valid uses of calculated insights mentioned in the project? Select all that apply.

- [x] **A. Defining segment criteria** ✅
- [x] **B. Defining personalization attributes for activation** ✅
- [x] **C. Speeding up queries** ✅
- [ ] D. Replacing identity resolution rulesets

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Calculated insights support segment criteria, personalization attributes and faster queries. They do not replace identity resolution, which creates the unified data they depend on.

### Question 11

While adding the aggregate you click outside the builder window. What happens?

- [ ] A. Your work is auto-saved to a draft
- [x] **B. The window closes and you must start again** ✅
- [ ] C. The insight is published
- [ ] D. Nothing

**Answer:** B

> [!TIP]
>
> **Why:** The project warns that clicking out of the window closes it and you need to start again. It advises entering or copying values in advance.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | C |
| 8 | B |
| 9 | B |
| 10 | A, B, C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create an Insight](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-an-insight)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [⬅️ Previous **3️⃣ Unify Your Data**](../03-unify-your-data/README.md) · [↪️ Next **5️⃣ Build a Segment and Report**](../05-build-a-segment-and-report/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
