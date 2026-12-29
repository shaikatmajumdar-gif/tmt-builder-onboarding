# Design Multi-Org Architectures

> [!NOTE]
>
> Section 1 of 5 · Module [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging) · original page: [Design Multi-Org Architectures](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/design-multi-org-architectures)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to design Data 360 solutions for enterprises that have several Salesforce orgs. You evaluate data residency and processing on Hyperforce (AWS regions only), distinguish a home org (the org with Data 360 provisioned, acting as the central hub) from a companion org (any additional org connected through a companion connection), and position Data Cloud One to centralize data and features. You also learn the licensing constraint across the cluster and how metadata is shared only through shared data spaces.

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [↪️ Next **2️⃣ Understand the Open Lakehouse Data Pipeline**](../02-understand-the-open-lakehouse-data-pipeline/README.md)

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

### 1. Data residency and tenancy on Hyperforce

- When designing Data 360 across a complex enterprise, first evaluate data tenancy and residency details.
- Data 360 runs on both Salesforce first-party infrastructure and public cloud infrastructure, and is hosted only on Amazon Web Services (AWS) across multiple AWS regions.
- On Hyperforce, infrastructure-level encryption provides cloud-native disk encryption for data stored at rest.
- You can host a Data 360 org in a specific AWS region, or create one Data 360 instance per region, to help meet data sovereignty and residency requirements.
- Configuring a new companion org does not change where the home org's data is stored.
- Connecting data spaces between a home org and companion orgs causes data to be processed across all connected orgs, which might be in different territories.

### 2. Home org vs. companion org

- The home org is the primary Salesforce org that has Data 360 provisioned on it. It acts as the central hub in a Data Cloud One architecture.
- A companion org is any additional Salesforce org that connects to your Data 360 instance through a companion connection.

### 3. Control versus centralization and provisioning options

- Where to set up Data 360, and how many instances to provision, depends on the customer's data architecture, residency requirements, and desire for centralized control.
- If a customer needs complete, isolated control over data for different business units, you might provision multiple separate Data 360 orgs.
- To centralize control, set up a Data Cloud One architecture with a single home org as the hub connecting the companion orgs.
- You can enable Data 360 on an existing Salesforce org to share functionality with current users, or set up a completely new org. A new org keeps Data 360 functionality separate from the existing Salesforce ecosystem.

### 4. Connecting orgs with Data Cloud One

- A companion connection is a bidirectional connection between a single Data 360 home org and one or more companion Salesforce orgs.
- Companion connections build on standard CRM connections. A standard connection lets Data 360 ingest CRM data. A companion connection also lets the connected org use features powered by Data 360 and sync unified data back to the companion org.
- Companion org users with access to the Data Cloud One app can view DMO data directly in Data Explorer and Profile Explorer.
- Pitch: you don't rebuild your data model for every org. You define data once in the central home org, and companion orgs inherit that intelligence for their local workflows.

### 5. Licensing constraints

- All orgs in a Data 360 cluster must use the exact same type of Data 360 licenses.
- This applies to the production home org, sandboxes created from it, all Data Cloud One companion orgs, and their sandboxes.

### 6. Managing shared metadata

- DMOs and calculated insight objects (CIOs) in shared data spaces are shared with the companion org.
- The companion org can reference this data with Data 360 features and use it with platform features such as Flow and related list enrichments.
- Metadata is synced between the home org and a connected companion org only when it is part of a data space shared with that companion org. This syncing lets the companion org reference data in Data 360 objects in shared data spaces.
- Takeaway: Data Cloud One creates a centralized hub so multiple companion orgs can access unified data and features without duplicating the underlying architecture or metadata.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Home org | The primary Salesforce org with Data 360 provisioned. It is the central hub of a Data Cloud One architecture. |
| Companion org | An additional Salesforce org connected to the Data 360 home org through a companion connection. |
| Companion connection | A bidirectional connection between a single Data 360 home org and one or more companion orgs. It builds on standard CRM connections. |
| Data Cloud One | The multi-org architecture in which one home org is the central hub for companion orgs that use its Data 360 data and features. |
| Hyperforce | Salesforce's public cloud architecture. Data 360 on Hyperforce is hosted on AWS regions and uses infrastructure-level encryption for data at rest. |
| Data space | A logical partition of Data 360 data and metadata. Sharing a data space with a companion org determines which metadata and objects sync. |
| Data model object (DMO) | A Data 360 object that holds harmonized data. DMOs in shared data spaces are shared with companion orgs. |
| Calculated insight object (CIO) | A Data 360 object holding calculated insights. CIOs in shared data spaces are shared with companion orgs. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that Data 360 is hosted only on AWS across multiple regions and that Hyperforce provides disk encryption at rest.
- [ ] I can explain that one Data 360 instance per region can help meet residency requirements.
- [ ] I can explain that connecting data spaces causes processing across all connected orgs, even though the home org's storage location doesn't change.
- [ ] I can define home org and companion org.
- [ ] I can explain when to choose multiple separate Data 360 orgs versus a Data Cloud One hub.
- [ ] I can name the two provisioning options: an existing org or a new org.
- [ ] I can explain how a companion connection differs from a standard CRM connection.
- [ ] I can state the licensing rule that all orgs in the cluster, including sandboxes, need the same Data 360 license type.
- [ ] I can explain that metadata syncs only for data spaces shared with the companion org, and that DMOs and CIOs in those spaces are shared.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What capability does a companion connection provide that a standard connection does not?

