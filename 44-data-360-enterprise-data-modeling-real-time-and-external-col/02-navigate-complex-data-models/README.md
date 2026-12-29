# Navigate Complex Data Models

> [!NOTE]
>
> Section 2 of 5 · Module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · original page: [Navigate Complex Data Models](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/navigate-complex-data-models)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers three advanced Data 360 data modeling topics. First, how marking a Root Key metadata indicator on an indirectly related child DMO lets a data graph refresh without multi-step lookups. Second, how data graphs are secured by tag-based controls (tag propagation) instead of row-level security. Third, how 1:N related attributes are packaged as a JSON block in a data extension field when you activate a segment, plus the limits to design within. It takes about 10 minutes.

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **1️⃣ Architect Real-Time Capabilities**](../01-architect-real-time-capabilities/README.md) · [↪️ Next **3️⃣ Architect Data Clean Rooms**](../03-architect-data-clean-rooms/README.md)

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

### 1. Optimize Computation with Root Keys

- A root key is the main identifier and initial access point for data retrieval in a data graph. It is the primary key of the primary DMO.
- Adding a root key metadata indicator to objects simplifies computation. Data 360 identifies and uses the root key in incoming data, which eliminates unnecessary lookups during refresh runs.
- Standard data graphs can use any Profile category DMO as the primary root object. Real-time data graphs must be rooted in the Unified Individual DMO to power cross-channel identity resolution.
- An Individual is a specific person profile from a single external system. A Unified Individual is an aggregate of those profiles based on identity resolution rules.
- Use Unified Individual for an aggregated enterprise view. Use the standard Individual DMO as the root when you only need one source system's data.
- A data graph holds the primary DMO at the root plus related objects nested up to 5 levels deep. An indirectly related DMO sits at Level 2 or deeper and connects to the primary DMO through another object.

### 2. Root key example: nested sales data

- Example hierarchy: Individual is Level 0 (root key is Individual ID). Sales Order is Level 1 and links to Individual via Individual ID. Sales Order Product is Level 2 and links to Sales Order via Order ID.
- The Sales Order Product source rows also contain the Individual ID, even though the graph relationship runs only to Sales Order.
- Without the root key indicator (legacy method), a new Sales Order Product forces a multi-step lookup. The system finds the Sales Order, then finds the Individual ID from that order, to work out which customer's graph to refresh.
- With the indicator (optimized method), you edit the data graph, go to the Sales Order Product DMO (the one not directly related to the primary DMO), and manually select its embedded Individual ID field as the Root Key.
- Data 360 then reads the root key from the incoming data and knows which customer's graph to refresh. It skips traversing the relationship chain.
- This supports Agentforce, where an agent can ground itself in a full customer 360 in milliseconds.

### 3. Secure Data Graphs with Tag Propagation

- Standard row-level security (RLS) policies on participating DMOs are not automatically enforced in data graphs.
- Data graphs enforce access only through tag-based controls on the fields projected into the graph.
- Tags are metadata labels such as Confidential or PII. They classify data and enforce Attribute-Based Access Control (ABAC) policies.
- When a data graph is created, tags from all source DMOs, calculated insight objects (CIOs), and projected fields are copied to the data graph records.
- Example: an RLS policy limiting regional managers to their territory's Sales Order records is ignored by the graph. A Confidential tag on the Sales Order DMO or on specific projected fields is copied to the graph and enforced.
- Enforcement is granular. Restricted DMOs and fields are masked or excluded, and authorized ones stay visible.
- CIOs are the exception and work all-or-none. If a user lacks access to even one field of a CIO, the whole CIO node is hidden.
- A tag added to a DMO after the graph was created does not propagate automatically. You must propagate it manually so the graph stays secure.

### 4. Format Related Attributes in Activation

