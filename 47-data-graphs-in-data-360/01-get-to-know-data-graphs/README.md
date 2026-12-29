# Get to Know Data Graphs

> [!NOTE]
>
> Section 1 of 3 · Module [Data Graphs in Data 360](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud) · original page: [Get to Know Data Graphs](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/get-to-know-data-graphs-1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces data graphs in Data 360 (formerly Data Cloud, rebranded October 14, 2025). A data graph models relationships between data model objects (DMOs), such as how customers connect to orders, order items, cases, products and services. It combines the related data into a single, read-only JSON blob that is optimized for fast access. The unit covers why data graphs matter, the Northern Trail Outfitters (NTO) WhatsApp product recommendation use case, how to get the custom Data 360 playground needed for the badge, how data graphs are created and managed, and the difference between standard and real-time data graphs. The only challenge is to sign up for the playground. You build a data graph in the next unit.

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [↪️ Next **2️⃣ Create a Data Graph**](../02-create-a-data-graph/README.md)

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

### 1. What a data graph is

- A data graph is a flexible way to model relationships between datasets, for example how customers connect to orders, order items, cases, products and services.
- In Data 360, a data graph defines the connections between data model objects (DMOs). This helps you understand complex interrelationships in large datasets.
- Data graphs are optimized for fast access to interconnected data. They streamline querying and analysis, and they support better decisions and operational insights.

### 2. Building data structures with data graphs

- Data graphs let you build models that reflect real-world relationships among customers, products and services.
- The models can include many data types, such as telemetry and web engagement data. The data can come from internal systems and from external data lakes or warehouses.
- Structuring data this way makes connections clear. You can trace how information is linked instead of searching scattered data, which makes it easier to find data and build reports.

### 3. Northern Trail Outfitters use case

- NTO wants to give personalized product recommendations to repeat customers through a WhatsApp campaign. It bases them on past purchases. For example, hiking boots lead to trekking poles or backpacks. Customers who bought outdoor gear 5 years ago get offers for updated models or accessories.
- NTO does not build a segment. When a customer messages the WhatsApp bot, the backend queries Data 360 for customer details.
- The data must be in a structured, hierarchical JSON format. According to the unit, only a data graph can provide this.
- Sales orders older than one month are excluded from the data graphs because of recency limits. Orders, Order Items and Cases are modeled as engagement DMOs. You can change this with the recency filter options.
- The result is that NTO connects customer history with real-time interactions, so the bot gives timely, relevant recommendations.

### 4. Playground setup

- This badge requires a new custom Data Cloud (Data 360) Playground that contains Data 360 and sample data. You can also describe it as a Data 360 Developer Edition org.
- Click Create Playground. The org is attached to your Trailhead account automatically.
- The org is time-limited. Note its expiration date and finish the badge before then. If the org expires before you complete all units, you lose your work and must start over.

### 5. Creating and managing data graphs in Data 360

- Data graphs let you visualize relationships between DMOs, even across multiple levels.
- You trace related fields in the data graph editor page, which ensures the right field data is included.
- The fields are aggregated and transformed into a read-only data graph record. It formats the combined data as a single JSON blob.
- You can query graph metadata and JSON data directly with the Data 360 Metadata API and Query API. You can also use the data in other apps and operations.

### 6. Standard data graphs

- A standard data graph processes and updates data with a brief delay, typically a few minutes to a few hours.
- Use it when instant accuracy is not critical but timely updates are needed.
- Use cases: batch processing (aggregating data at regular intervals), data synchronization (consistency across systems with minimal lag), and reporting where immediate updates are not required.

### 7. Real-time data graphs

- A real-time data graph updates data instantly. Use it when immediate accuracy is essential.
- Use cases: live monitoring, instant notifications and fraud detection. Examples are showing call center agents the current order status, delivering product recommendations during an active shopping session, and alerting users the moment unusual activity occurs.
- The Real-Time Data Graph option is available only with the purchase of the Real-Time SKU.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data graph | A model of the relationships between DMOs in Data 360. It is optimized for fast access and produces a combined, read-only JSON record. |
| Data model object (DMO) | A Data 360 object that holds data. Data graphs define the connections between DMOs. |
| Data graph record | The read-only output of a data graph. It combines the aggregated and transformed fields as a single JSON blob. |
| Standard data graph | A data graph that updates with a delay of a few minutes to a few hours. It suits batch processing, synchronization and reporting. |
| Real-time data graph | A data graph that updates instantly. It suits live monitoring, notifications and fraud detection, and it requires the Real-Time SKU. |
| Engagement DMO | A DMO type subject to recency limits. In the NTO example, Orders, Order Items and Cases are modeled this way. |
| Recency filter | An option that lets you change how far back engagement data is included in a data graph. By default, NTO's orders older than one month are excluded. |
| Metadata API and Query API | The Data 360 APIs used to query data graph metadata and JSON data. |
| Custom Data Cloud Playground | A limited-time org with Data 360 and sample data. This badge requires it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a data graph and say that it models relationships between DMOs.
- [ ] I can explain that the output is a read-only data graph record formatted as a single JSON blob.
- [ ] I can describe the NTO WhatsApp use case and why the data needed to be hierarchical JSON.
- [ ] I know why orders older than one month are excluded (engagement DMOs, recency limits) and that the recency filter can change this.
- [ ] I know that the Metadata API and Query API can query data graph metadata and JSON data.
- [ ] I can compare standard data graphs (minutes to hours) with real-time data graphs (instant).
- [ ] I know the use cases for each type of data graph.
- [ ] I know that real-time graphs require the Real-Time SKU.
- [ ] I know to create the custom playground and finish before it expires.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does a data graph in Data 360 primarily define?

- [x] **A. The connections between data model objects (DMOs)** ✅
- [ ] B. The security permissions of each user
- [ ] C. The schedule of data stream refreshes
- [ ] D. The layout of Lightning pages

**Answer:** A

> [!TIP]
>
> **Why:** A data graph models the relationships between DMOs, such as customers to orders and cases. The other options are unrelated to data graphs.

### Question 2

In what format does a data graph deliver its combined data?

- [ ] A. A CSV file
- [x] **B. A read-only record formatted as a single JSON blob** ✅
- [ ] C. An editable relational table
- [ ] D. An XML metadata file

**Answer:** B

> [!TIP]
>
> **Why:** The fields are aggregated and transformed into a read-only data graph record that formats the combined data as a single JSON blob.

### Question 3

Why did NTO need a data graph for its WhatsApp bot?

- [ ] A. To build a segment of repeat customers
- [x] **B. The bot needs customer data in a structured, hierarchical JSON format** ✅
- [ ] C. To send emails faster
- [ ] D. To delete old orders

**Answer:** B

> [!TIP]
>
> **Why:** NTO does not use a segment. The backend queries Data 360 when a customer messages the bot, and the data must be hierarchical JSON, which the unit says is possible only through a data graph.

### Question 4

Why are sales orders older than one month excluded from NTO's data graphs by default?

- [ ] A. Orders are always deleted after one month
- [x] **B. Orders, Order Items and Cases are engagement DMOs, which have recency limits** ✅
- [ ] C. The WhatsApp bot cannot read old data
- [ ] D. Standard data graphs cannot hold orders

**Answer:** B

> [!TIP]
>
> **Why:** Because these objects are modeled as engagement DMOs, recency limits apply. The recency filter options let you change the setting.

### Question 5

Which APIs can you use to query data graph metadata and JSON data?

- [x] **A. Data 360 Metadata API** ✅
- [x] **B. Data 360 Query API** ✅
- [ ] C. Bulk API 1.0 only
- [ ] D. Tooling API only

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit says that you can query the graph metadata and JSON data with the Data 360 Metadata API and Query API.

### Question 6

Which scenario best fits a standard data graph?

- [ ] A. Fraud detection at the moment of a transaction
- [x] **B. Generating reports where immediate updates are not required** ✅
- [ ] C. Alerting users to unusual activity immediately
- [ ] D. Showing a live order status to an agent mid-call

**Answer:** B

> [!TIP]
>
> **Why:** A standard data graph updates with a delay of minutes to hours, so it suits batch processing, synchronization and reporting. The other options need instant accuracy, which calls for a real-time graph.

### Question 7

Which are valid use cases for real-time data graphs?

- [x] **A. Live monitoring** ✅
- [x] **B. Product recommendations during an active shopping session** ✅
- [ ] C. Batch aggregation at regular intervals
- [x] **D. Instant notifications** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Real-time graphs suit live monitoring, instant notifications and in-session recommendations. Batch aggregation is a standard data graph use case.

### Question 8

What is required to use the Real-Time Data Graph option?

- [ ] A. Nothing, because it is on by default
- [x] **B. The Real-Time SKU** ✅
- [ ] C. A Developer Edition org
- [ ] D. The recency filter turned off

**Answer:** B

> [!TIP]
>
> **Why:** The Real-Time Data Graph option is available only with the purchase of the Real-Time SKU.

### Question 9

What happens if your custom Data Cloud Playground expires before you finish all the units?

- [ ] A. You get an automatic extension
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. Your points are doubled
- [ ] D. Nothing, because your work is saved in your Trailhead profile

**Answer:** B

> [!TIP]
>
> **Why:** The playground is time-limited. If it expires before you complete all units, you lose your work and must start over.

### Question 10

How quickly does a standard data graph typically update?

- [ ] A. Instantly
- [x] **B. Within a few minutes to a few hours** ✅
- [ ] C. Once a year
- [ ] D. Only when manually run each month

**Answer:** B

> [!TIP]
>
> **Why:** A standard data graph processes and updates data with a brief delay, typically from a few minutes to a few hours.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A, B |
| 6 | B |
| 7 | A, B, D |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Data Graphs](https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/get-to-know-data-graphs-1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Graphs in Data 360**](../README.md) · [↪️ Next **2️⃣ Create a Data Graph**](../02-create-a-data-graph/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
