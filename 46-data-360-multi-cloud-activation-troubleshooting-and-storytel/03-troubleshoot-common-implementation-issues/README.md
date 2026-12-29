# Troubleshoot Common Implementation Issues

> [!NOTE]
>
> Section 3 of 4 · Module [Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling) · original page: [Troubleshoot Common Implementation Issues](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling/troubleshoot-common-implementation-issues)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to troubleshoot Data 360 pipelines end to end: ingestion errors and connector limits, zero-copy federation timeouts, silent failures in streaming data transforms, identity resolution ruleset limits and conflicts, sandbox connection and Journey Builder activation context errors, and credit consumption monitoring with Digital Wallet. The aim is to know which limit or behavior causes each symptom and which fix applies. The unit takes about 10 minutes.

---
---

[↩️ Back to **Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../README.md) · [⬅️ Previous **2️⃣ Automate Workflows with Flow Builder**](../02-automate-workflows-with-flow-builder/README.md) · [↪️ Next **4️⃣ Validate Your Expertise**](../04-validate-your-expertise/README.md)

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

### 1. Ingestion errors and problem records

- When a data stream hits data quality issues, Data 360 logs the failed rows as problem records in a dedicated problem record Data Lake Object (DLO).
- Query the problem record DLO with Data Explorer or the Query API to see why specific rows failed.
- Problem records are created only for structured ingest connectors, web and mobile app connectors, and ingestion APIs. They are not created for unstructured data connectors or zero-copy federated data.

### 2. CRM and SFTP connector limits

- `OPERATION_TOO_LARGE` on the CRM connector: a CRM entity with more than 100,000 records that is related to another entity makes Data 360 check permissions on every related record. If the integration user lacks access, the query expands and overloads the operation. Fix it by granting Read and View All access to all related objects.
- SFTP streams fail with `STREAM_JOB_STATUS_FAILURE` if an individual file exceeds 500 MB or the total manual extract run exceeds 4.5 GB.
- The SFTP error 'Unable to position the current position from -1 to 0' means you've hit the SFTP server's concurrent connection limit. Stagger data stream schedules by about 30 minutes.

### 3. Zero-copy federation timeouts

- In Bring Your Own Lake (BYOL) architectures, `EXEC_JOB_EXEC_ERR` and timeout errors occur because zero-copy relies on live querying, which adds network latency. If a query pulls more data than the target can handle in one request, the job fails.
- Keep volumes within these boundaries. Amazon Redshift: 234 GB or 1 billion rows. Databricks: 23 GB or 500 million rows. Snowflake: 20 GB or 750 million rows. Google BigQuery: 10 GB or 100 million rows.

### 4. Silent transform failures

- A streaming data transform can drop records without an obvious error, leaving fewer records in the target object than expected.
- The cause is a failed type conversion, for example reading a text source value and writing it to a date target field. The record is dropped.
- Refresh History still reports the record as successfully processed. Validate source data types to prevent silent data loss.

### 5. Identity resolution ruleset troubleshooting

- Start with the ruleset's consolidation rate, which shows how successfully the match rules combined profiles.
- 50,000 profile limit: identity resolution can't combine more than 50,000 records into one unified profile. Larger clusters are split. This usually comes from poor data quality or overly broad match rules.
- 15 KB record limit: the maximum size of an input record (the primary DMO plus all corresponding contact point DMOs). Larger records are dropped during matching.
- 500 character limit: the combined characters of all values in all fields in a single match rule can't exceed 500. Longer values are truncated, which causes incorrect mismatches.
- Use Calculated Insights to investigate. A Summary by Source insight shows unique contact points per data source. An Outlier Unified Profiles insight finds profiles that merged too many records.

### 6. Identity resolution conflicts

- Identical keys: every contact point record is expected to have a unique combination of record ID, data source ID, data source object ID, and key qualifier. If several records share the same combination, the process arbitrarily picks the first one and skips the rest. Groom data at the source or use data transforms to remove duplicates.
- Null strings: if the literal string 'null' appears in contact point fields such as Email Address, Phone Number, or Advertiser ID, that contact point is skipped during matching.
- If 'null' is entered in a custom field used for match rules, or in any field on the ruleset's primary DMO, it is automatically converted to an empty string.

### 7. Sandbox and activation errors

- When a sandbox is created, Data 360 connections copy over from production in an inactive state. You must manually activate all connections in the sandbox before data flows.
- If an audience-based journey uses the Unified Individual portion of the data foundation but a journey decision split looks up a source-specific Individual ID, the lookup can't be resolved and the user exits the journey.
- Make journey lookups use the Individual or Unified Individual context that matches the activated segment.

### 8. Digital Wallet consumption monitoring

