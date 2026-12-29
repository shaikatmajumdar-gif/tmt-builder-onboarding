# Architect Data Clean Rooms

> [!NOTE]
>
> Section 3 of 5 · Module [Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration) · original page: [Architect Data Clean Rooms](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-data-clean-rooms)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 clean rooms move from the traditional centralized model to a zero-copy, federated model. A clean room is an execution and governance layer on top of your existing data architecture. It intercepts each query, enforces privacy policies at execution time, and returns only approved, aggregated outputs. The unit covers the prerequisites you must build before provisioning (zero-copy connections, Unified Individuals, Data Spaces) and the provisioning steps. It then covers the Privacy-Enhancing Technologies (PETs): SHA-256 hashing with private joins, aggregation thresholds, and query rate limits. It also covers the Immutable Audit Trail, AI governance with the Einstein Trust Layer, and industry use cases in retail/CPG, financial services, and healthcare and life sciences.

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **2️⃣ Navigate Complex Data Models**](../02-navigate-complex-data-models/README.md) · [↪️ Next **4️⃣ Expose Data with Zero-Copy Data Shares**](../04-expose-data-with-zero-copy-data-shares/README.md)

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

### 1. Centralized vs. federated architectures

- Early clean rooms were centralized. Every participant physically copied and transferred data into a neutral third-party environment. This increased latency and storage costs and created compliance complexity, because owners gave up direct custody of sensitive data.
- Data 360 uses a distributed, federated model. Data stays in the owner's environment, and analytics run in place through federated queries.
- The clean room acts as a governance layer. It intercepts each query, enforces privacy policies at execution time, and returns only approved, aggregated outputs.
- Built on Hyperforce, Data 360 operationalizes a zero-copy model for cross-cloud collaboration without the risk surface of data replication.
- Data 360 has native interoperability with AWS Clean Rooms. You can collaborate with partners on AWS without migrating data into Salesforce-managed storage.

### 2. Prerequisites before provisioning

- Data 360 does not automatically create zero-copy connections or Data Spaces during clean room setup. You must prepare them beforehand.
- Establish connections: configure data streams with zero-copy connectors (such as Snowflake) with acceleration enabled. Clean rooms support accelerated data streams only. File federation and live-query data federation are not supported.
- Harmonize and unify: map data to the Customer 360 Data Model and configure Identity Resolution to create Unified Individuals. Unified Individuals are the primary matching surface, so higher identity resolution accuracy means higher overlap rates with partners.
- Create logical boundaries: manually configure Data Spaces to match regulatory, geographic, or partnership boundaries.

### 3. Clean room provisioning

- Scope the clean room objects to a predefined Data Space. Only datasets mapped to that space are visible, which isolates the environment logically.
- Establish secure connectivity in one of two ways. Deploy a clean room package from AgentExchange (required for AWS Clean Rooms providers). Or add a trusted Data 360 provider's Enterprise Edition home org to your Data Cloud Org Allowlist.
- For specialized cases, configure scoped AWS IAM authentication for Clean Room Activation S3 delivery, or Snowflake trust relationships for identity boost.
- Apply Salesforce-provided or custom collaboration templates. They define the approved SQL queries, privacy rules, and metadata attributes.
- Close the insight-to-action gap with a Golden Path. Connect clean room outputs natively to downstream activation systems such as Marketing Cloud from the start, so results do not stall in dashboards.
- Monitor zero-copy consumption. Execution still happens at the source, and queries are billed on execution complexity and rows processed. Configure Digital Wallet alerts at 50%, 75%, and 90% thresholds, and manage query patterns and join selectivity to control cost.

### 4. Privacy-Enhancing Technologies (PETs)

- In a federated architecture, the main risk moves from data storage to data computation. Leakage can come from differencing attacks (overlapping queries) or from analysis of very small populations.
- PETs are embedded in the execution layer as mandatory, system-level controls.
- Secure identifier alignment: both parties hash identifiers (such as emails) with SHA-256 before the data enters the clean room. A private join aligns the hashed values and finds the overlap without exposing raw PII.
- Aggregation thresholds: non-overridable minimums, for example 100 records per output. Results below the threshold, such as a count of 3, are suppressed to prevent re-identification of small segments.
- Query rate limits: no more than 100 queries in a 24-hour period. This stops users from running repeated queries, for example excluding one person each time, to infer individual details (differencing attacks).

### 5. Execution-time trust and Immutable Audit Trail

- Trust is an architectural outcome enforced during execution. It is not assumed beforehand through legal contracts.
- The Immutable Audit Trail is a dedicated DMO that serves as a zero-tamper record. It captures the requester identity, timestamp, query logic, and the privacy policies applied to results, such as aggregation thresholds.
- No participant can alter or delete it, so it gives regulators a single, defensible version of truth.

### 6. AI governance with the Einstein Trust Layer

