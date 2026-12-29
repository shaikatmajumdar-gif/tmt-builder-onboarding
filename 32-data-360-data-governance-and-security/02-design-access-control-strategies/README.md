# Design Access Control Strategies

> [!NOTE]
>
> Section 2 of 4 · Module [Data 360 Data Governance and Security](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security) · original page: [Design Access Control Strategies](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/design-access-control-strategies)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the dual-layer access control model in Data 360. Role-based access control (RBAC) uses standard permission sets to decide which features a user can use. Data policies, often called attribute-based access control (ABAC), decide which data a user can see at the object, field, and row levels. You learn the four standard permission sets and what each one allows. You also learn how the default Allow All (day zero) policy works and how to replace it with granular policies. Finally, you see how policies are enforced differently in Profile Explorer, Query Editor, segmentation, and calculated insights.

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **1️⃣ Partition Data with Data Spaces**](../01-partition-data-with-data-spaces/README.md) · [↪️ Next **3️⃣ Implement Data Tagging and Classification**](../03-implement-data-tagging-and-classification/README.md)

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

### 1. The dual layer of access control

- Data 360 uses two layers. RBAC controls feature access through standard permission sets. Data policies (often called ABAC) control data visibility at the object, field, and row levels.
- A data space is only the first step. You must also define who can perform which actions and which data they can view.
- Permission sets control which features a user can access, such as building segments. They do not control which data the user can see.

### 2. Standard permission sets (RBAC)

- Data Cloud Architect: full access to Data 360, including setup, mapping, data streams, identity resolution, and insights.
- Data Cloud Activation Manager: manages the overall segmentation strategy, including creating both segments and activation targets.
- Data Cloud Activation Specialist: creates segments and activations but cannot create or edit activation targets.
- Data Cloud User: view-only. Users can look at features like Data Explorer or Profile Explorer. They are restricted from Data Cloud Setup and have limited ability to create or edit configurations.
- Best practice: assign the least-privileged permission set that fits the user's persona.

### 3. Data policies and the Allow All policy

- Out of the box, Data 360 includes a default Allow All policy (also called a day zero policy). It lets users see all objects in their assigned data spaces.
- To lock down visibility, create granular data policies. Then delete the default Allow All policy, or narrow its scope to specific users.
- Once the default policy is removed, data in a data space is restricted unless an explicit policy allows it.

### 4. Levels of granular enforcement

- Object-level security (OLS) restricts access to entire objects. Field-level security (FLS) restricts specific fields (columns). An example is hiding a Credit Score field.
- Row-level security (RLS) restricts access to specific records based on user attributes. An example is a service rep who sees only customer records for their assigned geographic region.

### 5. Policy enforcement across features

- Profile Explorer and Query Editor: enforcement is strict. If a user has FLS access to only some fields, the query returns results only for the permitted fields.
- In these tools, a user who searches for a field value restricted by an RLS policy cannot view the data.
- If an FLS policy is applied to a primary key or fully qualified key, queries for that profile fail.
- Segmentation: OLS and FLS are strictly enforced. Without access to the target data model object (DMO), the segment fails to save.
- Segmentation does not enforce RLS when you create a segment. The segmentation engine considers all records in the object when it calculates the audience, even rows the builder cannot view.
- Calculated insights (CI): a user may see all metadata when creating a CI. If a policy denies access to the underlying objects or fields, the CI fails to validate and save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| RBAC | Role-based access control. In Data 360 it grants access to features through standard permission sets. |
| ABAC | Attribute-based access control. Context-aware, policy-driven access, implemented through data policies that govern data visibility. |
| Allow All policy | The default out-of-the-box (day zero) policy that lets users see all objects in their assigned data spaces. Delete it or narrow its scope to lock down data. |
| Object-level security (OLS) | Restricts access to entire objects. |
| Field-level security (FLS) | Restricts access to specific fields (columns), such as a Credit Score field. |
| Row-level security (RLS) | Restricts access to specific records based on user attributes, such as geographic region. |
| Data Cloud Architect | Standard permission set with full access to Data 360, including setup, mapping, data streams, identity resolution, and insights. |
| Data Cloud Activation Manager | Standard permission set that manages segmentation strategy, including creating segments and activation targets. |
| Data Cloud Activation Specialist | Standard permission set that creates segments and activations but cannot create or edit activation targets. |
| Data Cloud User | View-only standard permission set with no access to Data Cloud Setup. |
| Calculated insight (CI) | A metric-style calculation. It fails to validate and save if the user lacks access to the underlying objects or fields. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the difference between RBAC (permission sets) and data policies (ABAC).
- [ ] Name the four standard permission sets and what each allows.
- [ ] Explain why you should assign the least-privileged permission set.
- [ ] Describe the default Allow All policy and how to replace it.
- [ ] Define OLS, FLS, and RLS with an example of each.
- [ ] Explain how Profile Explorer and Query Editor enforce FLS and RLS.
- [ ] Remember that FLS on a primary key or fully qualified key makes queries for that profile fail.
- [ ] Remember that segmentation enforces OLS and FLS but not RLS at creation.
- [ ] Explain why a calculated insight fails to save when the user lacks access to the underlying data.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which standard permission set grants a user full access to Data 360, including setup, mapping, data streams, identity resolution, and insights?

