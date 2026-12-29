# Data 360 Data Governance and Security

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security) · 4 sections · 38 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣1️⃣ Data 360 Data Ingestion and Architecture**](../31-data-360-data-ingestion-and-architecture/README.md) · [↪️ Next **3️⃣3️⃣ Data 360 Trusted Data for Agentforce**](../33-data-360-trusted-data-for-agentforce/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Partition Data with Data Spaces](01-partition-data-with-data-spaces/README.md) · 10 questions
   - This unit explains how data spaces create logical partitions in Data 360 so that enterprises with multiple brands, subsidiaries or regions can use one centralized instance without letting data intermingle. You learn what a data space is, how the default data space works, how ingestion, querying, calculated insights, segmentation and policy enforcement all operate within a data space, and how source systems such as Salesforce CRM and Marketing Cloud Engagement route data into data spaces. Data spaces are the macro-level foundation of governance, applied before granular user-level permissions (covered in the next unit on access control).
2. [2️⃣ Design Access Control Strategies](02-design-access-control-strategies/README.md) · 10 questions
   - This unit explains the dual-layer access control model in Data 360. Role-based access control (RBAC) uses standard permission sets to decide which features a user can use. Data policies, often called attribute-based access control (ABAC), decide which data a user can see at the object, field, and row levels. You learn the four standard permission sets and what each one allows. You also learn how the default Allow All (day zero) policy works and how to replace it with granular policies. Finally, you see how policies are enforced differently in Profile Explorer, Query Editor, segmentation, and calculated insights.
3. [3️⃣ Implement Data Tagging and Classification](03-implement-data-tagging-and-classification/README.md) · 9 questions
   - This unit explains how Data 360 governs data at scale by using metadata tags and classifications instead of hard-coded, field-by-field security rules. You learn how a taxonomy groups tags by sensitivity (for example PII, Financial Data) or regulatory purpose (for example GDPR, HIPAA). You also learn how tag propagation extends tags from a source object to related downstream objects, for example from an Individual DMO to the Unified Individual DMO created by Identity Resolution. Finally, you see how Unified Lineage visualizes tags on a relationship graph so you can verify propagation and find policy gaps. The unit takes about 5 minutes and leads into the next unit on data masking.
4. [4️⃣ Protect Sensitive Information with Dynamic Data Masking](04-protect-sensitive-information-with-dynamic-data-masking/README.md) · 9 questions
   - This unit explains how dynamic data masking in Data 360 protects PII, financial records and medical data. Object-level and field-level security decide whether a user can see a field. Dynamic data masking decides how the user sees it. Masking happens at query time and doesn't change the underlying data. The unit covers three masking methods (redaction, nullification, and datetime and numeric rounding) and how masking extends to unstructured data such as PDFs. It also gives the main architectural best practice: don't mask key fields used in joins and queries. Dynamic Masking and AI-Assisted Tagging are premium features that need the Data Masking add-on license.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Partition Data with Data Spaces

- [ ] I can explain why enterprises need logical boundaries in a single Data 360 instance.
- [ ] I can define a data space and state that it segregates data, metadata and processes.
- [ ] I know Data 360 creates a default data space when first enabled.
- [ ] I can list how data streams, Data Explorer, calculated insights, segmentation and policy enforcement depend on a data space.
- [ ] I can describe how one CRM DLO is shared across data spaces using filters.
- [ ] I can explain the many-to-many mapping of Marketing Cloud Engagement business units to data spaces.
- [ ] I understand data spaces come before granular user-level permissions.

### Design Access Control Strategies

- [ ] Explain the difference between RBAC (permission sets) and data policies (ABAC).
- [ ] Name the four standard permission sets and what each allows.
- [ ] Explain why you should assign the least-privileged permission set.
- [ ] Describe the default Allow All policy and how to replace it.
- [ ] Define OLS, FLS, and RLS with an example of each.
- [ ] Explain how Profile Explorer and Query Editor enforce FLS and RLS.
- [ ] Remember that FLS on a primary key or fully qualified key makes queries for that profile fail.
- [ ] Remember that segmentation enforces OLS and FLS but not RLS at creation.
- [ ] Explain why a calculated insight fails to save when the user lacks access to the underlying data.

### Implement Data Tagging and Classification

- [ ] Explain why field-by-field security does not scale for DLOs and DMOs.
- [ ] Define data tagging and give examples of taxonomies (sensitivity, regulatory purpose).
- [ ] Know that classifications are designed in the Data Governance tab.
- [ ] Describe tag propagation and the Individual to Unified Individual DMO example.
- [ ] Explain when to use manual propagation.
- [ ] Describe how Unified Lineage shows tag propagation and policy gaps.
- [ ] Know that data masking is covered in the next unit.

### Protect Sensitive Information with Dynamic Data Masking

- [ ] I can explain that field-level security controls if a user sees a field and masking controls how.
- [ ] I know masking occurs at query time and doesn't alter stored data.
- [ ] I can describe redaction (X), nullification (NULL) and datetime/numeric rounding.
- [ ] I know masking extends to unstructured data such as PDFs, with PII redacted in search index queries.
- [ ] I know not to mask primary or foreign keys used in joins, and I know why (RLS fails and related lists are empty).
- [ ] I remember that Dynamic Masking and AI-Assisted Tagging need the Data Masking add-on license.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣1️⃣ Data 360 Data Ingestion and Architecture**](../31-data-360-data-ingestion-and-architecture/README.md) · [↪️ Next **3️⃣3️⃣ Data 360 Trusted Data for Agentforce**](../33-data-360-trusted-data-for-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
