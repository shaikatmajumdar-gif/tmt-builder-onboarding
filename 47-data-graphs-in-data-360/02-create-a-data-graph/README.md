# Create a Data Graph

> [!NOTE]
>
> Section 2 of 3 · Module [Data Graphs in Data 360](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud) · original page: [Create a Data Graph](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/create-a-data-graph)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to build a data graph in Data 360 (Data Cloud). You first create a data stream from a connected Salesforce CRM source using the Sales data bundle. Then you create a data graph from scratch named `my_test_dg`. You choose the `Individual` DMO as the primary data model object, add related objects such as `Contact Point Address` and `Account Contact`, pick fields, and set a refresh interval. Finally, you wait for Last Run Status to show Active and then check the challenge. The unit runs in a custom Data Cloud Playground, which expires, so finish while it is active.

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Data Graphs**](../01-get-to-know-data-graphs/README.md) · [↪️ Next **3️⃣ Manage a Data Graph**](../03-manage-a-data-graph/README.md)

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

### 1. Create a Data Stream

- A data source must be connected before you can ingest data. In this project a Sales Cloud and Service Cloud org is already connected to your Developer org.
- Path: App Launcher > Data Cloud > Connect & Unify > Data Streams > New.
- Choose Salesforce CRM under Connected Sources, then Next. The Salesforce Org is preselected.
- From View Bundles choose the Sales data bundle, then Next. Review the fields, then Next.
- The default Data Space is preselected and all bundle fields are listed. Leave them as is and click Deploy.
- Processing can take a few moments. If you hit problems, wait a few minutes and retry.

### 2. Before You Begin a Data Graph

- Verify that your assigned Data Cloud permission set has access to the default data space. Otherwise eligible DMOs such as `Individual` may not appear as available primary DMOs.
- You must select a primary DMO first. It acts as the core object, and the other related DMOs link to it.
- The primary DMO belongs to the Profile category. You then add related DMOs associated with it.

### 3. Build the Data Graph from Scratch

- Path: Data Cloud > Explore & Optimize > Data Graphs > New > Start from Scratch.
- Enter the Data Graph Name `my_test_dg`. The API name is populated automatically to `my_test_dg`.
- Leave the Data Space as `default`.
- Select `Individual` as the Primary Data Model Object, then Next.
- Select fields for `Individual`: Birth Date, Created Date, First Name, Last Name.
- Add related objects with the + button next to `Individual` (or use the search field). Select `Contact Point Address`.
- Next to `Contact Point Address`, click + and select `Account Contact`.
- Select fields for `Account Contact`: Account, Contact Email, Last Activity Date.
- Click Save and Build, choose the Weekly refresh interval, then click Save and Build again.
- For cost savings, or when frequent updates aren't critical, use a less frequent refresh interval.
- If several paths reach a DMO, choose the most appropriate one. Longer paths add more levels to the graph.

### 4. Build Time, Status and Data Kits

- Creation can take from 15 minutes to several hours, depending on the size and complexity of the primary DMO and related objects.
- Track progress on the Data Graphs tab. Last Run Status may show Processing or Creating before it changes to Active.
- You can also create a data graph from a data kit, which provides prebuilt data graphs that are easy to deploy and customize.
- Changes to data graphs deployed from a data kit don't affect the original data kit.

### 5. Verify and Complete the Challenge

- When Last Run Status shows Active (not Processing or Creating), select Check Challenge.
- The challenge is worth 500 points.
- The badge needs a new custom Data Cloud Playground with limited lifetime. If it expires before you finish, you lose your work and must start over.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data graph | A model in Data 360 that links a primary DMO with related DMOs and selected fields, so you can explore and analyze customer relationships. |
| Primary DMO | The core data model object of a data graph, in the Profile category (for example `Individual`). Related DMOs link to it. |
| Data stream | A configured flow that ingests data from a connected source into Data 360. |
| Data bundle | A preset group of objects and fields from a source, such as the Sales bundle, that you deploy as a data stream. |
| Data space | A logical partition in Data 360. This project uses the `default` data space. |
| Data kit | A package that provides prebuilt data graphs you can deploy and customize without changing the original kit. |
| Last Run Status | A column on the Data Graphs page showing the build state, such as Processing, Creating or Active. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create a data stream with Connect & Unify > Data Streams > New > Salesforce CRM > Sales data bundle > Deploy.
- [ ] Check that your permission set has access to the default data space.
- [ ] Explain that the primary DMO is the core Profile-category object.
- [ ] Build `my_test_dg` from scratch with `Individual` as the primary DMO.
- [ ] Add `Contact Point Address`, then `Account Contact`, and pick the listed fields.
- [ ] Select a Weekly refresh and click Save and Build.
- [ ] Wait for Last Run Status to show Active, then click Check Challenge.
- [ ] Remember that data kits provide prebuilt data graphs and that changes don't affect the original kit.
- [ ] Remember that the playground expires, so finish while it is active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which DMO is used as the primary DMO in this unit's data graph?