- [ ] A. Data Cloud Aware Specialist
- [ ] B. Data Cloud Activation Manager
- [ ] C. Data Cloud User
- [x] **D. Data Cloud Architect** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Data Cloud Architect gives full access to Data 360. Activation Manager covers segmentation and activation targets. Data Cloud User is view-only. Data Cloud Aware Specialist is not a permission set in this unit.

### Question 2

If a user queries an object in the Query Editor but only has FLS access to a subset of fields, how is the policy enforced?

- [ ] A. The query fails.
- [x] **B. The query returns results for the permitted fields.** ✅
- [ ] C. The user sees all fields, but the restricted data is masked.
- [ ] D. FLS policies are bypassed within the Query Editor.

**Answer:** B

> [!TIP]
>
> **Why:** Enforcement in Query Editor and Profile Explorer is strict, and results include only the permitted fields. The query fails only if FLS is applied to a primary key or fully qualified key. Restricted fields are not masked, and FLS is not bypassed.

### Question 3

Which permission set lets a user create segments and activations but not create or edit activation targets?

- [x] **A. Data Cloud Activation Specialist** ✅
- [ ] B. Data Cloud Activation Manager
- [ ] C. Data Cloud Architect
- [ ] D. Data Cloud User

**Answer:** A

> [!TIP]
>
> **Why:** The Activation Specialist can create segments and activations but is restricted from activation targets. The Activation Manager can also create activation targets.

### Question 4

What does the default Allow All (day zero) policy do?

- [ ] A. Blocks all users from every data space
- [x] **B. Lets users see all objects in their assigned data spaces** ✅
- [ ] C. Applies row-level security by region
- [ ] D. Grants every user the Data Cloud Architect permission set

**Answer:** B

> [!TIP]
>
> **Why:** Allow All lets users see all objects in their assigned data spaces. It is a data visibility policy, not a permission set, and it does not restrict anything.

### Question 5

Which steps move an org from the default state to a tightly governed one? (Select all that apply.)

- [x] **A. Create granular data policies** ✅
- [x] **B. Delete the Allow All policy or narrow its scope to specific users** ✅
- [ ] C. Assign every user the Data Cloud User permission set
- [ ] D. Add more users to the Data Cloud Architect permission set

**Answer:** A, B

> [!TIP]
>
> **Why:** Create granular policies, then delete or narrow Allow All. After that, data is restricted unless a policy explicitly allows it. Permission sets control feature access, not data visibility.

### Question 6

A marketer builds a segment on a DMO they have no access to under OLS. What happens?

- [ ] A. The segment saves and ignores OLS
- [x] **B. The segment fails to save** ✅
- [ ] C. The segment saves but returns zero records
- [ ] D. The segment saves with fields masked

**Answer:** B

> [!TIP]
>
> **Why:** OLS and FLS are strictly enforced in segmentation. Without access to the target DMO, the segment fails to save.

### Question 7

How is row-level security (RLS) treated when a segment is created?

- [ ] A. It is strictly enforced, so only visible rows are counted
- [x] **B. It is not enforced, and the segmentation engine considers all records in the object** ✅
- [ ] C. It makes the segment fail to save
- [ ] D. It is enforced only for Data Cloud Architects

**Answer:** B

> [!TIP]
>
> **Why:** RLS policies are not enforced during segment creation. The engine calculates the audience across all records, even rows the builder cannot view.

### Question 8

A user lacks access to the underlying fields of a calculated insight because of a policy. What happens when they try to create the CI?

- [ ] A. The CI saves with the restricted fields hidden
- [x] **B. The CI fails to validate and save** ✅
- [ ] C. The CI saves but cannot be run
- [ ] D. The policy is ignored because the user can see the metadata

**Answer:** B

> [!TIP]
>
> **Why:** A user may see all the metadata, but the CI fails to validate and save if a policy denies access to the underlying objects or fields.

### Question 9

What happens when an FLS policy is applied to a primary key or fully qualified key?

- [x] **A. Queries for that profile fail** ✅
- [ ] B. Queries return only the key field
- [ ] C. The policy is ignored
- [ ] D. Only RLS is applied instead

**Answer:** A

> [!TIP]
>
> **Why:** If an FLS policy is applied to a primary key or fully qualified key, queries for that profile fail.

### Question 10

Which statement best describes the dual-layer model?

- [ ] A. Permission sets control data visibility, and data policies control feature access
- [x] **B. Permission sets (RBAC) control feature access, and data policies (ABAC) control data visibility at the object, field, and row levels** ✅
- [ ] C. Both layers control only feature access
- [ ] D. Data policies replace permission sets entirely

**Answer:** B

> [!TIP]
>
> **Why:** RBAC through standard permission sets grants feature access. Data policies govern what data users can see. The two layers work together.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Design Access Control Strategies](https://trailhead.salesforce.com/content/employee/modules/data-360-data-governance-and-security/design-access-control-strategies)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Data Governance and Security**](../README.md) · [⬅️ Previous **1️⃣ Partition Data with Data Spaces**](../01-partition-data-with-data-spaces/README.md) · [↪️ Next **3️⃣ Implement Data Tagging and Classification**](../03-implement-data-tagging-and-classification/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
