# Store Information About Your Customers

> [!NOTE]
>
> Section 1 of 2 · Module [Accounts and Contacts](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience) · original page: [Store Information About Your Customers](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/accounts-and-contacts-lightning)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce stores information about customers using accounts and contacts. Accounts are the companies you do business with, and contacts are the people who work there. You also learn about person accounts for individual customers, walk through creating a business account (Get Cloudy) with two contacts (Alan Johnson and Leung Chan), see how to log a call in the Activity Timeline, and review best practices for keeping account and contact data healthy.

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [↪️ Next **2️⃣ Badges**](../02-badges/README.md)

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

### 1. Accounts and contacts basics

- Accounts are companies you are doing business with. Contacts are the people who work for those companies.
- Accounts and contacts are related to many other standard objects, so they are among the most important objects in Salesforce.
- A business account's record shows company information plus related records, such as people who work there, deals in progress, service requests (cases), past meetings or calls, and uploaded documents.
- A contact record lists the person's employer (account), email address, and phone number. It can have its own related lists, such as cases the contact filed, meetings, and call logs.
- Contacts for an account are listed below that account's record details. You can also find them on the Contacts tab in the Recent Contacts list.
- Most account information is also available in the Salesforce mobile app. Tap Accounts, search, and tap the account.

### 2. Person accounts

- A person account is a special account type for doing business with a single individual, such as a solo contractor or an individual consumer.
- Person accounts are similar to business accounts. But they record information about one individual, so they do not have their own contacts.
- This unit assumes business accounts only, but almost everything applies to both types.

### 3. Creating an account and contacts (Get Cloudy example)

