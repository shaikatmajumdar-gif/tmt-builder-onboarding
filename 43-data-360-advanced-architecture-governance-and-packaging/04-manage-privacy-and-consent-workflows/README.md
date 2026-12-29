# Manage Privacy and Consent Workflows

> [!NOTE]
>
> Section 4 of 5 · Module [Data 360 Advanced Architecture, Governance and Packaging](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging) · original page: [Manage Privacy and Consent Workflows](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/manage-privacy-and-consent-workflows)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to architect Data 360 so customers can meet global privacy rules such as GDPR and CPRA. You learn three skills: (1) run Data Subject Rights (DSR) requests with the Consent API, (2) model and store consent preferences with the Privacy Data Model, and (3) honor "Do Not Share" and "Do Not Sell" requests by using a custom Individual DMO field and identity resolution reconciliation rules. The common thread is the Individual DMO. Data has to be related to it to be deleted, to carry consent, or to be filtered at segmentation time.

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **3️⃣ Secure Data with Private Connect**](../03-secure-data-with-private-connect/README.md) · [↪️ Next **5️⃣ Manage Sandboxes and Data Kit Deployments**](../05-manage-sandboxes-and-data-kit-deployments/README.md)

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

### 1. Ethical data architecture

- Customers must comply with strict global data protection and privacy regulations, for example the EU's GDPR and California's CPRA.
- A good Data 360 design respects data accessibility, handles usage preferences properly, and runs deletion workflows securely.
- Data 360 provides the framework to enforce these legal requirements globally.

### 2. Execute Data Subject Rights (DSR)

- Data 360 supports Data Deletion (the Right To Be Forgotten), Restriction of Processing, and Data Access and Export.
- To process a consumer's DSR request, use the Salesforce Consent API with the Individual ID as the identifying parameter.
- Critical architectural rule: data must be related to the Individual DMO to be included in a deletion. If personal data is mapped to a custom entity with no relationship to the Individual ID field, that data is NOT deleted in a Right To Be Forgotten request.
- Example: Samantha Smith has a Unified Individual profile made of two Source Individual profiles, with Individual IDs 1234 and 5678. To delete her data, NTO submits a deletion request to the Consent API using both 1234 and 5678 in the relevant parameters.

### 3. Architect consent management

- Consent preferences are ingested from their storage locations with standard Data 360 connectors. Locations include Marketing Cloud Engagement data extensions, Salesforce CRM, and external cloud storage.
- Map consent preferences to the standard objects in the Privacy Data Model.
- For email consent data, map to the Contact Point Consent DMO and the Communication Subscription Consent DMO. Also map the Party Identification object to create the required relationship with the Individual object.

### 4. Honor "Do Not Share" and "Do Not Sell"

- Laws such as the CPRA give consumers the right to restrict sharing their data with, or selling it to, third parties.
- Step 1: create a custom field in the Individual DMO to store the request data.
- Step 2: map your "Do Not Share" or "Do Not Sell" request data to that custom field.
- Step 3: use reconciliation rules in your Identity Resolution rulesets to determine how the data is processed and stored for Unified Individuals.
- Marketers then create a direct attribute based on the Unified Individual DMO field. They use it in segmentation to filter out opted-out customers before any audiences are provided to third parties.

### 5. Compliance wrap-up

- Map data correctly to the Individual DMO, use the Privacy Data Model for consent preferences, and use the Consent API. Together these let customers run DSR requests and honor global privacy laws.
- The next unit in the module covers testing these configurations safely by managing sandboxes and deploying with data kits.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Subject Rights (DSR) | Consumer rights over personal data, including Data Deletion (Right To Be Forgotten), Restriction of Processing, and Data Access and Export. |
| Consent API | The Salesforce API used with Data 360 to process DSR requests, using the Individual ID as the identifying parameter. |
| Individual DMO | The data model object representing a person. Data must be related to it to be included in deletion requests. |
| Privacy Data Model | The set of standard objects for storing consent preferences, such as Contact Point Consent and Communication Subscription Consent. |
| Contact Point Consent DMO | A Privacy Data Model object where email consent data is mapped. |
| Communication Subscription Consent DMO | A Privacy Data Model object where email consent data is mapped, alongside Contact Point Consent. |
| Party Identification | An object mapped to create the required relationship with the Individual object when ingesting consent data. |
| Reconciliation rules | Rules in Identity Resolution rulesets that determine how data is processed and stored for Unified Individuals. |
| Unified Individual | The resolved profile combining multiple Source Individual profiles. |
| Right To Be Forgotten | The data deletion right, for example under GDPR. |
| CPRA | California Privacy Rights Act, which gives consumers the right to restrict sharing and selling of their data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the DSR types: Data Deletion, Restriction of Processing, and Data Access and Export.
- [ ] I know the Consent API uses the Individual ID as its identifying parameter.
- [ ] I can state the rule that data must be related to the Individual DMO to be deleted.
- [ ] I can explain why both Source Individual IDs are submitted for a Unified Individual.
- [ ] I know which DMOs hold email consent and why Party Identification is mapped.
- [ ] I can list the three steps for Do Not Share and Do Not Sell: custom Individual field, map the data, reconciliation rules.
- [ ] I know marketers filter with a direct attribute on the Unified Individual field in segmentation.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What architectural mapping is strictly required to ensure a customer's personal data is successfully deleted during a Right To Be Forgotten request?

