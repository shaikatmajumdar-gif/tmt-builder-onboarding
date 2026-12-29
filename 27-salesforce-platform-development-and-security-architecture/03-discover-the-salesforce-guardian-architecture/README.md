# Discover the Salesforce Guardian Architecture

> [!NOTE]
>
> Section 3 of 3 · Module [Salesforce Platform Development and Security Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture) · original page: [Discover the Salesforce Guardian Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/discover-the-trusted-services-architecture)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Salesforce Guardian architecture and the shared responsibility model for protecting data. Salesforce and customers work in partnership. Salesforce builds secure infrastructure, and customers set controls and manage user permissions. The platform has three layers of security: Foundationals, Configurables and Enhanceables. Salesforce Guardian is the suite of Enhanceable add-on products. They are grouped into three categories: Data Security, Data Compliance and Data Resilience. The unit closes with an internal-only customer spotlight about a finance and HR cloud provider that built a new org with security and governance in place from day one. It takes about 10 minutes.

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [⬅️ Previous **2️⃣ Learn the Developer Services Architecture**](../02-learn-the-developer-services-architecture/README.md)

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

### 1. Shared responsibility model

- Protecting data is a partnership between Salesforce and its customers.
- Salesforce builds innovative, secure solutions and prepares for evolving threats.
- Customers implement security controls and manage user permissions to ensure data integrity.
- Trusted AI relies on trusted data. Without a governance strategy, data can be unorganized, non-compliant or even unrecoverable.
- With a structured approach, data is relevant, protected for compliance and backed up for any Plan B.

### 2. The three layers of security

