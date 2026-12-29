# Secure Data with Private Connect

> [!NOTE]
>
> Section 3 of 5 · Module [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging) · original page: [Secure Data with Private Connect](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/secure-data-with-private-connect)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Data 360 protects data in transit at the network layer. It covers allowlists, how Private Connect for Data 360 uses AWS PrivateLink to build point-to-point connections that avoid the public internet, which sources it supports, and how Amazon S3 differs. S3 uses a bucket policy and the AWS backbone, not a dedicated Private Connect route. Read it to prepare for conversations with Enterprise Architects and IT stakeholders about how their data travels.

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **2️⃣ Understand the Open Lakehouse Data Pipeline**](../02-understand-the-open-lakehouse-data-pipeline/README.md) · [↪️ Next **4️⃣ Manage Privacy and Consent Workflows**](../04-manage-privacy-and-consent-workflows/README.md)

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

### 1. Security at the network layer

- Enterprise Architects and IT stakeholders always ask how data travels, so network security is a top priority when pitching Data 360.
- An allowlist defines the things a system trusts. It controls allowed traffic and rejects undefined traffic.
- Allowlists can be applied at different layers of the Open Systems Interconnection (OSI) model, including the application and network layers.

### 2. Private Connect for Data 360 and point-to-point integrations

- Private Connect for Data 360 prevents public internet access and secures data transfers at the network layer.
- It uses AWS PrivateLink to create a point-to-point network integration between your AWS virtual private cloud (VPC) and your Data 360 tenant.
- The result is a direct connection from Data 360 to external data sources, with no exposure of network traffic to the public internet.
- It supports dedicated private network routes for Snowflake (on AWS and Azure), Databricks (on Azure), Amazon Redshift, and Amazon MSK.
- This includes Salesforce-managed cross-cloud connections through Private Connect Multicloud for Data 360.
- Pitch: compliance teams cannot allow sensitive customer data to cross public internet routes. Private Connect gives a secure point-to-point tunnel between the external data platform and Data 360, so traffic stays off the public internet.

### 3. Connecting with Amazon S3

- Data 360 supports private network connectivity with S3 without a dedicated Private Connect network route.
- If the S3 bucket and the Data 360 instance are in the same AWS region, update the bucket policy to include the AWS VPC endpoint for Data 360 in that region.
- In that case, traffic uses a public IP but is guaranteed to stay on the AWS backbone and never traverse the public internet.
- If the S3 bucket is in a different region from the Data 360 tenant, access must occur via public IP.

### 4. Summary: contrasting the methods

- Snowflake, Redshift and similar platforms use Private Connect, which creates AWS PrivateLink point-to-point tunnels.
- S3 in the same region uses a bucket policy with the Data 360 VPC endpoint and native AWS backbone routing, with no Private Connect route needed.
- S3 across regions uses public IP access.
- The next unit moves from network security to data ethics, covering privacy and consent workflows.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Allowlist | A list defining what a system trusts. It permits defined traffic and rejects undefined traffic, and can be applied at different OSI layers. |
| OSI model | The Open Systems Interconnection model, a layered framework for network communication. Allowlists can be applied at its different layers. |
| Private Connect for Data 360 | A feature that uses AWS PrivateLink to create point-to-point private network routes between your VPC and your Data 360 tenant, avoiding the public internet. |
| AWS PrivateLink | The AWS technology that Private Connect uses to establish private point-to-point connectivity. |
| Virtual private cloud (VPC) | A private, isolated network in AWS that is connected to your Data 360 tenant through Private Connect. |
| Private Connect Multicloud for Data 360 | Salesforce-managed cross-cloud connections supported by Private Connect. |
| VPC endpoint for Data 360 | The regional AWS endpoint you add to an S3 bucket policy so same-region traffic stays on the AWS backbone. |
| AWS backbone | AWS's internal network. Same-region S3 traffic with Data 360 stays on it and never traverses the public internet. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define an allowlist and say that it can be applied at different OSI layers.
- [ ] I can explain that Private Connect uses AWS PrivateLink for point-to-point connections between a VPC and a Data 360 tenant.
- [ ] I can list the supported sources: Snowflake (AWS and Azure), Databricks (Azure), Amazon Redshift and Amazon MSK.
- [ ] I can mention Private Connect Multicloud for Data 360 for cross-cloud connections.
- [ ] I can describe the same-region S3 setup: update the bucket policy with the Data 360 VPC endpoint, and traffic stays on the AWS backbone.
- [ ] I know that cross-region S3 access uses public IP.
- [ ] I can pitch Private Connect to a compliance-focused stakeholder.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary function of an allowlist in a data architecture?