- The Einstein Trust Layer acts as an architectural airlock between sensitive enterprise data and external LLMs.
- It enforces zero data retention. Model providers cannot store prompts or responses for training.
- It scans inputs and outputs for toxic language and applies dynamic PII masking based on the data masking policies configured in Data 360.

### 7. Industry use cases

- Retail media and CPG: combine point-of-sale and marketing data. Retailers monetize first-party data without selling raw customer information, and brands get closed-loop attribution.
- Financial services: banks pool anonymized data for federated analytics to find cross-institution fraud patterns. This gives earlier detection and fewer false positives without exposing customer-level data.
- Healthcare and life sciences: analyze real-world patient reactions to treatments and streamline clinical trial recruitment. Patient data stays in provider environments, and hashing, thresholds, and rate limits help avoid HIPAA violations.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data clean room | An execution and governance layer on top of existing data architecture. It lets parties collaborate on overlapping insights without exposing raw data. |
| Federated model | An architecture where data stays in the owner's environment and analytics run in place through federated queries. |
| Zero-copy | Accessing data where it lives, without physically duplicating or moving it. Queries are still billed on execution at the source. |
| Unified Individual | The entity created by Identity Resolution. It is the primary matching surface in a clean room. |
| Data Space | A logical boundary, configured manually, that aligns with regulatory, geographic, or partnership needs. A clean room is scoped to one. |
| Collaboration template | A Salesforce-provided or custom template defining the approved SQL queries, privacy rules, and metadata attributes. |
| Privacy-Enhancing Technologies (PETs) | Mandatory, system-level controls in the execution layer that guarantee privacy, such as hashing, aggregation thresholds, and rate limits. |
| SHA-256 hashing | The algorithm both parties use to hash sensitive identifiers before they enter the clean room. The hashed values are then aligned with a private join. |
| Aggregation threshold | A non-overridable minimum record count per output (for example 100). Results below it are suppressed. |
| Differencing attack | Running overlapping queries repeatedly, for example excluding one person, to infer individual details. |
| Query rate limit | A cap of no more than 100 queries in 24 hours that mitigates differencing attacks. |
| Immutable Audit Trail | A zero-tamper DMO that logs each SQL execution: requester, timestamp, query logic, and privacy policies applied. |
| Einstein Trust Layer | An architectural airlock between enterprise data and external LLMs. It provides zero data retention, toxicity scanning, and dynamic PII masking. |
| Golden Path | The design of connecting clean room outputs directly to activation systems such as Marketing Cloud so insights lead to action. |
| Digital Wallet | Where consumption alerts are configured, at 50%, 75%, and 90% thresholds, to monitor zero-copy costs. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can contrast centralized clean rooms (copy data to a third party) with the federated, zero-copy model.
- [ ] I know Data 360 does not auto-create zero-copy connections or Data Spaces, so they must be prepared first.
- [ ] I remember clean rooms support accelerated data streams only, not file federation or live-query federation.
- [ ] I can explain why Identity Resolution accuracy affects overlap rates.
- [ ] I can list the provisioning steps: scope to a Data Space, secure connectivity, collaboration templates, Golden Path activation, and consumption monitoring.
- [ ] I know the connectivity options: an AgentExchange package (required for AWS Clean Rooms providers) or the Data Cloud Org Allowlist.
- [ ] I remember Digital Wallet alerts at 50%, 75%, and 90%.
- [ ] I can match each PET to the threat it prevents: SHA-256 and private join for raw PII, aggregation thresholds (for example 100) for small populations, and rate limit (100 queries per 24 hours) for differencing attacks.
- [ ] I can describe what the Immutable Audit Trail DMO captures and why it matters to regulators.
- [ ] I can name the three Einstein Trust Layer protections: zero data retention, toxicity scanning, and dynamic PII masking.
- [ ] I can give one use case each for retail/CPG, financial services, and healthcare.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does a modern, federated clean room architecture differ from a traditional centralized model?

- [ ] A. It requires all participants to permanently copy their data into a third-party environment.
- [x] **B. It leaves data in the owner's environment and executes analytics in place through federated queries.** ✅
- [ ] C. It relies exclusively on unstructured data ingestion to bypass security protocols.
- [ ] D. It centralizes all data into a single, flattened JSON blob.

**Answer:** B

> [!TIP]
>
> **Why:** In the federated model, data stays with its owner and analytics run in place through federated queries. The other options describe centralized copying or invented behaviors.

### Question 2

Which of the following tasks must be completed as a prerequisite before setting up a clean room in Data 360?

- [x] **A. Mapping data to the Customer 360 Data Model and creating Unified Individuals using Identity Resolution.** ✅
- [ ] B. Automatically generating the zero-copy connection through the clean room interface.
- [ ] C. Disabling all Data Spaces to ensure the clean room has global access.
- [ ] D. Writing custom SQL to bypass Privacy-Enhancing Technologies.

**Answer:** A

> [!TIP]
>
> **Why:** Harmonizing data to the Customer 360 Data Model and creating Unified Individuals is a prerequisite. Clean room setup does not auto-create zero-copy connections or Data Spaces. Data Spaces provide isolation, and PETs cannot be bypassed.

