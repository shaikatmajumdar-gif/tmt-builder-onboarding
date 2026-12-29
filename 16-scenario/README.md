# Scenario

> [!NOTE]
>
> Link · original page: [Scenario](https://docs.google.com/document/d/1BNtuu_pcjfWSxJA29sn-P6bv4cFFid3hMdmYSoUfsJU)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the business scenario behind the Data 360 Foundations hands-on lab (Participant Guide v2.5, FY27). Contact data lives in Salesforce CRM, while extra contact information and Order data sit in a disconnected third-party eCommerce system. Because the two systems are separate, it is hard to understand a customer and their orders. The lab solves this by (1) building a unified view of each Contact, specifically Name and Email Address, and (2) making Order information available in CRM for each contact. The unit also covers the Pre Work you must finish before the activity: request a new CDO (Clean Demo Org), provision Data 360, and modify the existing Contact email addresses.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣5️⃣ Conversations, Objections, and Urgency Building**](../15-conversations-objections-and-urgency-building/README.md) · [↪️ Next **1️⃣7️⃣ The Business Data Problem and Strategic Value of Data 360**](../17-the-business-data-problem-and-strategic-value-of-data-360/README.md)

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

### 1. The business scenario

- Contact data is maintained in Salesforce CRM.
- Additional information about Contacts is held in a third-party eCommerce system that is disconnected from Salesforce CRM.
- Because the data is spread across two disconnected systems, it is very difficult to understand the Customer and their Orders.
- The lab uses this common problem to work through many key concepts of Data 360.

### 2. Problems to solve

- A unified view of each Contact, specifically the Name and Email Address.
- Make Order information available in CRM for each contact.

### 3. Pre Work overview

- Complete the Pre Work before the activity (the lab is the following day).
- Step 1: Request a new CDO (about 4 minutes hands-on plus about 1 minute waiting).
- Step 2: Provision Data 360 (about 1 minute hands-on plus 20-30 minutes waiting).
- Step 3: Modify existing Contacts (about 5 minutes hands-on).
- Once Data 360 provisioning has completed, the Pre Work is finalized.

### 4. Provisioning the demo environment (CDO)

- Request a new CDO (The Clean Demo Org) via Solutions Workspace; the estimated wait is 1 minute.
- Change your email address to your Salesforce domain and look out for an email verification.
- Navigate back to your Solutions workspace demo org and reset your password.

### 5. Provision Data 360

- Click the Setup icon and select Data Cloud Setup.
- Click Get Started in the lower left of the screen (you may need to scroll down). Estimated wait is about 30 minutes.
- While you wait, continue the Pre Work by modifying the Contact data.

### 6. Modify existing Contact data

- Use the App Launcher to select Sales, which launches the Sales app. If you do not see the Sales app, follow the additional steps in the guide before proceeding.
- Click Contacts and change the view to List View. If no Contacts are visible, change the view to All Contacts.
- Update all email addresses to the values given (tip: copy and paste).
- Marc Benioff: mbenioff@salesforce.demo.
- Acme contacts: Leanne Tomlin ltomlin@acme.demo, Howard Jones hjones@acme.demo, Edward Stamos estamos@acme.demo.
- Global Media contacts: Jon Amos jamos@globalmedia.demo, Carole White cwhite@globalmedia.demo, Geoff Minor gminor@globalmedia.demo.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The Salesforce platform (set up via Data Cloud Setup in this lab) used to unify data from CRM and external systems such as eCommerce. |
| CDO (Clean Demo Org) | A fresh demo org requested via Solutions Workspace and used as the lab environment. |
| Solutions Workspace | The place from which you request the CDO and return to reset your password. |
| Unified view | A single combined view of each Contact, here the Name and Email Address, drawn from CRM and the eCommerce system. |
| Sales app | The Salesforce app launched from the App Launcher where you edit Contacts for the Pre Work. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the scenario: CRM contacts plus a disconnected eCommerce system.
- [ ] State the two problems: unified Contact view (Name, Email) and Orders in CRM.
- [ ] List the three Pre Work steps and their timings.
- [ ] Know how to request a CDO and reset the password after changing email.
- [ ] Know the path Setup > Data Cloud Setup > Get Started and the 20-30 minute wait.
- [ ] Recall the Sales app and All Contacts list view steps.
- [ ] Remember the email domains: salesforce.demo, acme.demo, globalmedia.demo.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why is it difficult to understand a customer and their orders in the scenario?

- [ ] A. Contact data is missing from Salesforce CRM
- [x] **B. Contact and order information is spread across two disconnected systems** ✅
- [ ] C. The eCommerce system has no order data
- [ ] D. Data 360 is not yet licensed

**Answer:** B

> [!TIP]
>
> **Why:** CRM holds contact data while a disconnected third-party eCommerce system holds additional contact info and orders, so there is no single view.

### Question 2

Which are the two problems the lab solves?

- [x] **A. A unified view of each Contact (Name and Email Address)** ✅
- [x] **B. Make Order information available in CRM for each contact** ✅
- [ ] C. Migrate all CRM data to eCommerce
- [ ] D. Delete duplicate Accounts

**Answer:** A, B

> [!TIP]
>
> **Why:** The stated problems are a unified Contact view (Name and Email) and making Order information available in CRM. The other options are not part of the scenario.

### Question 3

What are the three Pre Work steps?

- [x] **A. Request a CDO, provision Data 360, modify existing Contacts** ✅
- [ ] B. Install a package, create Leads, build a report
- [ ] C. Request a CDO, create Opportunities, delete Contacts
- [ ] D. Provision Data 360, import Orders, build a flow

**Answer:** A

> [!TIP]
>
> **Why:** The Pre Work consists of requesting a new CDO, provisioning Data 360, and modifying existing Contact emails.

### Question 4

Which step has the longest waiting time?

- [ ] A. Request a new CDO
- [x] **B. Provision Data 360** ✅
- [ ] C. Modify existing Contacts
- [ ] D. Reset your password

**Answer:** B

> [!TIP]
>
> **Why:** Provisioning Data 360 takes about 20-30 minutes of waiting, versus about 1 minute for the CDO.

### Question 5

Where do you request the CDO?

- [x] **A. Via Solutions Workspace** ✅
- [ ] B. From the AppExchange
- [ ] C. From Setup in an existing org
- [ ] D. Via Trailhead Playground

**Answer:** A

> [!TIP]
>
> **Why:** The guide says to request a new CDO (The Clean Demo Org) via Solutions Workspace.

### Question 6

How do you start Data 360 provisioning?

- [ ] A. App Launcher > Data 360 > Install
- [x] **B. Setup icon > Data Cloud Setup > Get Started** ✅
- [ ] C. Setup > Users > New
- [ ] D. Contacts > List View > Provision

**Answer:** B

> [!TIP]
>
> **Why:** Click the Setup icon, select Data Cloud Setup, then click Get Started in the lower left (scroll down if needed).

### Question 7

What should you do while waiting for Data 360 to be provisioned?

- [ ] A. Nothing; wait idle
- [x] **B. Modify the Contact data** ✅
- [ ] C. Request another CDO
- [ ] D. Reset the org

**Answer:** B

> [!TIP]
>
> **Why:** The guide says to continue Pre Work by modifying the Contact data during provisioning.

### Question 8

What email is set for Leanne Tomlin?

- [x] **A. ltomlin@acme.demo** ✅
- [ ] B. ltomlin@globalmedia.demo
- [ ] C. leanne@acme.demo
- [ ] D. ltomlin@salesforce.demo

**Answer:** A

> [!TIP]
>
> **Why:** Leanne Tomlin is an Acme contact with ltomlin@acme.demo.

### Question 9

If no Contacts are visible in the Contacts list, what should you do?

- [ ] A. Create new Contacts
- [x] **B. Change the view to All Contacts** ✅
- [ ] C. Re-provision Data 360
- [ ] D. Log out and in

**Answer:** B

> [!TIP]
>
> **Why:** The guide says to change the view to All Contacts if none are visible.

### Question 10

Which contacts use the globalmedia.demo domain?

- [x] **A. Jon Amos** ✅
- [x] **B. Carole White** ✅
- [x] **C. Geoff Minor** ✅
- [ ] D. Howard Jones

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Jon Amos, Carole White and Geoff Minor are Global Media; Howard Jones is Acme (hjones@acme.demo).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Scenario](https://docs.google.com/document/d/1BNtuu_pcjfWSxJA29sn-P6bv4cFFid3hMdmYSoUfsJU)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣5️⃣ Conversations, Objections, and Urgency Building**](../15-conversations-objections-and-urgency-building/README.md) · [↪️ Next **1️⃣7️⃣ The Business Data Problem and Strategic Value of Data 360**](../17-the-business-data-problem-and-strategic-value-of-data-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