- [ ] A. To format unstructured data into rows and columns.
- [ ] B. To compress data files for faster ingestion.
- [ ] C. To automatically generate unique primary keys for new records.
- [x] **D. To define what a system trusts in order to control allowed traffic and reject undefined traffic.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** An allowlist defines what a system trusts, permitting defined traffic and rejecting everything else. The other options describe data formatting, compression and key generation, which are unrelated to network security.

### Question 2

How does Private Connect for Data 360 increase data security during ingestion?

- [x] **A. It provides a connection from Data 360 to your data source without exposing network traffic to the public internet.** ✅
- [ ] B. It temporarily masks all PII fields before transfer.
- [ ] C. It requires users to manually encrypt files using Platform Encryption.
- [ ] D. It converts all data into unstructured PDF files.

**Answer:** A

> [!TIP]
>
> **Why:** Private Connect uses AWS PrivateLink for a point-to-point connection that keeps traffic off the public internet. It does not mask PII, require manual encryption or convert file formats.

### Question 3

Which AWS technology does Private Connect for Data 360 use to establish point-to-point network integration?

- [x] **A. AWS PrivateLink** ✅
- [ ] B. AWS Glue
- [ ] C. Amazon CloudFront
- [ ] D. AWS Lambda

**Answer:** A

> [!TIP]
>
> **Why:** Private Connect uses AWS PrivateLink between your AWS VPC and your Data 360 tenant.

### Question 4

Which sources does Private Connect for Data 360 support with dedicated private network routes?

- [x] **A. Snowflake (on AWS and Azure)** ✅
- [x] **B. Databricks (on Azure)** ✅
- [x] **C. Amazon Redshift** ✅
- [x] **D. Amazon MSK** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are listed as supported, including Salesforce-managed cross-cloud connections through Private Connect Multicloud.

### Question 5

A customer's S3 bucket and Data 360 instance are in the same AWS region. What do you do to secure the connection?

- [ ] A. Create a dedicated Private Connect network route.
- [x] **B. Update the bucket policy to include the AWS VPC endpoint for Data 360 in that region.** ✅
- [ ] C. Convert the bucket to Azure storage.
- [ ] D. Nothing. Traffic always traverses the public internet.

**Answer:** B

> [!TIP]
>
> **Why:** S3 does not need a dedicated Private Connect route. Adding the regional Data 360 VPC endpoint to the bucket policy keeps traffic on the AWS backbone.

### Question 6

How does network traffic travel between Data 360 and an S3 bucket in the same region?

- [ ] A. Over the public internet, unencrypted.
- [x] **B. Via a public IP, but guaranteed to stay on the AWS backbone and never traverse the public internet.** ✅
- [ ] C. Through an Azure PrivateLink tunnel.
- [ ] D. Through a dedicated Private Connect route.

**Answer:** B

> [!TIP]
>
> **Why:** Same-region S3 traffic uses a public IP but stays on the AWS backbone. No dedicated Private Connect route is involved.

### Question 7

What happens if the S3 bucket is in a different region from the Data 360 tenant?

- [x] **A. Access occurs via public IP.** ✅
- [ ] B. Access occurs through PrivateLink automatically.
- [ ] C. Connection is impossible.
- [ ] D. The VPC endpoint is used as normal.

**Answer:** A

> [!TIP]
>
> **Why:** Cross-region S3 access must occur via public IP. The AWS backbone guarantee applies only within the same region.

### Question 8

Which statement best contrasts Snowflake and S3 private connectivity?

- [ ] A. Both require a dedicated Private Connect route.
- [x] **B. Snowflake uses a Private Connect route (PrivateLink). Same-region S3 uses a bucket policy with the VPC endpoint and AWS backbone routing.** ✅
- [ ] C. Snowflake uses public IP. S3 uses PrivateLink.
- [ ] D. Neither offers private connectivity.

**Answer:** B

> [!TIP]
>
> **Why:** Snowflake, Redshift and similar sources use Private Connect routes. S3 in the same region relies on a bucket policy and the AWS backbone.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | A |
| 4 | A, B, C, D |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Secure Data with Private Connect](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/secure-data-with-private-connect)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **2️⃣ Understand the Open Lakehouse Data Pipeline**](../02-understand-the-open-lakehouse-data-pipeline/README.md) · [↪️ Next **4️⃣ Manage Privacy and Consent Workflows**](../04-manage-privacy-and-consent-workflows/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