- Activation publishes segments to external systems. Marketers often personalize with 1:N related attributes, such as a list of recent purchases or policies.
- A relational data extension cannot hold multiple records in one cell. Data 360 therefore packages 1:N related attributes into a JSON code block in a single data extension field.
- That field is automatically named after the API name of the related attribute's main DMO.
- You do not need to flatten the data into many columns. In Marketing Cloud Engagement, developers can parse the JSON with Server-Side JavaScript (SSJS) or AMPscript to personalize messages.
- Limits: at most 300 related attributes across no more than 4 DMOs in the same path, and at most 5 levels away from the Activation Membership DMO.
- A segment that uses related attributes can have at most 150 million records.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Root key | The main identifier and initial access point for data retrieval in a data graph. It is the primary key of the primary DMO. |
| Root Key metadata indicator | A setting on an indirectly related DMO that marks a field, such as an embedded Individual ID, as the root key. It lets Data 360 find the affected graph without extra lookups. |
| Directly related DMO | A DMO that connects straight to the primary DMO, such as Sales Order to Individual. |
| Indirectly related DMO | A DMO further down the hierarchy (Level 2 or deeper) that connects to the primary DMO through another object. |
| Individual | A profile of one person from a single external system. |
| Unified Individual | An aggregate of separate Individual profiles, grouped by identity resolution rules. |
| Row-level security (RLS) | Record-level access policies on DMOs. They are not automatically enforced in data graphs. |
| Tag-based controls | Metadata labels such as Confidential or PII, used for ABAC policies. They are how data graphs enforce access. |
| Attribute-Based Access Control (ABAC) | An access model that decides access from attributes or tags on the data. |
| Calculated Insight Object (CIO) | An object holding calculated insights. In a data graph it is hidden entirely if a user lacks access to any one of its fields. |
| Tag propagation | Copying tags from source DMOs, CIOs, and projected fields to data graph records. Tags added after graph creation must be propagated manually. |
| Activation | Publishing segments to external systems. |
| 1:N related attributes | Attributes from a one-to-many related DMO, such as a customer's recent purchases. They are packaged as JSON on activation. |
| Activation Membership DMO | The DMO from which related-attribute levels are counted, up to a maximum of 5 levels. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a root key and explain what the Root Key metadata indicator does.
- [ ] I can contrast the legacy multi-step lookup with the optimized root key method.
- [ ] I know where to set the root key (the indirectly related DMO) and which field to pick.
- [ ] I can explain when to use Individual versus Unified Individual as the root.
- [ ] I know that data graphs can nest related objects up to 5 levels deep.
- [ ] I know that RLS is not automatically enforced and that tag-based controls are used instead.
- [ ] I remember that CIOs are all-or-none, while other DMOs and fields are enforced granularly.
- [ ] I know that tags added after graph creation need manual propagation.
- [ ] I can explain how 1:N related attributes are packaged as JSON and parsed with SSJS or AMPscript.
- [ ] I can recall the activation limits: 300 attributes, 4 DMOs in a path, 5 levels, and 150 million records.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does adding a Root Key metadata indicator to a child DMO improve data graph performance?

- [ ] A. It permanently moves the data into an external Snowflake data lake.
- [x] **B. It simplifies computation by identifying and using the root key in incoming data, eliminating unnecessary lookups during refresh runs.** ✅
- [ ] C. It automatically masks PII fields during computation.
- [ ] D. It bypasses Data Model Objects (DMOs) entirely and queries raw Data Lake Objects (DLOs) directly.

**Answer:** B

> [!TIP]
>
> **Why:** The indicator lets Data 360 read the root key straight from incoming data, so it skips the lookups up the relationship chain. It does not move data, mask fields (that is tag-based security), or bypass DMOs.

### Question 2

What happens if a new security tag is added to a DMO after a data graph containing that DMO has already been created?

- [x] **A. The tag does not automatically propagate to the data graph, and manual propagation is required.** ✅
- [ ] B. The data graph is automatically deleted.
- [ ] C. The tag automatically propagates to all related DMOs and updates the data graph instantly.
- [ ] D. The data graph switches to batch processing mode.

**Answer:** A

> [!TIP]
>
> **Why:** Tags are copied when the graph is created. Later tags are not propagated automatically, so you must propagate them manually to keep the graph secure.

### Question 3

