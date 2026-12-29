# Data 360 Advanced Architecture, Governance and Packaging

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging) · 5 sections · 48 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣2️⃣ Sandbox Project Implementation and Handoff**](../42-sandbox-project-implementation-and-handoff/README.md) · [↪️ Next **4️⃣4️⃣ Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../44-data-360-enterprise-data-modeling-real-time-and-external-col/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Design Multi-Org Architectures](01-design-multi-org-architectures/README.md) · 10 questions
   - This unit explains how to design Data 360 solutions for enterprises that have several Salesforce orgs. You evaluate data residency and processing on Hyperforce (AWS regions only), distinguish a home org (the org with Data 360 provisioned, acting as the central hub) from a companion org (any additional org connected through a companion connection), and position Data Cloud One to centralize data and features. You also learn the licensing constraint across the cluster and how metadata is shared only through shared data spaces.
2. [2️⃣ Understand the Open Lakehouse Data Pipeline](02-understand-the-open-lakehouse-data-pipeline/README.md) · 10 questions
   - This unit explains how Data 360 works as an Open Lakehouse: an active workspace driven by a traceable, six-stage pipeline (Connect, Persist, Harmonize, Unify, Derive Insights, Act). It covers how raw data is physically persisted with Apache Iceberg and Parquet, how physical Data Lake Objects (DLOs) are mapped to logical Data Model Objects (DMOs), and how Data 360 Identity Resolution (unified profiles) differs from Master Data Management (golden records) in Informatica IDMC. The next unit covers securing the pipeline at the network layer with Private Connect.
3. [3️⃣ Secure Data with Private Connect](03-secure-data-with-private-connect/README.md) · 8 questions
   - This unit explains how Data 360 protects data in transit at the network layer. It covers allowlists, how Private Connect for Data 360 uses AWS PrivateLink to build point-to-point connections that avoid the public internet, which sources it supports, and how Amazon S3 differs. S3 uses a bucket policy and the AWS backbone, not a dedicated Private Connect route. Read it to prepare for conversations with Enterprise Architects and IT stakeholders about how their data travels.
4. [4️⃣ Manage Privacy and Consent Workflows](04-manage-privacy-and-consent-workflows/README.md) · 10 questions
   - This unit covers how to architect Data 360 so customers can meet global privacy rules such as GDPR and CPRA. You learn three skills: (1) run Data Subject Rights (DSR) requests with the Consent API, (2) model and store consent preferences with the Privacy Data Model, and (3) honor "Do Not Share" and "Do Not Sell" requests by using a custom Individual DMO field and identity resolution reconciliation rules. The common thread is the Individual DMO. Data has to be related to it to be deleted, to carry consent, or to be filtered at segmentation time.
5. [5️⃣ Manage Sandboxes and Data Kit Deployments](05-manage-sandboxes-and-data-kit-deployments/README.md) · 10 questions
   - This unit covers how Data 360 sandboxes differ from standard CRM sandboxes and how to move work out of them. You learn the license and Data Cloud One rules for sandbox clusters, how production is billed for sandbox workloads, and the 80% weighting for sandbox profiles under a Data 360 Profiles license. You also learn how to activate and reauthenticate connections, how local and DevOps data kits deploy metadata, how data kits package structured (DMO) and unstructured (UDLO) architectures, and the manual workaround for deploying data kits that need Private Connect (Snowflake and Redshift).

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Design Multi-Org Architectures

- [ ] I can explain that Data 360 is hosted only on AWS across multiple regions and that Hyperforce provides disk encryption at rest.
- [ ] I can explain that one Data 360 instance per region can help meet residency requirements.
- [ ] I can explain that connecting data spaces causes processing across all connected orgs, even though the home org's storage location doesn't change.
- [ ] I can define home org and companion org.
- [ ] I can explain when to choose multiple separate Data 360 orgs versus a Data Cloud One hub.
- [ ] I can name the two provisioning options: an existing org or a new org.
- [ ] I can explain how a companion connection differs from a standard CRM connection.
- [ ] I can state the licensing rule that all orgs in the cluster, including sandboxes, need the same Data 360 license type.
- [ ] I can explain that metadata syncs only for data spaces shared with the companion org, and that DMOs and CIOs in those spaces are shared.

### Understand the Open Lakehouse Data Pipeline

- [ ] List the six pipeline stages in order: Connect, Persist, Harmonize, Unify, Derive Insights, Act.
- [ ] Explain what an Open Lakehouse is and why open formats prevent vendor lock-in.
- [ ] State that Iceberg is the table format and Parquet is the file format.
- [ ] Remember the scale figures: 4 million tables and 50 PB.
- [ ] Remember the file limits: 100 GB compressed Parquet and 200 GB uncompressed Parquet per file.
- [ ] Explain that a DLO is the physical, as-is container and a DMO is the logical harmonized model.
- [ ] Explain why DLOs must be mapped to DMOs before segmentation or activation.
- [ ] Contrast the MDM golden record with the Data 360 unified profile and Key Ring.
- [ ] State that Data 360 is not an MDM system and complements IDMC.
- [ ] Know the MuleSoft Anypoint Connector option for sources without native connectors.

### Secure Data with Private Connect

- [ ] I can define an allowlist and say that it can be applied at different OSI layers.
- [ ] I can explain that Private Connect uses AWS PrivateLink for point-to-point connections between a VPC and a Data 360 tenant.
- [ ] I can list the supported sources: Snowflake (AWS and Azure), Databricks (Azure), Amazon Redshift and Amazon MSK.
- [ ] I can mention Private Connect Multicloud for Data 360 for cross-cloud connections.
- [ ] I can describe the same-region S3 setup: update the bucket policy with the Data 360 VPC endpoint, and traffic stays on the AWS backbone.
- [ ] I know that cross-region S3 access uses public IP.
- [ ] I can pitch Private Connect to a compliance-focused stakeholder.

### Manage Privacy and Consent Workflows

- [ ] I can name the DSR types: Data Deletion, Restriction of Processing, and Data Access and Export.
- [ ] I know the Consent API uses the Individual ID as its identifying parameter.
- [ ] I can state the rule that data must be related to the Individual DMO to be deleted.
- [ ] I can explain why both Source Individual IDs are submitted for a Unified Individual.
- [ ] I know which DMOs hold email consent and why Party Identification is mapped.
- [ ] I can list the three steps for Do Not Share and Do Not Sell: custom Individual field, map the data, reconciliation rules.
- [ ] I know marketers filter with a direct attribute on the Unified Individual field in segmentation.

### Manage Sandboxes and Data Kit Deployments

- [ ] State the license rule for all orgs in a Data 360 cluster.
- [ ] Explain why Data Cloud One cannot link a sandbox to production, and the recommended order for testing clusters.
- [ ] Calculate sandbox profile counts using the 0.8 weight.
- [ ] Explain that production is billed for sandbox and companion org workloads.
- [ ] Describe why and how to activate connections and Reauthenticate Connection after a sandbox refresh.
- [ ] Differentiate local data kit deployment (same org, across data spaces, upsert) from DevOps data kit (sandbox to production).
- [ ] Explain what is packaged when a standard data model is added to a data kit.
- [ ] Know that UDLO fields are auto-mapped when created from a deployed data kit.
- [ ] Recite the four-step Snowflake Private Connect workaround and why the first failure is expected.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣2️⃣ Sandbox Project Implementation and Handoff**](../42-sandbox-project-implementation-and-handoff/README.md) · [↪️ Next **4️⃣4️⃣ Data 360 Enterprise Data Modeling, Real-Time, and External Collaboration**](../44-data-360-enterprise-data-modeling-real-time-and-external-col/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
