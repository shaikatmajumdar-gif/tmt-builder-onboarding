# Architect Real-Time Capabilities

> [!NOTE]
>
> Section 1 of 5 · Module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · original page: [Architect Real-Time Capabilities](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-real-time-capabilities)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to architect real-time capabilities in Data 360. It starts with when to choose batch or real-time processing. It then covers Phase 1, the setup: run batch identity resolution, build a real-time data graph on the Unified Individual DMO, configure caching and session length, and respect relationship constraints (1:N is supported, N:1 is blocked in new real-time graphs). Phase 2 covers the runtime flow: streaming ingestion (about 300 ms latency), real-time identity resolution (Exact or Exact Normalized only), real-time segments, real-time insights, and real-time data actions. The unit ends with an end-to-end retail example (John Smith and cart abandonment) and the licensing differences between Data 360 Flex Credits and legacy Data Cloud Data Services Credits. Learn the numeric limits well, because they are the most testable facts.

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [↪️ Next **2️⃣ Navigate Complex Data Models**](../02-navigate-complex-data-models/README.md)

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

### 1. Batch versus real-time architectures

- Use batch processing for high-volume data that does not need sub-minute freshness. Examples are a nightly product catalog dump from an ERP system and years of historical transaction logs.
- Batch is too slow when 'the now' matters. Overnight batch updates mean you personalize today's experience with yesterday's data.
- Use real-time processing, which evaluates data in milliseconds, for immediate event-driven actions. The example is qualifying an audience and triggering a targeted discount the second a customer abandons a high-value cart.
- A real-time solution is built on a batch foundation. Each component's output is the mandatory prerequisite for the next, so you build it from the bottom up.

### 2. Phase 1: Batch identity resolution and the real-time data graph

- First run a standard identity resolution ruleset based on the Individual object. It matches historical source data and outputs the Unified Individual data model object (DMO), a single view of the customer.
- Use the Unified Individual DMO as the primary root object (the input) when building the real-time data graph.
- The data graph transforms complex multi-table hierarchical relationships into a single, flattened, read-only JSON blob. The blob is pre-calculated, so retrieval is instant.
- Max 25 objects, and max 5 levels of nested DMOs below the primary DMO.
- Max 100 million records across all participating objects.
- If the graph exceeds 200 KB, query speeds and refresh times degrade.
- Max 200 total fields and measures.
- Engagement data is limited to 100 engagement events per profile or a data age of 30 days (720 hours), whichever is reached first.

### 3. Record caching, compute cost and session length

- Caching is configured in the Data 360 UI when you create the real-time data graph. It controls how long a user's data stays in the high-speed real-time layer, which affects user experience and compute cost.
- Record caching keeps profiles of recently active users available. This allows personalization from the very first page a returning visitor sees.
- The cache can hold a maximum of 100 million records for up to 180 days. Use the maximum for a massive, highly recurrent user base that prioritizes first-page personalization.
- Trade-off: the Sub-second Real-Time Profiles & Entities usage type bills on the total number of unique, active visitors in the billing month. A bigger or longer cache consumes more entitlements.
- To control cost, reduce the maximum number of records or the duration. For a very strict budget, select the Disable Record Caching checkbox. The graph then holds a record in the high-speed cache only during the consumer's active, live session.
- Session length is how much inactivity must pass before a session is considered inactive. The industry standard is 30 minutes, and the configurable maximum is 48 hours.
- Session extension preserves session data a little longer while the standard batch data graph updates in the background. This avoids losing behavioral information at the moment a session ends.

### 4. Relationship constraints: 1:N versus N:1

- A data graph is a strictly directional, top-down hierarchy. It has one primary DMO at the root and pulls in related objects beneath it.
- 1:N (one-to-many) looks down the hierarchy and is supported in real-time data graphs. One Customer (primary DMO) has many Sales Orders, and the orders nest inside the customer's JSON profile.
- N:1 (many-to-one) looks up the hierarchy. Many child records have a foreign key pointing to one parent primary key. For example, Sale Order Product records for an iPhone and AirPods both reference the Product Category 'Electronics'.
- Newly created or edited real-time data graphs do not support N:1. If you add a DMO that introduces N:1, the system blocks the selection and shows an error.
- Standard batch data graphs support all relationship types.
- Legacy exception: an older real-time data graph that already has N:1 keeps running for backward compatibility. Changes to the parent DMO are not immediately reflected in the related records. They appear only after the graph is rebuilt or refreshed.
- Design takeaway: the primary DMO should branch out to many children (1:N). Do not have multiple children loop back to share one parent (N:1).

### 5. Phase 2: Streaming ingestion and real-time identity resolution

