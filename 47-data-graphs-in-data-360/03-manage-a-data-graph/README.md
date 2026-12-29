# Manage a Data Graph

> [!NOTE]
>
> Section 3 of 3 · Module [Data Graphs in Data 360](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud) · original page: [Manage a Data Graph](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/manage-a-data-graph-1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers what you can do with a data graph in Data 360 (Data Cloud) after you create it. You learn the key management actions (edit, delete, clone, refresh, schedule and view refresh history). You also learn which actions are restricted for draft data graphs. The unit then shows how to edit a graph by adding a field, how to review its properties and JSON structure, and how to find it in Data Explorer. The hands-on challenge uses the `my_test_dg` data graph from an earlier unit. You add `Primary Account` to the Individual DMO and rebuild the graph.

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [⬅️ Previous **2️⃣ Create a Data Graph**](../02-create-a-data-graph/README.md)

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

### 1. Managing a data graph

- Managing a data graph means keeping it accurate, up to date and ready for use across Data 360.
- Actions available once a data graph is created: Edit, Delete, Clone, Refresh, Schedule and View Refresh History.
- Refresh or schedule updates to make sure the latest data is included. Clone a graph to reuse its configuration. Delete graphs you no longer need.
- To refresh manually, open the dropdown menu next to the data graph row in the list view and select Refresh Now.
- A refresh can take about as long as the initial creation, depending on data volume.
- The Last Refreshed On column in the list view shows the timestamp of the most recent update.
- Draft data graphs can't be cloned or refreshed.

### 2. Editing a data graph

- Path: in Data Cloud click Explore & Optimize, then Data Graphs. Find `my_test_dg`, open the row dropdown (you may need to scroll right) and select Edit.
- In the challenge, add `Primary Account` as a field on the Individual DMO.
- Click Save and Build. When prompted for the refresh interval, leave it at Weekly and click Save and Build again.
- After saving, a spinning icon appears next to the Last Run Status. It means Data 360 is rebuilding the graph with the new field.
- Wait until the spinner disappears and Last Run Status shows Active before you click Check Challenge.

### 3. Viewing data graph properties and JSON

- On the Data Graphs tab, open `my_test_dg`. The data graph editor page shows the DMOs and fields in the graph.
- Click View Properties to see metadata, source details and the objects involved.
- Click Preview to see the JSON representation of the data graph.
- Click Copy to copy the JSON to your clipboard so you can paste it into a file or JSON editor for inspection or troubleshooting.

### 4. Viewing a data graph in Data Explorer

- Data Explorer lets you view the data graph once its creation process is complete.
- You need the right permissions. If Data Explorer isn't in your app list, ask your admin to enable it.
- Path: Explore & Optimize, then Data Explorer. Choose the data space that holds the graph from the Data Space dropdown.
- Select Data Graphs from the Object Type dropdown, then select `my_test_dg`.
- Click View next to the record to see the JSON. Click Copy to use the data elsewhere.

### 5. Playground and resources

- This badge requires a new custom Data Cloud Playground. The org expires after limited time, and you lose your work if you don't finish before then.
- Resources: Salesforce Help article on viewing your data in Data Explorer, and Trailblazer Community posts on when and why to use data graphs and on optimizing data graph performance and credit usage.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data graph | A configured set of related DMOs and fields in Data 360 that is built and refreshed so the data is ready to use. |
| Refresh Now | Dropdown option in the data graph list view that manually refreshes the graph. |
| Last Refreshed On | List view column that shows the timestamp of the data graph's most recent update. |
| Last Run Status | List view column showing the build state of the graph. Active means it is built. A spinning icon means it is rebuilding. |
| Draft data graph | A data graph that isn't fully built yet. It can't be cloned or refreshed. |
| View Properties | Option in the data graph editor that shows the graph's metadata, source details and objects. |
| Preview (JSON) | Option in the editor that shows the JSON representation of the data graph. It can be copied. |
| Data Explorer | Data 360 tool for viewing data, including data graphs, by data space and object type. |
| Save and Build | Button that saves edits and triggers a build of the data graph. It prompts for a refresh interval. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the six actions available on a created data graph.
- [ ] Remember that draft data graphs can't be cloned or refreshed.
- [ ] Know how to run Refresh Now and where Last Refreshed On appears.
- [ ] Know the edit path: Explore & Optimize, Data Graphs, row dropdown, Edit.
- [ ] Add `Primary Account` to the Individual DMO, then Save and Build with a Weekly refresh.
- [ ] Wait for the spinner to disappear and Last Run Status to show Active before you check the challenge.
- [ ] Know how to open View Properties, Preview JSON and Copy in the editor.
- [ ] Know the Data Explorer path: data space, Object Type Data Graphs, select the graph, then View or Copy.
- [ ] Remember that Data Explorer needs permissions, and an admin can enable it.
- [ ] Remember that the Data Cloud Playground expires, so finish while it's active.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which actions can you perform on a data graph after it is created? Select all that apply.

- [x] **A. Edit** ✅
- [x] **B. Clone** ✅
- [x] **C. Schedule** ✅
- [x] **D. View Refresh History** ✅
- [ ] E. Convert to a calculated insight

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists Edit, Delete, Clone, Refresh, Schedule and View Refresh History. Converting to a calculated insight isn't one of them.

### Question 2

Which actions are NOT allowed on a draft data graph?

- [x] **A. Clone and refresh** ✅
- [ ] B. Edit and delete only
- [ ] C. View properties only
- [ ] D. Schedule and view refresh history only

**Answer:** A

> [!TIP]
>
> **Why:** The unit says draft data graphs can't be cloned or refreshed.

### Question 3

How do you manually refresh a data graph?

- [x] **A. Select Refresh Now from the dropdown next to the graph row in the list view** ✅
- [ ] B. Delete and recreate the graph
- [ ] C. Click Copy in Data Explorer
- [ ] D. Edit the JSON in Preview

**Answer:** A

> [!TIP]
>
> **Why:** Manual refresh is done with Refresh Now in the row dropdown of the list view.

### Question 4

Which list view column shows the timestamp of the most recent update of a data graph?

- [ ] A. Last Run Status
- [x] **B. Last Refreshed On** ✅
- [ ] C. Object Type
- [ ] D. Data Space

**Answer:** B

> [!TIP]
>
> **Why:** Last Refreshed On shows the latest update timestamp. Last Run Status shows build status such as Active.

### Question 5

In the challenge, which field do you add to which DMO?

- [x] **A. Primary Account to the Individual DMO** ✅
- [ ] B. Email to the Account DMO
- [ ] C. Primary Account to the Contact Point DMO
- [ ] D. Last Name to the Individual DMO

**Answer:** A

> [!TIP]
>
> **Why:** You edit `my_test_dg` and add `Primary Account` as a field to the Individual DMO.

### Question 6

After you click Save and Build on your edit, a spinning icon appears next to Last Run Status. What does it mean, and what should you do?

- [x] **A. The graph is being rebuilt. Wait for it to disappear before checking the challenge.** ✅
- [ ] B. The graph failed. Delete it.
- [ ] C. The graph is a draft. Clone it.
- [ ] D. The refresh schedule is disabled. Reschedule it.

**Answer:** A

> [!TIP]
>
> **Why:** The spinner shows Data 360 is rebuilding the graph with the new field. Wait for it to go away and for the status to show Active before you click Check Challenge.

### Question 7

Where do you click to see the JSON representation of a data graph from the editor?

- [x] **A. View Properties, then Preview** ✅
- [ ] B. Refresh Now
- [ ] C. Schedule
- [ ] D. Clone

**Answer:** A

> [!TIP]
>
> **Why:** In the editor, View Properties gives access to the properties. Preview there shows the JSON, and Copy copies it.

### Question 8

To view a data graph in Data Explorer, which selections are needed?

- [x] **A. Choose the data space, then set Object Type to Data Graphs, then pick the graph** ✅
- [ ] B. Choose Object Type Data Streams, then pick the graph
- [ ] C. Open Setup and search for Data Graphs
- [ ] D. Pick the Calculated Insights tab

**Answer:** A

> [!TIP]
>
> **Why:** In Data Explorer, select the data space, set Object Type to Data Graphs and select the data graph. Then click View for the JSON.

### Question 9

What should you do if Data Explorer doesn't appear in your app list?

- [x] **A. Contact your admin to enable it** ✅
- [ ] B. Recreate the data graph
- [ ] C. Switch the refresh interval to Weekly
- [ ] D. Clone the data graph

**Answer:** A

> [!TIP]
>
> **Why:** Data Explorer access requires the right permissions. The unit says to ask your admin if you don't see it.

### Question 10

What refresh interval do you leave selected when you save the edited data graph in the challenge?

- [x] **A. Weekly** ✅
- [ ] B. Hourly
- [ ] C. Daily
- [ ] D. Monthly

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to leave the refresh interval set to Weekly and click Save and Build again.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C, D |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Manage a Data Graph](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/manage-a-data-graph-1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [⬅️ Previous **2️⃣ Create a Data Graph**](../02-create-a-data-graph/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