- [ ] A. The data must be temporarily masked.
- [x] **B. The data must be related to the Individual DMO.** ✅
- [ ] C. The data must be mapped to the Engagement Subject Area.
- [ ] D. The data must be stored in an Unstructured Data Lake Object.

**Answer:** B

> [!TIP]
>
> **Why:** Only data related to the Individual DMO is included in deletion. Masking, the Engagement Subject Area, and unstructured data lake objects are not what determines deletion.

### Question 2

How do you ensure that "Do Not Share" and "Do Not Sell" privacy requests are applied correctly to a customer's unified profile?

- [ ] A. You permanently encrypt the customer's email address.
- [ ] B. You delete the data stream associated with the customer.
- [ ] C. You bypass Identity Resolution entirely.
- [x] **D. You map the request data to a custom field on the Individual DMO and use reconciliation rules to store it on the Unified Individual DMO.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The request data goes into a custom Individual DMO field. Identity Resolution reconciliation rules then decide how it is stored on the Unified Individual. Encrypting email, deleting streams, or bypassing identity resolution doesn't apply the restriction.

### Question 3

Which API is used to process a consumer's Data Subject Rights request in Data 360?

- [x] **A. Consent API** ✅
- [ ] B. Metadata API
- [ ] C. Bulk API
- [ ] D. Streaming API

**Answer:** A

> [!TIP]
>
> **Why:** The Salesforce Consent API is used, with the Individual ID as the identifying parameter.

### Question 4

Which identifier is used as the identifying parameter when submitting a DSR request to the Consent API?

- [ ] A. Email address
- [x] **B. Individual ID** ✅
- [ ] C. Account ID
- [ ] D. Segment ID

**Answer:** B

> [!TIP]
>
> **Why:** The Individual ID is the identifying parameter.

### Question 5

Samantha Smith's Unified Individual consists of Source Individuals 1234 and 5678. How should NTO process her deletion request?

- [ ] A. Submit only ID 1234
- [ ] B. Submit the Unified Individual's name
- [x] **C. Submit a deletion request with both Individual IDs 1234 and 5678** ✅
- [ ] D. Delete the segment

**Answer:** C

> [!TIP]
>
> **Why:** NTO submits the deletion request to the Consent API using both Source Individual IDs, so all her data is covered.

### Question 6

Which DMOs should email consent data be mapped to in the Privacy Data Model? (Select all that apply.)

- [x] **A. Contact Point Consent** ✅
- [x] **B. Communication Subscription Consent** ✅
- [ ] C. Engagement Subject Area
- [ ] D. Unified Link Individual

**Answer:** A, B

> [!TIP]
>
> **Why:** Email consent data maps to the Contact Point Consent DMO and the Communication Subscription Consent DMO. Party Identification is also mapped to relate the data to Individual.

### Question 7

Which object is mapped to create the required relationship with the Individual object when ingesting consent data?

- [x] **A. Party Identification** ✅
- [ ] B. Case
- [ ] C. Opportunity
- [ ] D. Segment Membership

**Answer:** A

> [!TIP]
>
> **Why:** Party Identification is mapped to create the relationship with the Individual object.

### Question 8

Which are valid sources of consent preferences ingested with standard Data 360 connectors? (Select all that apply.)

- [x] **A. Marketing Cloud Engagement data extensions** ✅
- [x] **B. Salesforce CRM** ✅
- [x] **C. External cloud storage** ✅
- [ ] D. Only manual spreadsheets typed into segments

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists Marketing Cloud Engagement data extensions, Salesforce CRM, and external cloud storage as sources.

### Question 9

After the data model and identity resolution are configured for "Do Not Sell", how do marketers exclude opted-out customers?

- [x] **A. Create a direct attribute based on the Unified Individual DMO field and filter in segmentation** ✅
- [ ] B. Delete the Individual records
- [ ] C. Disable the Consent API
- [ ] D. Export all audiences and filter them manually

**Answer:** A

> [!TIP]
>
> **Why:** A direct attribute on the Unified Individual field is used to filter out opted-out customers during segmentation, before audiences are provided to third parties.

### Question 10

A customer maps personal data to a custom entity with no relationship to the Individual ID field. What happens in a Right To Be Forgotten request?

- [ ] A. The data is deleted automatically
- [x] **B. The data is not deleted** ✅
- [ ] C. The data is masked
- [ ] D. The request fails for all data

**Answer:** B

> [!TIP]
>
> **Why:** Data not related to the Individual DMO is not included in the deletion.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A, B |
| 7 | A |
| 8 | A, B, C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Manage Privacy and Consent Workflows](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-architecture-governance-and-packaging/manage-privacy-and-consent-workflows)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Architecture, Governance and Packaging**](../README.md) · [⬅️ Previous **3️⃣ Secure Data with Private Connect**](../03-secure-data-with-private-connect/README.md) · [↪️ Next **5️⃣ Manage Sandboxes and Data Kit Deployments**](../05-manage-sandboxes-and-data-kit-deployments/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