- Capture event-driven data with streaming connectors: the Data 360 Web SDK, the Mobile SDK, or the Streaming Ingestion API.
- Data reaching the real-time data graph from these connectors has an expected latency of 300 milliseconds.
- To reduce processing power and bandwidth, queue mobile events on the device before sending them to Data 360.
- Streaming Data Transforms modify data record by record the instant it arrives.
- Real-time identity resolution compares live input against the pre-compiled profiles in the real-time data graph.
- For speed, Data 360 overrides batch settings and forces Exact or Exact Normalized match methods only, even if the ruleset uses Fuzzy matching.
- Email addresses and phone numbers use exact normalized matching, unless you specified Exact as the scheduled match method. All other fields use exact matching.
- Source profiles are prioritized for real-time matching by value. Profiles with recent activity, frequent activity and user authentication rank above less-used profiles.
- The real-time interaction data is handled for the immediate session. It is also stored and fully unified in the next scheduled batch ruleset run using your originally selected match methods, including fuzzy.

### 6. Real-time segments, insights and data actions

- Real-time segments: max 35 per org. A segment can include at most one engagement DMO, one streaming event, and one level of nested segments. Exclusion logic is not available.
- Real-time insights calculate aggregate metrics dynamically for a single record. They must be created in the Visual Insight Builder, because programmatic SQL authoring is not supported. They support only sum and count aggregations.
- Max 20 real-time insights per org. An insight has max 15 fields. The primary key of the real-time data graph's root node is automatically added as a dimension, cannot be removed, and counts toward the 15.
- An insight supports max 10 relatedDMOs. They must have a direct many-to-one relationship with an existing real-time data graph engagement DMO.
- All dimensions and measures used in an insight must first be explicitly added to the underlying real-time data graph.
- Real-time data actions send an alert or event, triggering an operational workflow based on segments or insights. Max 10 real-time data actions per real-time data graph.

### 7. End-to-end example: John Smith

- Setup (overnight batch): the Batch Identity Resolution job uses Fuzzy Name matching to link 'J. Smith' (marketing platform) and 'John Smith' (service console) into one Unified Individual DMO. It does not delete data. It places the information on a single Key Ring. The Unified Individual is then the root of the real-time data graph, which flattens his purchase and service history into a JSON blob.
- Ingestion: John browses on his phone and the Mobile SDK streams engagement data with 300 ms latency.
- Real-time identity resolution: he enters his email, and Exact Normalized matching on the email identifies him as the Unified John Smith in milliseconds.
- Insight and segment: a real-time insight calculates the cart value. Over $500, he qualifies for the high-value real-time segment.
- Data action: when he tries to close the browser, a real-time data action fires and shows a personalized 20% discount code.
- Catch-up: his web engagement data is stored and unified using the original fuzzy rules in the next scheduled batch run.

### 8. Licensing requirements