- [ ] A. `Account Contact`
- [x] **B. `Individual`** ✅
- [ ] C. `Contact Point Address`
- [ ] D. `Lead`

**Answer:** B

> [!TIP]
>
> **Why:** `Individual` is the primary DMO. `Contact Point Address` and `Account Contact` are added as related objects.

### Question 2

What does the primary DMO do in a data graph?

- [x] **A. It acts as the core object that the related DMOs link to** ✅
- [ ] B. It only stores the refresh schedule
- [ ] C. It must be in the Engagement category
- [ ] D. It is optional

**Answer:** A

> [!TIP]
>
> **Why:** The primary DMO is the core object, it belongs to the Profile category, and you must select it before you build the graph. Related DMOs are linked to it.

### Question 3

Which data bundle do you choose when creating the data stream?

- [ ] A. Service data bundle
- [ ] B. Marketing bundle
- [x] **C. Sales data bundle** ✅
- [ ] D. Commerce bundle

**Answer:** C

> [!TIP]
>
> **Why:** You choose Salesforce CRM as the connected source and then the Sales data bundle.

### Question 4

Which option starts the data graph build in this unit?

- [x] **A. Start from Scratch** ✅
- [ ] B. Import CSV
- [ ] C. Use Flow
- [ ] D. Clone from Org

**Answer:** A

> [!TIP]
>
> **Why:** On the Data Graphs page you click New and then Start from Scratch.

### Question 5

What is the data graph name and API name used in the unit?

- [ ] A. `my_graph` / `my_graph_dg`
- [x] **B. `my_test_dg` / `my_test_dg`** ✅
- [ ] C. `individual_dg` / `dg1`
- [ ] D. `test_dg` / `my_test_dg`

**Answer:** B

> [!TIP]
>
> **Why:** You enter `my_test_dg` as the name and the API name is populated automatically to the same value.

### Question 6

Which refresh interval does the unit select, and why might you choose it?

- [ ] A. Hourly, for the freshest data
- [x] **B. Weekly, for cost savings when frequent updates aren't critical** ✅
- [ ] C. Daily, because it is mandatory
- [ ] D. No refresh is allowed

**Answer:** B

> [!TIP]
>
> **Why:** The unit selects Weekly. A less frequent refresh saves cost when frequent updates aren't critical.

### Question 7

Your `Individual` DMO doesn't appear as an available primary DMO. What should you check first?

- [x] **A. Whether the permission set has access to the default data space** ✅
- [ ] B. Whether the data graph name is unique
- [ ] C. Whether the refresh interval is Weekly
- [ ] D. Whether a data kit exists

**Answer:** A

> [!TIP]
>
> **Why:** Without access to the default data space in your Data Cloud permission set, eligible DMOs such as `Individual` may not appear.

### Question 8

When can you click Check Challenge?

- [ ] A. Immediately after clicking Save and Build
- [ ] B. When Last Run Status is Processing
- [x] **C. When Last Run Status shows Active** ✅
- [ ] D. After deleting the data stream

**Answer:** C

> [!TIP]
>
> **Why:** The graph must be Active, not Processing or Creating, before you check the challenge.

### Question 9

Which statements about data graphs and data kits are true? Select all that apply.

- [x] **A. A data kit provides prebuilt data graphs** ✅
- [ ] B. Changes to a graph deployed from a data kit affect the original kit
- [x] **C. Creation can take from 15 minutes to several hours** ✅
- [x] **D. Longer paths to a DMO add more levels to the graph** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Data kits provide prebuilt graphs, build time depends on size and complexity, and longer paths add levels. Changes to deployed graphs don't affect the original kit.

### Question 10

Which fields are selected for `Individual` in this unit?

- [x] **A. Birth Date, Created Date, First Name, Last Name** ✅
- [ ] B. Account, Contact Email, Last Activity Date
- [ ] C. Phone, Fax, Title
- [ ] D. Only the ID field

**Answer:** A

> [!TIP]
>
> **Why:** Birth Date, Created Date, First Name and Last Name are chosen for `Individual`. Account, Contact Email and Last Activity Date belong to `Account Contact`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | C |
| 9 | A, C, D |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Data Graph](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/create-a-data-graph)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Data Graphs**](../01-get-to-know-data-graphs/README.md) · [↪️ Next **3️⃣ Manage a Data Graph**](../03-manage-a-data-graph/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