- Digital Wallet is a free account management tool with near real-time usage data across active contracts.
- Orgs that purchased or renewed their Data 360 license before or after February 24, 2026 are tracked in either Data Services credits or Flex Credits, so first identify which type your org consumes.
- Use Data 360 Reportable Resource References, which are standard usage tags, in custom reports to filter and sort consumption by the feature that generated it. This helps find inefficient transforms or identity resolution rulesets processing unexpectedly high volumes.
- You can't monitor consumption from within a sandbox. Consumption cards are tied to production orgs, so view sandbox consumption on the Digital Wallet Consumption Cards tab in production.
- After making changes, keep reviewing usage over time to confirm the fix worked.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Problem record DLO | A Data Lake Object that stores rows that failed ingestion, queryable through Data Explorer or the Query API. |
| OPERATION_TOO_LARGE | CRM connector error caused by permission checks on related records for entities over 100,000 records. Fix by granting Read and View All on related objects. |
| STREAM_JOB_STATUS_FAILURE | SFTP stream failure raised when a file exceeds 500 MB or a manual extract run exceeds 4.5 GB. |
| EXEC_JOB_EXEC_ERR | Error seen in zero-copy (BYOL) federation, often caused by timeouts when a query pulls too much data. |
| Zero-copy federation (BYOL) | Bring Your Own Lake approach that queries external data platforms live instead of copying data, which introduces network latency. |
| Streaming data transform | A transform that normalizes data after ingestion and before mapping. Type conversion failures can silently drop records. |
| Consolidation rate | A measure of how successfully an identity resolution ruleset's match rules combined profiles. |
| Calculated Insight | A metric-style query used here to analyze identity resolution results, for example Summary by Source or Outlier Unified Profiles. |
| Key qualifier | One of four fields (with record ID, data source ID, data source object ID) that must form a unique combination per contact point record. |
| Digital Wallet | A free account management tool giving near real-time credit usage data across active contracts. |
| Reportable Resource References | Standard usage tags for building custom reports that filter and sort consumption by feature. |
| Activation context | Whether a journey uses the Individual or Unified Individual portion of the data foundation. Lookups must match the activated segment. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name which connectors produce problem records and which don't, and how to query them.
- [ ] Recall the CRM `OPERATION_TOO_LARGE` cause (over 100,000 related records) and its fix.
- [ ] Recall the SFTP limits (500 MB per file, 4.5 GB per run) and the 30-minute stagger fix for concurrent connections.
- [ ] Memorize the zero-copy limits for Redshift, Databricks, Snowflake, and BigQuery.
- [ ] Explain why type conversion failures in streaming transforms are silent.
- [ ] State the identity resolution limits: 50,000 profiles, 15 KB records, 500 characters per match rule.
- [ ] Describe identical keys and 'null' string behavior in identity resolution.
- [ ] Use Calculated Insights (Summary by Source, Outlier Unified Profiles) to diagnose rulesets.
- [ ] Remember that sandbox connections arrive inactive and must be manually activated.
- [ ] Match journey lookup context to the activated segment.
- [ ] Explain how Digital Wallet and Reportable Resource References help find consumption drains, and that sandbox usage is viewed in production.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why might an SFTP data stream throw an “Unable to position the current position from -1 to 0” error?

- [ ] A. The individual file size exceeded 4.5 GB
- [x] **B. Multiple data streams attempted to connect simultaneously, which exceeded the server's concurrent connection limit** ✅
- [ ] C. The data stream attempted to ingest unstructured audio files
- [ ] D. The CRM integration user lacked View All access on a related object

**Answer:** B

> [!TIP]
>
> **Why:** This error means the SFTP server's concurrent connection limit was reached. The fix is to stagger stream schedules by about 30 minutes. File size limits (500 MB per file, 4.5 GB per manual run) cause `STREAM_JOB_STATUS_FAILURE` instead, and the CRM permission issue is a different connector's error.

### Question 2

What is the maximum data volume boundary an architect must enforce to prevent timeout errors when federating data from Snowflake?

- [ ] A. 234 GB or 1 billion rows
- [ ] B. 10 GB or 100 million rows
- [x] **C. 20 GB or 750 million rows** ✅
- [ ] D. 23 GB or 500 million rows

**Answer:** C

> [!TIP]
>
> **Why:** Snowflake must be kept within 20 GB or 750 million rows. 234 GB/1 billion rows is Amazon Redshift, 10 GB/100 million rows is Google BigQuery, and 23 GB/500 million rows is Databricks.

### Question 3

What happens during the identity resolution matching process if a single input record exceeds 15 KB in size?

- [ ] A. The record is split into two separate 7.5 KB unified profiles.
- [ ] B. The record successfully processes but triggers a warning in the Refresh History.
- [ ] C. The record is physically moved to an external AWS S3 problem record bucket.
- [x] **D. The record is not considered for unification and is dropped during matching.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Input records larger than 15 KB (the primary DMO plus all its contact point DMOs) are dropped during matching and not considered for unification. The other options describe behaviors that don't exist.