- Data 360 Flex Credits customers no longer need the Sub-Second Real-Time Profile & Entities add-on license. Real-time data graphs, real-time identity resolution, real-time insights and real-time segments are included with any provisioning SKU at no additional license cost.
- Real-time usage on Flex Credits still consumes credits through the Data 360 Real-Time Pipeline and Streaming Data Pipeline usage types.
- Customers on legacy Data Cloud Data Services Credits still need the Sub-Second Real-Time Profile & Entities add-on SKU.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Batch processing | Processing of high-volume data on a schedule, such as nightly catalog imports or historical logs, when sub-minute freshness is not required. |
| Real-time processing | Evaluating data in milliseconds so immediate, event-driven actions can fire, such as a discount on cart abandonment. |
| Unified Individual DMO | The single view of a customer produced by a batch identity resolution ruleset on the Individual object. It is the primary root object for a real-time data graph. |
| Real-time data graph | A structure that flattens multi-table hierarchical relationships into a pre-calculated, read-only JSON blob for instant retrieval. |
| Record cache | The high-speed real-time layer storage that keeps recently active users' profiles available. It holds up to 100 million records for up to 180 days. |
| Disable Record Caching | A checkbox that keeps a profile in the high-speed cache only during the user's live session, to reduce cost. |
| Sub-second Real-Time Profiles & Entities | A usage type and entitlement billed on the total number of unique, active visitors in the billing month. |
| Session length | The inactivity period after which a session is considered inactive. The standard is 30 minutes and the maximum is 48 hours. |
| 1:N (one-to-many) | A relationship that looks down the hierarchy, with one parent record having many children. It is supported in real-time data graphs. |
| N:1 (many-to-one) | A relationship that looks up the hierarchy, with many children pointing to one parent. It is blocked in newly created or edited real-time data graphs. |
| Streaming connectors | The Data 360 Web SDK, Mobile SDK and Streaming Ingestion API, which capture event-driven data with an expected latency of 300 ms. |
| Streaming Data Transforms | Transforms that modify data record by record as it arrives. |
| Exact Normalized matching | A match method used for email addresses and phone numbers in real-time identity resolution, unless Exact was set as the scheduled match method. |
| Real-time segment | A segment that evaluates a profile and live behavior to qualify a user for an audience instantly. The org limit is 35. |
| Real-time insight | A dynamically calculated aggregate metric (sum or count) for a single record, built in the Visual Insight Builder. The org limit is 20. |
| Real-time data action | An action that sends an alert or event and triggers an operational workflow from segments or insights. The limit is 10 per real-time data graph. |
| Key Ring | The place where identity resolution gathers all of a person's information instead of deleting source data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state when to use batch and when to use real-time, with an example of each.
- [ ] I know the real-time data graph must be rooted on the Unified Individual DMO from a batch identity resolution ruleset.
- [ ] I can recall the data graph limits: 25 objects, 5 nested levels, 100 million records, 200 KB, 200 fields and measures, and 100 engagement events or 30 days (720 hours).
- [ ] I can explain the record cache (100 million records, 180 days), its cost trade-off, Disable Record Caching, and session length (30 minutes standard, 48 hours max).
- [ ] I can explain why N:1 is blocked in new real-time data graphs, why 1:N is supported, and how the legacy exception behaves.
- [ ] I know streaming latency is 300 ms and which connectors are used.
- [ ] I know real-time identity resolution forces Exact or Exact Normalized matching, and that fuzzy rules apply later in the next batch run.
- [ ] I can recall the limits for real-time segments (35, no exclusion logic), insights (20, 15 fields, 10 relatedDMOs, sum and count only, Visual Insight Builder only), and data actions (10 per graph).
- [ ] I can describe the licensing difference between Flex Credits and legacy Data Services Credits.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

To prevent query speed and refresh degradation, an architect must monitor the size of the data graph JSON output to ensure it does not exceed what size limit?

- [ ] A. 200 MB
- [ ] B. 50 GB
- [x] **C. 200 KB** ✅
- [ ] D. 10 GB

**Answer:** C

> [!TIP]
>
> **Why:** A real-time data graph that exceeds 200 KB suffers degraded query speeds and refresh times. The MB and GB values are far beyond the documented limit.

### Question 2

Which scenario requires an architect to use real-time processing instead of batch processing?

- [ ] A. Ingesting a massive, 5-petabyte historical transaction log.
- [x] **B. Triggering a targeted discount the exact second a customer abandons a shopping cart.** ✅
- [ ] C. Running a nightly product catalog update from a legacy ERP.
- [ ] D. Calculating a multi-year customer lifetime value (LTV) metric.

**Answer:** B

> [!TIP]
>
> **Why:** Immediate, event-driven actions such as a discount on cart abandonment need millisecond evaluation. The other options are high-volume or historical workloads that suit batch.

### Question 3

What is a strict architectural limitation when creating a real-time insight in Data 360?

- [x] **A. It can only be created using the declarative Visual Insight Builder, and supports sum and count aggregations.** ✅
- [ ] B. It must be processed overnight during a full refresh.
- [ ] C. It strictly requires a fuzzy match rule.
- [ ] D. It must be built on an engagement DMO with a many-to-one (N:1) relationship.

**Answer:** A

> [!TIP]
>
> **Why:** Real-time insights must be authored in the Visual Insight Builder, because programmatic SQL is not supported, and they support only sum and count. They are calculated dynamically, not overnight. Real-time identity resolution uses exact or exact normalized matching, not fuzzy. The N:1 option is a distractor: only relatedDMOs (max 10) must have a direct many-to-one relationship with an existing real-time data graph engagement DMO.

### Question 4

When configuring record caching for a real-time data graph to keep recently active users in the real-time layer, what is the maximum duration a record can be held in the cache?

- [ ] A. 30 days
- [ ] B. 48 hours
- [x] **C. 180 days** ✅
- [ ] D. 365 days

**Answer:** C

> [!TIP]
>
> **Why:** The cache can hold up to 100 million records for up to 180 days. 48 hours is the maximum session length, and 30 days relates to the engagement data age limit.

### Question 5

Which DMO must be used as the primary root object when building a real-time data graph?

- [ ] A. Any Engagement DMO
- [x] **B. The Unified Individual DMO produced by batch identity resolution** ✅
- [ ] C. The Sales Order DMO
- [ ] D. The Product Category DMO

