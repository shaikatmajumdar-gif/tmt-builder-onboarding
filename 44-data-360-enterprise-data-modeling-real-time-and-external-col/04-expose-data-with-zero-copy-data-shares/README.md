# Expose Data with Zero-Copy Data Shares

> [!NOTE]
>
> Section 4 of 5 · Module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · original page: [Expose Data with Zero-Copy Data Shares](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/expose-data-with-zero-copy-data-shares)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data Shares let Data 360 expose data to external platforms such as Snowflake, Databricks and Amazon Redshift without copying it. You learn what a Data Share contains, the platform limits to design around (100 data shares, 20 targets, 250 objects per share), how network authentication differs between Snowflake and Redshift, and how external queries are billed. You also learn how to remove the compute cost by keeping the target and Data 360 on the same cloud (AWS) and in the same region.

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **3️⃣ Architect Data Clean Rooms**](../03-architect-data-clean-rooms/README.md) · [↪️ Next **5️⃣ Architect Zero Copy Integrations**](../05-architect-zero-copy-integrations/README.md)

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

### 1. What a Data Share is

- A Data Share is a secure collection of data lake objects (DLOs), data model objects (DMOs) and calculated insight objects (CIOs).
- External systems query the shared objects without any data being moved out of Data 360. This is zero-copy.
- Example: a marketing audience segment materialized into a DMO can be exposed to Snowflake, Databricks or Amazon Redshift.
- Benefits: no complex or fragile ETL pipelines, and external platforms always query a single source of truth.

### 2. Scale and volume limits

- A single Data 360 org supports a maximum of 100 data shares.
- A single org supports a maximum of 20 data share targets. Salesforce Data 360 targets are excluded from this count.
- Each data share can contain a maximum of 250 objects.
- Strategic implication: don't expose raw DLOs 1:1 if you have thousands of source tables. Use the harmonization layer to combine data into refined, normalized DMOs or aggregated Calculated Insights, then share those consolidated objects to stay well under 250.

### 3. Network authentication by target

- Snowflake, new implementations: create a Snowflake V2 data share target using the Enrollment ID generated in Snowflake. Migrate any legacy targets to Snowflake V2.
- Legacy Snowflake targets can no longer be created. They used Snowflake Secure Data Sharing (SDS). They required Private Connect for Data 360, or temporarily allowlisting Data 360 public IP addresses so Data 360 could reach the OAuth API endpoints.
- Salesforce Private Connect is a separate product and isn't compatible with Data 360.
- Amazon Redshift: its Data Share implementation does not require Private Connect for Data 360.

### 4. Billing and cost optimization

- External queries consume Data Services credits under the Data Federation or Sharing Rows Accessed usage type. Under the Flex Credits model they consume Flex Credits under the Data 360 Zero Copy Sharing-Out usage type. Which applies depends on the customer's licensing model.
- Usage is based on the number of rows returned to fulfill the external query, not the total rows stored. It depends on how the query is structured.
- The Data Federation or Sharing Rows Accessed usage type applies only to cross-cloud and cross-region queries.
- If the Data Share target and Data 360 are on the same cloud (AWS) and in the same region, no credits are consumed for rows accessed.
- For legacy Snowflake targets that used Private Connect for Data 360, about 1 credit was consumed only at initial target creation. No further Private Connect credits were consumed, regardless of data volume.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Share | A secure collection of DLOs, DMOs and CIOs that lets external systems query Data 360 data without moving it. |
| Zero copy | Accessing data in place without replicating it or building ETL pipelines. |
| DLO | Data lake object, a storage object in Data 360. |
| DMO | Data model object, a harmonized object in the Data 360 data model. |
| CIO | Calculated insight object, an aggregated or calculated metric object. |
| Data share target | The external destination, such as Snowflake or Redshift, that receives access to a Data Share. An org supports up to 20, excluding Salesforce Data 360 targets. |
| Snowflake V2 data share target | The target type used for new Snowflake implementations. It is created with the Enrollment ID generated in Snowflake. |
| Private Connect for Data 360 | The private connectivity option that legacy Snowflake SDS targets required. It is separate from, and not compatible with, Salesforce Private Connect. |
| Data Federation or Sharing Rows Accessed | A usage type billed in Data Services credits, based on rows returned for external queries. It applies only to cross-cloud and cross-region queries. |
| Data 360 Zero Copy Sharing-Out | The usage type under which Flex Credits are consumed for external data share queries. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three object types a Data Share can contain: DLOs, DMOs and CIOs.
- [ ] Recall the limits: 100 data shares, 20 targets (excluding Data 360 targets), 250 objects per share.
- [ ] Explain why you consolidate into DMOs or CIOs rather than sharing raw DLOs 1:1.
- [ ] Know that new Snowflake targets use Snowflake V2 with an Enrollment ID.
- [ ] Know that legacy Snowflake targets needed Private Connect for Data 360 or temporary IP allowlisting.
- [ ] Know that Redshift doesn't require Private Connect for Data 360.
- [ ] Explain that billing is based on rows returned, not rows stored.
- [ ] Know that same cloud (AWS) plus same region means no rows-accessed credits.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Data 360 objects can be securely exposed to an external platform via a Data Share?