- [ ] A. It strictly enforces data residency laws.
- [ ] B. It converts unstructured data into data spaces.
- [x] **C. It allows connected orgs to use features powered by Data 360 and access the Data Cloud One app.** ✅
- [ ] D. It permanently encrypts the home org database.

**Answer:** C

> [!TIP]
>
> **Why:** A standard connection only lets Data 360 ingest CRM data. A companion connection is bidirectional, so the connected org can use Data 360-powered features, access the Data Cloud One app, and receive unified data. The other options describe things companion connections don't do.

### Question 2

How does metadata sync between a Data 360 home org and a companion org?

- [ ] A. Metadata syncs automatically regardless of data space assignment.
- [ ] B. Companion orgs cannot utilize synced metadata.
- [ ] C. The home org must manually export a CSV file to the companion org.
- [x] **D. Metadata is synced only when it is part of a data space that is shared with the companion org.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Metadata syncs only when it belongs to a data space shared with the companion org. Syncing is not automatic for all metadata, it needs no CSV export, and companion orgs do use the synced metadata to reference Data 360 objects.

### Question 3

Which cloud infrastructure provider hosts Data 360?

- [x] **A. Only AWS, across multiple regions** ✅
- [ ] B. Azure and Google Cloud only
- [ ] C. Any public cloud provider the customer chooses
- [ ] D. Only Salesforce data centers

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 is hosted only on AWS across multiple AWS regions. It runs on both Salesforce first-party and public cloud infrastructure.

### Question 4

What happens when you connect data spaces between a home org and companion orgs?

- [ ] A. Data is moved permanently to the home org region and deleted from companions
- [x] **B. Data is processed across all connected orgs, which might be in different territories** ✅
- [ ] C. Nothing changes about processing
- [ ] D. Data residency is automatically enforced per companion org

**Answer:** B

> [!TIP]
>
> **Why:** Connecting data spaces causes data to be processed across all connected orgs, possibly in different territories. This is a residency consideration. Adding a companion org by itself doesn't change where the home org's data is stored.

### Question 5

A customer needs complete, isolated control of data for different business units. What might you recommend?

- [ ] A. A single home org with many companion orgs
- [x] **B. Provisioning multiple separate Data 360 orgs** ✅
- [ ] C. Sharing all data spaces with every org
- [ ] D. Using only standard CRM connections to one org

**Answer:** B

> [!TIP]
>
> **Why:** For isolated control per business unit you might provision multiple separate Data 360 orgs. A single home org with companions is the choice for centralized control.

### Question 6

Which statements about Data 360 licensing in a multi-org cluster are true?

- [x] **A. All orgs in the cluster must use the exact same type of Data 360 licenses** ✅
- [x] **B. The rule covers the home org's sandboxes and the companion orgs' sandboxes** ✅
- [ ] C. Companion orgs may use any Data 360 license type
- [ ] D. Only the production home org must match

**Answer:** A, B

> [!TIP]
>
> **Why:** All orgs must have the same Data 360 license type. That covers the production home org, sandboxes created from it, companion orgs, and their sandboxes.

### Question 7

Which describes the home org?

- [ ] A. Any Salesforce org that ingests CRM data
- [x] **B. The primary org with Data 360 provisioned, acting as the central hub** ✅
- [ ] C. An org connected only through a standard connection
- [ ] D. A sandbox of a companion org

**Answer:** B

> [!TIP]
>
> **Why:** The home org is the primary Salesforce org with Data 360 provisioned. It acts as the hub. Companion orgs connect to it.

### Question 8

Which options are available for provisioning the primary Data 360 hub?

- [x] **A. Enable Data 360 on an existing Salesforce org** ✅
- [x] **B. Set up a completely new org to keep Data 360 separate from the existing ecosystem** ✅
- [ ] C. Enable it only on a companion org
- [ ] D. Install it from a CSV import

**Answer:** A, B

> [!TIP]
>
> **Why:** You can enable Data 360 on an existing org to share functionality with current users, or set up a new org to keep it separate. The hub is the home org, not a companion org, and CSV import isn't a provisioning method.

### Question 9

What can companion org users with access to the Data Cloud One app do?

- [x] **A. View DMO data directly in Data Explorer and Profile Explorer** ✅
- [ ] B. Edit the home org's metadata
- [ ] C. Convert the companion org into a home org
- [ ] D. Bypass data space sharing

**Answer:** A

> [!TIP]
>
> **Why:** Users with access to the Data Cloud One app can view DMO data in Data Explorer and Profile Explorer. They can't bypass data space sharing.

### Question 10

Which objects in shared data spaces are shared with a companion org and usable with features such as Flow and related list enrichments?

- [x] **A. DMOs and CIOs** ✅
- [ ] B. Only CSV files
- [ ] C. Only standard CRM connections
- [ ] D. Only sandboxes

**Answer:** A

> [!TIP]
>
> **Why:** DMOs and calculated insight objects in shared data spaces are shared with the companion org. Companion orgs can use them with Data 360 and platform features such as Flow and related list enrichments.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A, B |
| 7 | B |
| 8 | A, B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Design Multi-Org Architectures](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/design-multi-org-architectures)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [↪️ Next **2️⃣ Understand the Open Lakehouse Data Pipeline**](../02-understand-the-open-lakehouse-data-pipeline/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
