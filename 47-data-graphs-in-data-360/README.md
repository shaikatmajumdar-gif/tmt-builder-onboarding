# Data Graphs in Data 360

> [!NOTE]
>
> Study guide for the Trailhead module [Data Graphs in Data 360](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud) · 3 sections · 30 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣6️⃣ Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../46-data-360-multi-cloud-activation-troubleshooting-and-storytel/README.md) · [↪️ Next **4️⃣8️⃣ Claude Code for Building Agentforce Agents**](../48-claude-code-for-building-agentforce-agents/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get to Know Data Graphs](01-get-to-know-data-graphs/README.md) · 10 questions
   - This unit introduces data graphs in Data 360 (formerly Data Cloud, rebranded October 14, 2025). A data graph models relationships between data model objects (DMOs), such as how customers connect to orders, order items, cases, products and services. It combines the related data into a single, read-only JSON blob that is optimized for fast access. The unit covers why data graphs matter, the Northern Trail Outfitters (NTO) WhatsApp product recommendation use case, how to get the custom Data 360 playground needed for the badge, how data graphs are created and managed, and the difference between standard and real-time data graphs. The only challenge is to sign up for the playground. You build a data graph in the next unit.
2. [2️⃣ Create a Data Graph](02-create-a-data-graph/README.md) · 10 questions
   - This unit shows how to build a data graph in Data 360 (Data Cloud). You first create a data stream from a connected Salesforce CRM source using the Sales data bundle. Then you create a data graph from scratch named `my_test_dg`. You choose the `Individual` DMO as the primary data model object, add related objects such as `Contact Point Address` and `Account Contact`, pick fields, and set a refresh interval. Finally, you wait for Last Run Status to show Active and then check the challenge. The unit runs in a custom Data Cloud Playground, which expires, so finish while it is active.
3. [3️⃣ Manage a Data Graph](03-manage-a-data-graph/README.md) · 10 questions
   - This unit covers what you can do with a data graph in Data 360 (Data Cloud) after you create it. You learn the key management actions (edit, delete, clone, refresh, schedule and view refresh history). You also learn which actions are restricted for draft data graphs. The unit then shows how to edit a graph by adding a field, how to review its properties and JSON structure, and how to find it in Data Explorer. The hands-on challenge uses the `my_test_dg` data graph from an earlier unit. You add `Primary Account` to the Individual DMO and rebuild the graph.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get to Know Data Graphs

- [ ] I can define a data graph and say that it models relationships between DMOs.
- [ ] I can explain that the output is a read-only data graph record formatted as a single JSON blob.
- [ ] I can describe the NTO WhatsApp use case and why the data needed to be hierarchical JSON.
- [ ] I know why orders older than one month are excluded (engagement DMOs, recency limits) and that the recency filter can change this.
- [ ] I know that the Metadata API and Query API can query data graph metadata and JSON data.
- [ ] I can compare standard data graphs (minutes to hours) with real-time data graphs (instant).
- [ ] I know the use cases for each type of data graph.
- [ ] I know that real-time graphs require the Real-Time SKU.
- [ ] I know to create the custom playground and finish before it expires.

### Create a Data Graph

- [ ] Create a data stream with Connect & Unify > Data Streams > New > Salesforce CRM > Sales data bundle > Deploy.
- [ ] Check that your permission set has access to the default data space.
- [ ] Explain that the primary DMO is the core Profile-category object.
- [ ] Build `my_test_dg` from scratch with `Individual` as the primary DMO.
- [ ] Add `Contact Point Address`, then `Account Contact`, and pick the listed fields.
- [ ] Select a Weekly refresh and click Save and Build.
- [ ] Wait for Last Run Status to show Active, then click Check Challenge.
- [ ] Remember that data kits provide prebuilt data graphs and that changes don't affect the original kit.
- [ ] Remember that the playground expires, so finish while it is active.

### Manage a Data Graph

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

## 🔗 Source

- [Data Graphs in Data 360](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣6️⃣ Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../46-data-360-multi-cloud-activation-troubleshooting-and-storytel/README.md) · [↪️ Next **4️⃣8️⃣ Claude Code for Building Agentforce Agents**](../48-claude-code-for-building-agentforce-agents/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