**Answer:** B

> [!TIP]
>
> **Why:** A standard identity resolution ruleset on the Individual object outputs the Unified Individual DMO, which is the root input for the real-time data graph.

### Question 6

A customer's batch identity resolution ruleset uses Fuzzy matching. How does real-time identity resolution behave during a live session?

- [ ] A. It uses the fuzzy rules unchanged.
- [x] **B. It forces Exact or Exact Normalized matching, and the data is unified with the original fuzzy methods in the next scheduled batch run.** ✅
- [ ] C. It skips matching until the next batch run.
- [ ] D. It deletes the fuzzy rules from the ruleset.

**Answer:** B

> [!TIP]
>
> **Why:** For speed, Data 360 overrides batch settings and uses only Exact or Exact Normalized matching in real time. The ruleset is not changed, and the profile data is fully unified using the original match methods in the next batch run.

### Question 7

You add a DMO to a NEW real-time data graph, and the DMO introduces an N:1 relationship (for example, many Sale Order Product records pointing to one Product Category). What happens?

- [ ] A. It works, but only for 30 days.
- [x] **B. The system blocks the selection and displays an error.** ✅
- [ ] C. It is added, but as a read-write field.
- [ ] D. It is supported only if the graph is under 200 KB.

**Answer:** B

> [!TIP]
>
> **Why:** Newly created or edited real-time data graphs do not support N:1 relationships because the upward-pointing structure is incompatible with the real-time layer. Older graphs that already contain N:1 keep running for backward compatibility.

### Question 8

Which statements about real-time segments are true? Select all that apply.

- [x] **A. An org supports a maximum of 35 real-time segments.** ✅
- [x] **B. A segment can include a maximum of one engagement DMO and one streaming event.** ✅
- [ ] C. Exclusion logic is available.
- [x] **D. A segment can include one level of nested segments.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The limits are 35 real-time segments per org, one engagement DMO, one streaming event and one level of nested segments. Exclusion logic is not available in a real-time segment.

### Question 9

A customer has a very strict budget and does not want to consume many Sub-second Real-Time Profiles & Entities entitlements. What can the architect do? Select all that apply.

- [x] **A. Reduce the maximum number of cached records.** ✅
- [x] **B. Reduce the cache duration.** ✅
- [x] **C. Select Disable Record Caching so records stay in the high-speed cache only during the live session.** ✅
- [ ] D. Switch the streaming connector from the Web SDK to batch ingestion to avoid billing.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Billing is based on unique active visitors, so a smaller or shorter cache lowers consumption. Disabling record caching holds a profile only during the live session. Changing the connector type is not a documented cost control for this.

### Question 10

What is the maximum number of real-time data actions you can configure per real-time data graph?

- [ ] A. 5
- [x] **B. 10** ✅
- [ ] C. 20
- [ ] D. 35

**Answer:** B

> [!TIP]
>
> **Why:** Up to 10 real-time data actions per real-time data graph. 20 is the org limit for real-time insights, and 35 is the org limit for real-time segments.

### Question 11

A customer is on Data 360 Flex Credits. Which statement about licensing for real-time capabilities is correct?

- [ ] A. The Sub-Second Real-Time Profile & Entities add-on SKU is still mandatory.
- [x] **B. Real-time data graphs, identity resolution, insights and segments are included with any provisioning SKU at no additional license cost, but usage still consumes Flex Credits.** ✅
- [ ] C. Real-time features are free and consume no credits.
- [ ] D. Real-time features are not available on Flex Credits.

**Answer:** B

> [!TIP]
>
> **Why:** Flex Credits customers do not need the add-on license, but real-time usage still consumes credits through the Data 360 Real-Time Pipeline and Streaming Data Pipeline usage types. Legacy Data Services Credits customers still need the add-on.

### Question 12

Which statements about a real-time insight's field limits are correct?

- [x] **A. An insight can contain a maximum of 15 fields.** ✅
- [x] **B. The root node's primary key is automatically added as a dimension, cannot be removed, and counts toward the 15 fields.** ✅
- [x] **C. An org can have up to 20 real-time insights.** ✅
- [ ] D. Dimensions and measures can be added in the insight without being in the real-time data graph.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The limits are 15 fields per insight, with the root primary key counting as one of them, and 20 insights per org. All dimensions and measures must first be explicitly added to the underlying real-time data graph.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A, B, D |
| 9 | A, B, C |
| 10 | B |
| 11 | B |
| 12 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Architect Real-Time Capabilities](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-real-time-capabilities)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [↪️ Next **2️⃣ Navigate Complex Data Models**](../02-navigate-complex-data-models/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