### Question 3

Which privacy-enhancing control prevents differencing attacks by restricting users from running repeated queries on the same data?

- [ ] A. Secure Identifier Alignment
- [ ] B. Immutable Audit Trails
- [x] **C. Query rate limits (no more than 100 queries in 24 hours)** ✅
- [ ] D. Data Tag Propagation

**Answer:** C

> [!TIP]
>
> **Why:** Query rate limits cap repeated queries, which stops a user from isolating an individual by running slightly different queries. Identifier alignment hides raw PII, and audit trails record activity but do not prevent attacks.

### Question 4

What is the architectural purpose of the Immutable Audit Trail in a Data 360 Clean Room?

- [ ] A. To temporarily disable Row-Level Security (RLS) during a data transfer.
- [ ] B. To compress unstructured PDF files into relational database rows.
- [ ] C. To physically copy data from a companion org to a home org.
- [x] **D. To provide a zero-tamper DMO that logs every SQL execution, requester identity, and applied privacy policy.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Immutable Audit Trail is a DMO that no participant can alter or delete. It records each SQL execution, the requester, the timestamp, the query logic, and the privacy policies applied.

### Question 5

Which data stream type do clean rooms support for zero-copy connections?

- [ ] A. File federation only
- [ ] B. Live-query data federation only
- [x] **C. Accelerated data streams only** ✅
- [ ] D. Any federation type

**Answer:** C

> [!TIP]
>
> **Why:** Clean rooms support accelerated data streams only. File federation and live-query data federation are not supported.

### Question 6

A query result would return a count of 3 people. What does Data 360 do, and which PET is responsible?

- [ ] A. It returns 3, because the data is hashed.
- [x] **B. It suppresses the result because of the non-overridable aggregation threshold.** ✅
- [ ] C. It blocks the user because of the query rate limit.
- [ ] D. It masks the result with the Einstein Trust Layer.

**Answer:** B

> [!TIP]
>
> **Why:** Aggregation thresholds, for example a minimum of 100 records per output, suppress small-population results to prevent re-identification. They cannot be overridden.

### Question 7

Which are correct ways to establish partner connectivity for a clean room? Select all that apply.

- [x] **A. Deploy a clean room package from AgentExchange (required for AWS Clean Rooms providers).** ✅
- [x] **B. Add a trusted Data 360 provider's Enterprise Edition home org to the Data Cloud Org Allowlist.** ✅
- [ ] C. Copy all partner data into Salesforce-managed storage.
- [ ] D. Email raw customer lists to the partner.

**Answer:** A, B

> [!TIP]
>
> **Why:** The two documented options are an AgentExchange package and the Data Cloud Org Allowlist. Copying or emailing raw data contradicts the zero-copy, privacy-first model.

### Question 8

Why must architects configure Digital Wallet alerts at 50%, 75%, and 90% for clean rooms?

- [ ] A. Zero-copy queries are free, so alerts are only informational.
- [x] **B. Zero-copy queries are still billed based on execution complexity and rows processed.** ✅
- [ ] C. Alerts disable the clean room when the threshold is reached.
- [ ] D. Alerts are required to hash identifiers.

**Answer:** B

> [!TIP]
>
> **Why:** Zero-copy removes physical duplication, but execution still occurs at the source. Billing depends on complexity and rows processed, so consumption must be monitored.

### Question 9

What does the Einstein Trust Layer provide when AI agents use clean room insights? Select all that apply.

- [x] **A. Zero data retention by model providers** ✅
- [x] **B. Scanning of inputs and outputs for toxic language** ✅
- [x] **C. Dynamic PII masking based on Data 360 data masking policies** ✅
- [ ] D. Permanent storage of prompts for model training

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Trust Layer is an airlock to external LLMs with zero data retention, toxicity scanning, and dynamic PII masking. Providers cannot store prompts or responses for training.

### Question 10

How do both parties find audience overlap without exposing raw emails?

- [ ] A. They exchange raw emails over a secure channel.
- [x] **B. They hash identifiers with SHA-256 before entry and use a private join to align them.** ✅
- [ ] C. They rely on a legal contract.
- [ ] D. They use the query rate limit.

**Answer:** B

> [!TIP]
>
> **Why:** SHA-256 hashing before the data enters the clean room, combined with a private join, finds the overlap without disclosing raw PII.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | D |
| 5 | C |
| 6 | B |
| 7 | A, B |
| 8 | B |
| 9 | A, B, C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Architect Data Clean Rooms](https://trailhead.salesforce.com/content/employee/modules/data-360-enterprise-data-modeling-real-time-and-external-collaboration/architect-data-clean-rooms)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../README.md) · [⬅️ Previous **2️⃣ Navigate Complex Data Models**](../02-navigate-complex-data-models/README.md) · [↪️ Next **4️⃣ Expose Data with Zero-Copy Data Shares**](../04-expose-data-with-zero-copy-data-shares/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