- Open the Accounts tab (choose the Sales app in the app picker if you don't see it) and click New.
- The example account is: Account Name Get Cloudy, Phone 775-555-5309, Account Number 117, Account Site Single Location, Type Customer - Direct, Industry Consulting, Billing City Reno, Billing State/Province NV. Then click Save.
- On the account record, scroll to Contacts and click New. Add Alan Johnson (Sales Manager, phone (720) 444-1229, alan@gogetcloudy.com), then click Save & New.
- Add Leung Chan (Marketing Manager, leung@gogetcloudy.com), then click Save.
- Creating contacts from the account's Contacts related list ties them to that account.

### 4. Tracking customer interactions

- Records are only as useful as the data in them. Keep a running record of interactions so you and your coworkers know when you last worked with a customer, what was discussed, and what is scheduled.
- To log a call, open the contact record (e.g. Leung Chan), find the Activity Timeline, click Log a Call, enter the details, and click Save.

### 5. Best practices

- Know your company's naming conventions for accounts. They help you find companies, show relationships (for example franchise hierarchies), and tell whether a company or individual already exists.
- Always associate contacts with an account. Contacts without accounts (private contacts) are hidden from all users except you and your system administrators, so they are easy to forget, hard to find, and useless to colleagues.
- Don't let inactive accounts and contacts get lost. Report on those with no activity in the last 30, 60, or 90 days. They may be ripe for a new product, or you may exclude them from list views, reports, and campaigns.
- Maintain active ownership. If an owner changed roles or left the company, find a new owner for the account and its contacts.
- Keep records updated. Enter any new information about an account, contact, or lead into Salesforce.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Account | A company (or, for a person account, an individual) that you are doing business with. |
| Contact | A person who works for an account, stored with details such as employer, email, and phone number. |
| Person account | A special account type for doing business with a single individual. It does not have its own contacts. |
| Private contact | A contact not associated with any account. It is visible only to its owner and system administrators. |
| Activity Timeline | The section of a record where you log calls and see meetings and other interactions. |
| Related list | A list of records connected to an account or contact, such as cases, contacts, or activities. |
| Naming conventions | Company-established rules for naming accounts. They help with finding records, showing relationships, and avoiding duplicates. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define account, contact, and person account, and explain how they relate
- [ ] Remember that person accounts don't have their own contacts
- [ ] List the steps to create an account and add contacts from its Contacts related list
- [ ] Know how to log a call from the Activity Timeline
- [ ] Explain why private contacts (no account) are a problem
- [ ] Recall the five best practices: naming conventions, associate contacts with accounts, review inactive records, maintain ownership, keep records updated

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the relationship between accounts and contacts in Salesforce?

- [ ] A. Accounts are people and contacts are companies
- [x] **B. Accounts are companies you do business with and contacts are the people who work for them** ✅
- [ ] C. Accounts and contacts are the same thing
- [ ] D. Contacts are deals in progress for an account

**Answer:** B

> [!TIP]
>
> **Why:** Accounts store companies you do business with, and contacts store the people who work at them. The other options reverse or confuse the definitions.

### Question 2

What is a person account?

- [ ] A. An account owned by a single sales rep
- [x] **B. A special account type used for doing business with a single individual** ✅
- [ ] C. A contact with no account
- [ ] D. A user's personal Salesforce profile

**Answer:** B

> [!TIP]
>
> **Why:** A person account records an individual customer, such as a solo contractor or consumer. A contact with no account is a private contact, which is a different thing.

### Question 3

Which statement about person accounts is true?

- [ ] A. They have many contacts
- [x] **B. They don't have their own contacts** ✅
- [ ] C. They can only be created by administrators
- [ ] D. They can't be used with the mobile app

**Answer:** B

> [!TIP]
>
> **Why:** Because a person account represents one individual, it does not have its own contacts.

### Question 4

Who can see a contact that is not associated with any account?

- [ ] A. All users
- [ ] B. Only users in the same role
- [x] **C. Only the owner and system administrators** ✅
- [ ] D. Nobody

**Answer:** C

> [!TIP]
>
> **Why:** Private contacts are hidden from all users except you and your system administrators, so always associate contacts with an account.

### Question 5

Where do you click to log a call with a contact?

- [x] **A. Activity Timeline on the contact record, then Log a Call** ✅
- [ ] B. The Accounts tab, then Delete
- [ ] C. The app picker
- [ ] D. The Billing City field

**Answer:** A

> [!TIP]
>
> **Why:** Open the contact record, find the Activity Timeline, click Log a Call, enter details, and Save.

### Question 6

You are creating contacts from an account's Contacts related list and want to add another right after saving the first. Which button do you use?

- [ ] A. Save
- [x] **B. Save & New** ✅
- [ ] C. Cancel
- [ ] D. Log a Call

**Answer:** B

> [!TIP]
>
> **Why:** Save & New saves the current contact and opens a blank form. The unit uses it between Alan and Leung.

### Question 7

Which are recommended best practices for accounts and contacts? (Select all that apply.)

- [x] **A. Follow company naming conventions for accounts** ✅
- [ ] B. Leave contacts without accounts so they stay private
- [x] **C. Report on accounts and contacts with no activity in 30, 60, or 90 days** ✅
- [x] **D. Find new owners for records owned by people who left the company** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Naming conventions, inactivity reports, and active ownership are all recommended. Leaving contacts without accounts is discouraged because they become hidden and useless to colleagues.

### Question 8

If you don't see the Accounts tab in your Trailhead Playground, what should you do?

- [ ] A. Create a new org
- [x] **B. Select Sales from the app picker** ✅
- [ ] C. Ask a colleague to log in
- [ ] D. Click Log a Call

**Answer:** B

> [!TIP]
>
> **Why:** The Accounts tab is available in the Sales app, which you select from the app picker.

### Question 9

Why might you create a report of accounts and contacts with no recent activity?

- [ ] A. To delete them automatically
- [x] **B. To find inactive customers who may be ready for a new product or should be excluded from list views, reports, and campaigns** ✅
- [ ] C. To convert them into person accounts
- [ ] D. To change their naming conventions

**Answer:** B

> [!TIP]
>
> **Why:** Inactive records help you decide whether to re-engage customers or exclude them so you can focus on active customers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A, C, D |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Store Information About Your Customers](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/accounts-and-contacts-lightning)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [↪️ Next **2️⃣ Badges**](../02-badges/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