How does Data 360 format a 1:N Related Attribute (such as a list of a customer's recent purchases) when publishing it to a downstream destination like Marketing Cloud Engagement?

- [x] **A. It packages the data into a JSON code block that can be parsed downstream using SSJS or AMPscript.** ✅
- [ ] B. It flattens the data by creating hundreds of individual flat columns.
- [ ] C. It creates a brand new Data Extension for every individual purchase.
- [ ] D. It permanently masks the data using dynamic data policies.

**Answer:** A

> [!TIP]
>
> **Why:** 1:N related attributes are packaged as JSON in a single data extension field. Developers parse it with SSJS or AMPscript. Data 360 does not flatten them into many columns or create a data extension per record.

### Question 4

In the nested sales example, on which DMO do you manually set the Root Key, and which field do you select?

- [ ] A. Individual, using Order ID
- [x] **B. Sales Order Product, using its embedded Individual ID** ✅
- [ ] C. Sales Order, using Order ID
- [ ] D. Unified Individual, using Sales Order Product ID

**Answer:** B

> [!TIP]
>
> **Why:** You set the root key on the indirectly related Sales Order Product DMO and choose its embedded Individual ID field. That identifies the customer's graph directly.

### Question 5

Which statement about row-level security (RLS) and data graphs is correct?

- [ ] A. RLS policies on participating DMOs are automatically enforced in data graphs.
- [x] **B. RLS policies are not automatically enforced. Data graphs enforce access through tag-based controls on projected fields.** ✅
- [ ] C. Data graphs enforce access only through profile permission sets.
- [ ] D. RLS applies only to CIOs in a data graph.

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that standard RLS on participating DMOs is not automatically enforced. Tags on projected fields are the enforcement mechanism.

### Question 6

A user lacks access to one field of a Calculated Insight Object (CIO) in a data graph. What do they see?

- [ ] A. Only the restricted field is masked and the rest of the CIO is visible.
- [x] **B. The entire CIO node is hidden from the response.** ✅
- [ ] C. The whole data graph is hidden.
- [ ] D. The CIO is shown but its values are nulled.

**Answer:** B

> [!TIP]
>
> **Why:** CIOs work all-or-none. Losing access to even one field hides the whole CIO node. Regular DMOs and fields are enforced at a granular level.

### Question 7

Which are valid limits for related attributes in an activation? (Select all that apply.)

- [x] **A. A maximum of 300 related attributes** ✅
- [x] **B. No more than 4 DMOs in the same path** ✅
- [x] **C. A maximum of 5 levels from the Activation Membership DMO** ✅
- [x] **D. A maximum of 150 million records in a segment using related attributes** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four limits come from the unit: 300 related attributes, up to 4 DMOs in the same path, 5 levels from the Activation Membership DMO, and 150 million records in the segment.

### Question 8

What is the name of the data extension field that holds the JSON for a 1:N related attribute?

- [ ] A. It is always called RelatedAttributes.
- [x] **B. It is named after the API name of the related attribute's main DMO.** ✅
- [ ] C. It is named after the segment.
- [ ] D. It is named after the Individual ID.

**Answer:** B

> [!TIP]
>
> **Why:** The field is automatically named after the API name of the related attribute's main DMO.

### Question 9

Which DMOs can be the primary root of a standard data graph, compared with a real-time data graph?

- [x] **A. Standard: any Profile category DMO. Real-time: Unified Individual.** ✅
- [ ] B. Standard: only Unified Individual. Real-time: any Profile DMO.
- [ ] C. Both: only Individual.
- [ ] D. Both: any Engagement category DMO.

**Answer:** A

> [!TIP]
>
> **Why:** Standard data graphs can use any Profile category DMO as the root, including Individual. Real-time data graphs must be rooted in Unified Individual for cross-channel identity resolution.

### Question 10

What do data graphs copy to the graph records when they are created?

- [ ] A. Only RLS policies from the DMOs
- [x] **B. Tags from source DMOs, CIOs, and projected fields** ✅
- [ ] C. Only tags from the primary DMO
- [ ] D. Permission sets from the data space

**Answer:** B

> [!TIP]
>
> **Why:** On creation, tags from all source DMOs, CIOs, and projected fields are copied to the data graph records, and they drive enforcement.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, C, D |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Navigate Complex Data Models](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/navigate-complex-data-models)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **1️⃣ Architect Real-Time Capabilities**](../01-architect-real-time-capabilities/README.md) · [↪️ Next **3️⃣ Architect Data Clean Rooms**](../03-architect-data-clean-rooms/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