- [ ] A. Only standard Data Lake Objects (DLOs).
- [ ] B. Unstructured Data Lake Objects (UDLOs) and Search Indexes.
- [x] **C. Data Lake Objects (DLOs), Data Model Objects (DMOs), and Calculated Insight Objects (CIOs).** ✅
- [ ] D. Only Real-Time Data Graphs.

**Answer:** C

> [!TIP]
>
> **Why:** A Data Share is a collection of DLOs, DMOs and CIOs. It is not limited to DLOs, and the source doesn't list UDLOs, Search Indexes or Real-Time Data Graphs.

### Question 2

When architecting a Data Share solution, what is the strict platform limit for the number of objects you can expose in a single data share?

- [ ] A. 100 objects
- [x] **B. 250 objects** ✅
- [ ] C. 500 objects
- [ ] D. Unlimited objects

**Answer:** B

> [!TIP]
>
> **Why:** Each data share supports a maximum of 250 objects. The 100 figure is the maximum number of data shares per org.

### Question 3

How can an architect eliminate the credit consumption associated with the Data Federation or Sharing Rows Accessed usage type for an external data share?

- [ ] A. By limiting the Data Share to a maximum of 250 objects.
- [ ] B. By using a Customer Data Platform license instead of a Data 360 license.
- [ ] C. By ensuring the Data Share is executed using a batch data pipeline during off-peak hours.
- [x] **D. By ensuring the Data Share target and Data 360 are hosted on the same cloud and within the same region.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The usage type applies only to cross-cloud and cross-region queries. With the target and Data 360 on the same cloud (AWS) and in the same region, no rows-accessed credits are consumed. The other options don't affect billing.

### Question 4

What is the maximum number of data shares a single Data 360 org supports?

- [ ] A. 20
- [x] **B. 100** ✅
- [ ] C. 250
- [ ] D. 1,000

**Answer:** B

> [!TIP]
>
> **Why:** An org supports 100 data shares. 20 is the target limit and 250 is the per-share object limit.

### Question 5

How do you create a new Snowflake data share target?

- [x] **A. Create a Snowflake V2 target using the Enrollment ID generated in Snowflake.** ✅
- [ ] B. Create a legacy SDS target and allowlist public IPs.
- [ ] C. Use Salesforce Private Connect.
- [ ] D. Export the DMO to CSV and load it into Snowflake.

**Answer:** A

> [!TIP]
>
> **Why:** New implementations use Snowflake V2 with an Enrollment ID. Legacy targets can no longer be created, and Salesforce Private Connect isn't compatible with Data 360.

### Question 6

Which statements about network requirements are true?

- [x] **A. Redshift data shares don't require Private Connect for Data 360.** ✅
- [x] **B. Legacy Snowflake SDS targets required Private Connect for Data 360 or temporary allowlisting of Data 360 public IPs.** ✅
- [ ] C. Salesforce Private Connect is compatible with Data 360.
- [ ] D. All targets require allowlisting permanently.

**Answer:** A, B

> [!TIP]
>
> **Why:** Redshift doesn't need Private Connect for Data 360. Legacy Snowflake needed it or temporary IP allowlisting. Salesforce Private Connect is a separate product and not compatible with Data 360.

### Question 7

What is external-query usage under the Data Federation or Sharing Rows Accessed usage type based on?

- [ ] A. The total number of rows stored in the source object
- [x] **B. The number of rows returned to fulfill the external request** ✅
- [ ] C. The number of objects in the data share
- [ ] D. The number of data share targets

**Answer:** B

> [!TIP]
>
> **Why:** Usage depends on rows returned for the query, so it is almost never equal to the total stored rows.

### Question 8

You have thousands of source tables to share with a partner. What is the recommended approach?

- [ ] A. Share every raw DLO 1:1 across several shares.
- [x] **B. Harmonize into refined DMOs or aggregated Calculated Insights and share those.** ✅
- [ ] C. Increase the 250-object limit through settings.
- [ ] D. Copy the data to the partner with ETL.

**Answer:** B

> [!TIP]
>
> **Why:** Consolidating via the harmonization layer keeps you well below the 250-object limit and avoids ETL. The limit is a hard limit that you can't change.

### Question 9

Under which usage type are Flex Credits consumed for external data share queries?

- [x] **A. Data 360 Zero Copy Sharing-Out** ✅
- [ ] B. Data Federation or Sharing Rows Accessed
- [ ] C. Private Connect
- [ ] D. Streaming Data Pipeline

**Answer:** A

> [!TIP]
>
> **Why:** Flex Credits are consumed under the Data 360 Zero Copy Sharing-Out usage type. Data Services credits apply under the Data Federation or Sharing Rows Accessed usage type.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | D |
| 4 | B |
| 5 | A |
| 6 | A, B |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Expose Data with Zero-Copy Data Shares](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/expose-data-with-zero-copy-data-shares)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **3️⃣ Architect Data Clean Rooms**](../03-architect-data-clean-rooms/README.md) · [↪️ Next **5️⃣ Architect Zero Copy Integrations**](../05-architect-zero-copy-integrations/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