- Foundationals (Salesforce's responsibility): security features built into the platform. These include metadata-driven architecture, multi-tenancy, network security, site reliability and the verifiably secure Hyperforce environment.
- Configurables (customer responsibility): built-in, out-of-the-box controls that the organization manages to follow best practices. Examples are Multi-Factor Authentication (MFA), Sharing Rules and the Security Health Check tool.
- Enhanceables (advanced controls): premium add-on products that extend customer capabilities with deeper automation and security. They are Shield, Security Center, Privacy Center, Archive, and Backup & Recover.

### 3. Salesforce Guardian overview

- Salesforce Guardian is a suite of Enhanceables, which are add-on products. It provides security, compliance and resilience for Agentforce and all Salesforce data.
- It helps customers minimize risk, address complex regulatory requirements and prevent permanent data loss.
- It has three categories: Data Security, Data Compliance and Data Resilience.

### 4. Data Security: Shield

- Shield has four individual SKUs, or can be bought as one bundle.
- Event Monitoring: an always-on view of user activity. It helps identify malicious threats in real time, optimize app performance and drive adoption.
- Platform Encryption: secures sensitive data deep within the database. The entire database can be encrypted with Shield Database Encryption, not just at field level. Customers have total control over encryption keys, which helps meet compliance standards, including for Data 360.
- Field Audit Trail: automates tracking of who changed what and when. Customers can set custom data retention policies and use historical data for business trends.
- Data Detect: finds sensitive information, such as PII hidden in long text fields, so protection controls can be applied.

### 5. Data Security: Security Center

- Security Center simplifies security management across multiple Salesforce orgs.
- It collects over 80 key user permission and org configuration metrics and consolidates them into a single view of security posture. Users can create alerts on these metrics to be notified when posture changes.
- Security policies let customers configure key settings once and deploy them consistently to connected orgs.
- It works with Mobile App Security, Event Monitoring and Health Check to give a single view of settings across orgs.
- It can classify data in bulk to show where sensitive data lives. Automated risk assessments prioritize threats against recommended thresholds and the organization's risk tolerance, with prescriptive remediation guidance.

### 6. Data Compliance

- Data compliance tools are Sandbox, Data Mask & Seed and Privacy Center. They help meet global regulations and protect sensitive information such as contracts and pricing.
- Sandboxes: a secure, isolated mirror of production for building and testing customizations without disrupting live operations.
- Data Mask & Seed: quickly provisions Sandboxes with realistic, anonymized data for secure AI model testing. It uses clicks-not-code tools and automates compliance.
- Privacy Center: captures consent and honors requests such as the Right to Be Forgotten. It automates deletion of unneeded records and obfuscates sensitive information, which reduces risk and improves performance and storage efficiency.

### 7. Data Resilience

- Data resilience tools are Backup & Recover and Archive.
- Backup & Recover: automated, continuous backups of data, metadata and files. It sends proactive alerts when data changes and has easy recovery tools to restore records precisely.
- Archive: moves records that meet predefined criteria to secure secondary storage in a read-only state, which removes data bloat and improves org performance. Archived records stay searchable and viewable in production and stay audit-ready.

### 8. Deal Wins customer spotlight (internal only)

- The company is a leading provider of cloud-based finance and HR applications.
- Challenge: its legacy org had technical debt and poor historical data management. It chose to build a brand-new org and needed privacy, security and governance built in from day one.
- Journey: it chose native Salesforce products to avoid third-party integration complexity. It moved licenses from the legacy org to the new one at no incremental cost. It valued Security Center's centralized visibility and control of user permissions.
- Solution: Shield, Security Center, Backup & Recover, Data Mask & Seed, Privacy Center, Sandbox and Scale Test. Together they unified security across environments and sped up time-to-market for new features.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Salesforce Guardian | A suite of Enhanceable add-on products that provide security, compliance and resilience for Agentforce and Salesforce data. |
| Foundationals | Security features built into the platform and managed by Salesforce, such as multi-tenancy, network security and Hyperforce. |
| Configurables | Out-of-the-box controls that customers manage, such as MFA, Sharing Rules and Security Health Check. |
| Enhanceables | Premium add-on products that extend security capabilities: Shield, Security Center, Privacy Center, Archive, and Backup & Recover. |
| Hyperforce | The verifiably secure Salesforce infrastructure environment, part of the Foundationals. |
| Shield | A set of four products: Event Monitoring, Platform Encryption, Field Audit Trail and Data Detect. |
| Event Monitoring | A Shield product that gives an always-on view of user activity to spot threats in real time. |
| Platform Encryption | A Shield product that encrypts sensitive data, including whole-database encryption, with customer control of keys. |
| Field Audit Trail | A Shield product that tracks who changed what data and when, with custom retention policies. |
| Data Detect | A Shield product that finds sensitive data such as PII in long text fields. |
| Security Center | A product that consolidates over 80 permission and configuration metrics across orgs, supports alerts, policies, bulk data classification and risk assessments. |
| Data Mask & Seed | A product that provisions Sandboxes with realistic, anonymized data. |
| Privacy Center | A product for capturing consent, honoring requests such as Right to Be Forgotten and automating deletion of unneeded records. |
| Backup & Recover | A product that gives continuous automated backups and precise restoration of data, metadata and files. |
| Archive | A product that offloads records to read-only secondary storage while keeping them searchable and viewable in production. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three security layers and say who is responsible for each.
- [ ] I can explain the shared responsibility model.
- [ ] I can give examples of Foundationals and Configurables.
- [ ] I can list the five Enhanceable products.
- [ ] I can name the three Guardian categories and the products in each.
- [ ] I can list the four Shield products and what each does.
- [ ] I can describe what Security Center does.
- [ ] I can explain the roles of Sandbox, Data Mask & Seed and Privacy Center.
- [ ] I can explain how Backup & Recover differs from Archive.
- [ ] I can summarize the customer spotlight.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

According to the Salesforce shared responsibility model, which category of security features includes foundational infrastructure like multi-tenancy and Hyperforce that are managed entirely by Salesforce?

- [x] **A. Foundationals** ✅
- [ ] B. Configurables
- [ ] C. Enhancables
- [ ] D. Pillars

**Answer:** A

> [!TIP]
>
> **Why:** Foundationals are built into the platform and are Salesforce's responsibility. They include multi-tenancy, network security, site reliability and Hyperforce. Configurables are managed by customers, Enhanceables are add-on products, and 'Pillars' is not a layer name.

### Question 2

Which statement best describes the shared responsibility model between Salesforce and a customer regarding data protection?

- [ ] A. Salesforce is solely responsible for all data security, including user permissions and individual record integrity.
- [ ] B. The customer is responsible for maintaining site reliability and network security, while Salesforce manages data backups.
- [x] **C. Protecting data is a partnership where Salesforce provides secure infrastructure and the customer manages access and governance.** ✅
- [ ] D. Security is managed entirely by third-party add-on products, removing the responsibility from both Salesforce and the customer.

**Answer:** C

> [!TIP]
>
> **Why:** Salesforce provides secure infrastructure, and customers implement controls and manage user permissions. The other options assign responsibility wrongly or remove it entirely.

### Question 3

Which of the following are examples of Configurables?

- [x] **A. Multi-Factor Authentication (MFA)** ✅
- [x] **B. Sharing Rules** ✅
- [ ] C. Hyperforce
- [x] **D. Security Health Check** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** MFA, Sharing Rules and Security Health Check are built-in controls that the customer manages. Hyperforce is a Foundational managed by Salesforce.

### Question 4

Which products make up Shield?

- [x] **A. Event Monitoring, Platform Encryption, Field Audit Trail, Data Detect** ✅
- [ ] B. Security Center, Privacy Center, Archive, Backup & Recover
- [ ] C. Sandbox, Data Mask & Seed, Privacy Center, Archive
- [ ] D. Event Monitoring, Security Center, Data Mask & Seed, Archive

**Answer:** A

> [!TIP]
>
> **Why:** Shield has four SKUs: Event Monitoring, Platform Encryption, Field Audit Trail and Data Detect. The other options mix in products from other categories.

### Question 5

Which tool finds sensitive information such as PII hidden in long text fields?

- [ ] A. Field Audit Trail
- [x] **B. Data Detect** ✅
- [ ] C. Archive
- [ ] D. Event Monitoring

**Answer:** B

> [!TIP]
>
> **Why:** Data Detect locates sensitive data, including PII in long text fields. Field Audit Trail tracks changes, Archive offloads records and Event Monitoring tracks user activity.

### Question 6

What does Security Center do?

- [x] **A. Collects over 80 permission and org configuration metrics into a single view and lets users alert on them** ✅
- [ ] B. Provisions Sandboxes with anonymized data
- [ ] C. Archives records to secondary storage
- [ ] D. Encrypts the entire database

**Answer:** A

> [!TIP]
>
> **Why:** Security Center consolidates over 80 metrics across orgs and supports alerts, policies, bulk data classification and risk assessments. The other options describe Data Mask & Seed, Archive and Platform Encryption.

### Question 7

Which Guardian category contains Sandbox, Data Mask & Seed and Privacy Center?

- [ ] A. Data Security
- [x] **B. Data Compliance** ✅
- [ ] C. Data Resilience
- [ ] D. Foundationals

**Answer:** B

> [!TIP]
>
> **Why:** Sandbox, Data Mask & Seed and Privacy Center are Data Compliance tools. Shield and Security Center are Data Security, and Backup & Recover and Archive are Data Resilience.

### Question 8

What happens to records moved by Archive?

- [ ] A. They are permanently deleted
- [x] **B. They move to secure secondary storage in a read-only state and remain searchable and viewable in production** ✅
- [ ] C. They are anonymized and copied to a Sandbox
- [ ] D. They are encrypted and hidden from users

**Answer:** B

> [!TIP]
>
> **Why:** Archive removes data bloat by offloading records that meet predefined criteria. The records stay viewable and searchable in production, so they remain audit-ready.

### Question 9

A customer needs to honor a Right to Be Forgotten request and automate deletion of unneeded records. Which product fits?

- [ ] A. Backup & Recover
- [x] **B. Privacy Center** ✅
- [ ] C. Event Monitoring
- [ ] D. Security Center

**Answer:** B

> [!TIP]
>
> **Why:** Privacy Center captures consent, honors requests such as Right to Be Forgotten, and automates deletion and obfuscation of records.

### Question 10

Which are Data Resilience tools?

- [x] **A. Backup & Recover** ✅
- [x] **B. Archive** ✅
- [ ] C. Platform Encryption
- [ ] D. Data Mask & Seed

**Answer:** A, B

> [!TIP]
>
> **Why:** Backup & Recover and Archive are the Data Resilience tools. Platform Encryption is Data Security, and Data Mask & Seed is Data Compliance.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A, B, D |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover the Salesforce Guardian Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/discover-the-trusted-services-architecture)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [⬅️ Previous **2️⃣ Learn the Developer Services Architecture**](../02-learn-the-developer-services-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