### Question 4

A streaming data transform reads a text value and writes it to a date field. Fewer records than expected appear in the target, and Refresh History shows success. What is the most likely cause?

- [ ] A. The problem record DLO is full
- [x] **B. A failed type conversion silently dropped the records** ✅
- [ ] C. The SFTP concurrent connection limit was reached
- [ ] D. The sandbox connection is inactive

**Answer:** B

> [!TIP]
>
> **Why:** Type conversion failures in streaming transforms drop records silently, while Refresh History still reports them as processed. Validate source data types.

### Question 5

For which ingestion sources are problem record DLOs created? Select all that apply.

- [x] **A. Structured ingest connectors** ✅
- [x] **B. Web and mobile app connectors** ✅
- [x] **C. Ingestion APIs** ✅
- [ ] D. Zero-copy federated data
- [ ] E. Unstructured data connectors

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Problem records are generated only for structured ingest connectors, web and mobile app connectors, and ingestion APIs. They are not created for unstructured connectors or zero-copy federated data.

### Question 6

A CRM connector stream returns `OPERATION_TOO_LARGE` for an entity with over 100,000 records related to another entity. What should you do?

- [ ] A. Reduce the SFTP file size to under 500 MB
- [x] **B. Grant the integration user Read and View All access to all related objects** ✅
- [ ] C. Stagger the data stream schedules by 30 minutes
- [ ] D. Convert the stream to zero-copy federation

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 checks permissions on every related record. Without proper access the query expands and overloads the operation. Granting Read and View All on all related objects resolves it.

### Question 7

Contact point records share the same record ID, data source ID, data source object ID, and key qualifier. What does identity resolution do?

- [ ] A. Merges them into one record automatically
- [x] **B. Arbitrarily selects the first record found and skips the rest** ✅
- [ ] C. Drops the whole cluster
- [ ] D. Converts the key qualifier to an empty string

**Answer:** B

> [!TIP]
>
> **Why:** With identical keys, the process picks the first contact point record it finds and skips the others. Groom data at the source or use data transforms to remove duplicates.

### Question 8

After a sandbox is created, data isn't flowing from Data 360 connections. What is the most likely reason?

- [x] **A. Connections copied from production are inactive and must be manually activated** ✅
- [ ] B. Connections are deleted when a sandbox is created
- [ ] C. Sandboxes can't use Data 360 connections
- [ ] D. Sandbox consumption has exceeded the Digital Wallet limit

**Answer:** A

> [!TIP]
>
> **Why:** Connections copy over from production in an inactive state, so you must manually activate them in the sandbox.

### Question 9

Users exit an audience-based journey at a decision split. The journey uses the Unified Individual portion of the data foundation, but the split looks up a source-specific Individual ID. What is the fix?

- [ ] A. Increase the 50,000 profile limit
- [x] **B. Use a lookup whose Individual or Unified Individual context matches the activated segment** ✅
- [ ] C. Activate the sandbox connections
- [ ] D. Truncate match rule values to 500 characters

**Answer:** B

> [!TIP]
>
> **Why:** The system can't resolve a source-specific Individual ID lookup in a Unified Individual context, so users exit. The lookup context must match the activated segment.

### Question 10

Where can you view sandbox credit consumption data in Digital Wallet?

- [ ] A. Inside the sandbox on its own Digital Wallet
- [x] **B. On the Digital Wallet Consumption Cards tab in the production org** ✅
- [ ] C. Only through the problem record DLO
- [ ] D. In Journey Builder

**Answer:** B

> [!TIP]
>
> **Why:** Consumption cards are tied to production orgs, so you can't monitor consumption from within a sandbox. Sandbox data appears on the Consumption Cards tab in production.

### Question 11

Which are identity resolution limits that cause records to be skipped, split, or truncated? Select all that apply.

- [x] **A. Clusters over 50,000 records are split** ✅
- [x] **B. Input records over 15 KB are dropped** ✅
- [x] **C. Combined match rule field values over 500 characters are truncated** ✅
- [ ] D. Match rules limited to 10 fields
- [ ] E. Input records must be under 1 KB

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The documented limits are 50,000 records per unified profile, 15 KB per input record, and 500 combined characters per match rule. The other two options are invented.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | D |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |
| 11 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Troubleshoot Common Implementation Issues](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling/troubleshoot-common-implementation-issues)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling**](../README.md) · [⬅️ Previous **2️⃣ Automate Workflows with Flow Builder**](../02-automate-workflows-with-flow-builder/README.md) · [↪️ Next **4️⃣ Validate Your Expertise**](../04-validate-your-expertise/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
