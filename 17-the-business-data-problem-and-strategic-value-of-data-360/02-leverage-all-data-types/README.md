# Leverage All Data Types

> [!NOTE]
>
> Section 2 of 5 · Module [The Business Data Problem and Strategic Value of Data 360](https://trailhead.salesforce.com/content/employee/modules/the-business-data-problem-and-strategic-value-of-data-360) · original page: [Leverage All Data Types](https://trailhead.salesforce.com/content/employee/modules/the-business-data-problem-and-strategic-value-of-data-360/leverage-all-data-types)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why Data 360 matters for AI: it unifies structured data (tables, rows, columns with a predefined schema) and unstructured data (documents, emails, transcripts, media, feedback) in one framework. Structured data feeds unified profiles and segments. Unstructured data is ingested, broken into chunks and organized into a Search Index, so Agentforce can find the right passage and answer accurately using Retrieval-Augmented Generation (RAG). Bringing both together removes data silos and gives Agentforce the full context to resolve customer issues autonomously. The unit takes about 5 minutes.

---
---

[↩️ Back to **The Business Data Problem and Strategic Value of Data 360**](../README.md) · [⬅️ Previous **1️⃣ Uncover Untapped Data Opportunities with Data 360**](../01-uncover-untapped-data-opportunities-with-data-360/README.md) · [↪️ Next **3️⃣ Demonstrate Data 360’s Impact**](../03-demonstrate-data-360s-impact/README.md)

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

### 1. Learning objectives and big picture

- Articulate the strategic opportunity of unifying structured and unstructured data to eliminate data silos.
- Show how Data 360 is the necessary foundation for Agentforce to deliver autonomous, accurate customer resolutions.
- Accessing and unifying both data types turns data from a static record into a dynamic asset that powers intelligent decision-making and AI.

### 2. Structured data

- Structured data has a specific, consistent format that follows a predefined schema. It is organized in tables, rows and columns, so traditional databases can easily store, query and analyze it.
- Analogy: a well-organized Excel spreadsheet where every column has a header such as First Name or Order Amount.
- Examples: CRM records (standard Salesforce objects such as Leads, Contacts and Accounts); transactions (e-commerce purchase histories, Order IDs, SKU numbers); customer details (phone numbers, email addresses, zip codes).
- Data 360 typically uses structured data for unified profiles and segments.

### 3. Unstructured data

- Unstructured data lacks a predefined, rigid schema. Much of an enterprise's most valuable knowledge, such as the context behind decisions, customer relationship history and tribal knowledge, lives in Slack channels, emails, call transcripts, meeting notes and documents.
- Traditionally this context stayed trapped and was hard to search or operationalize alongside business records.
- Examples: documents (PDF contracts, invoices, legal documents, resumes); communications (email bodies, support case chat transcripts, call center audio); media (training videos, product review images); feedback (open-text survey responses, social media posts).
- Data 360 does not just store unstructured data. It 'reads' it: it ingests documents such as PDFs, emails and transcripts, breaks them into small searchable pieces called chunks, and organizes the chunks into a Search Index.
- This lets Agentforce understand the meaning of content, not just keywords. It can search thousands of files to find the exact paragraph needed to generate an accurate answer. This process is Retrieval-Augmented Generation (RAG).
- Library analogy: without Data 360 you get a list of 50 manuals. With Data 360 a research assistant who has read every page opens the right manual to the right page and tells you which button to press.

### 4. Why this matters to your customer

- Data 360 breaks down the silo between structured and unstructured data.
- Without Data 360: companies could act on what a customer bought (structured), but could not easily access the signed PDF contract or the sentiment of the last support call (unstructured).
- With Data 360: you can combine 'Customer bought Product X' (structured) with 'Customer emailed asking for a refund on Product X' (unstructured). This gives Agentforce the full context to resolve issues automatically.
- Together, the two data types provide complete, persistent context so agents and employees can make informed decisions and take autonomous action.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Structured data | Information with a consistent format that follows a predefined schema, organized in tables, rows and columns (for example CRM records, transactions). |
| Unstructured data | Information without a predefined, rigid schema, such as PDFs, emails, transcripts, audio, video, images and open-text feedback. |
| Chunks | Small, searchable pieces that Data 360 breaks ingested unstructured content into. |
| Search Index | The organized collection of chunks that lets Agentforce search content by meaning. |
| Retrieval-Augmented Generation (RAG) | A process in which Agentforce retrieves the relevant content (such as the exact paragraph) and uses it to generate a relevant, accurate answer. |
| Unified profile | A combined view of a customer that Data 360 typically builds from structured data. |
| Segment | A group of customers that Data 360 typically builds from structured data, used for targeting. |
| Data silo | Isolated data, such as structured records separated from unstructured content, that cannot be used together. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define structured and unstructured data and give three examples of each.
- [ ] I know Data 360 typically uses structured data for unified profiles and segments.
- [ ] I can explain how unstructured data is chunked and put into a Search Index.
- [ ] I can explain RAG and how it helps Agentforce give accurate answers.
- [ ] I can describe the situation with and without Data 360 for a customer's purchase and refund email.
- [ ] I can state the strategic value of unifying data: breaking silos so Agentforce has full context for autonomous resolution.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Beyond powering AI agents, how does Data 360 leverage Structured Data (such as CRM records and transaction logs) to drive business value?

- [ ] A. It converts the data into unstructured PDF documents for long-term archiving.
- [x] **B. It uses this information to build unified profiles and segments for better targeting.** ✅
- [ ] C. It randomly "chunks" the rows and columns to create a Search Index.
- [ ] D. It removes the predefined schema so the data becomes open-text feedback.

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 typically uses structured data for unified profiles and segments. Converting to PDFs, chunking rows to build a Search Index (that is for unstructured data), and removing the schema are not described.

### Question 2

A customer struggles to connect their transaction logs (Structured Data) with their signed PDF contracts (Unstructured Data). What is the primary strategic value of unifying these in Data 360?

- [ ] A. It converts the PDF contracts into Excel spreadsheets for easier filing.
- [x] **B. It gives Agentforce the full context needed to resolve issues automatically.** ✅
- [ ] C. It keeps the data in separate silos to ensure the sales team only sees the transaction logs.
- [ ] D. It removes the need for transaction logs so the business can focus solely on documents.

**Answer:** B

> [!TIP]
>
> **Why:** Unifying both data types breaks down silos and gives Agentforce full context for automatic resolution. The other options keep silos, convert formats or discard data, which is the opposite of the goal.

### Question 3

Which of the following are examples of structured data?

- [x] **A. Leads, Contacts and Accounts** ✅
- [x] **B. Order IDs and SKU numbers** ✅
- [ ] C. PDF contracts
- [ ] D. Call center audio recordings

**Answer:** A, B

> [!TIP]
>
> **Why:** CRM objects and transaction identifiers fit a predefined schema. PDF contracts and audio recordings are unstructured.

### Question 4

Which of the following are examples of unstructured data?

- [x] **A. Chat transcripts from support cases** ✅
- [ ] B. Zip codes
- [x] **C. Open-text survey responses** ✅
- [ ] D. Email addresses stored in a Contact field

**Answer:** A, C

> [!TIP]
>
> **Why:** Transcripts and open-text responses lack a rigid schema. Zip codes and email address fields are structured customer details.

### Question 5

What does Data 360 do with ingested unstructured documents so Agentforce can use them?

- [ ] A. Deletes them after summarizing
- [x] **B. Breaks them into chunks and organizes them into a Search Index** ✅
- [ ] C. Converts them into Leads and Contacts
- [ ] D. Stores them only as keyword lists

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 chunks documents and organizes the chunks into a Search Index, enabling meaning-based search rather than just keyword matching.

### Question 6

What does RAG stand for, and what does it let Agentforce do?

- [ ] A. Rapid Automated Grouping; sort records into segments
- [x] **B. Retrieval-Augmented Generation; find the exact relevant content and use it to generate an accurate answer** ✅
- [ ] C. Relational Account Gateway; link accounts to contacts
- [ ] D. Real-time Audience Generation; build unified profiles

**Answer:** B

> [!TIP]
>
> **Why:** RAG retrieves the relevant paragraph from indexed content and uses it to generate a relevant, accurate answer.

### Question 7

In the library analogy, what does Data 360 act like?

- [ ] A. A librarian who only lists 50 manuals
- [x] **B. A research assistant who has read every page and points to the exact paragraph** ✅
- [ ] C. A filing cabinet that locks books away
- [ ] D. A spreadsheet with column headers

**Answer:** B

> [!TIP]
>
> **Why:** Without Data 360 you just get a list of manuals. With it, the assistant has read everything and gives the exact answer, which describes RAG over a Search Index.

### Question 8

Without Data 360, which scenario best describes the problem for a company?

- [ ] A. It cannot store any purchase history
- [x] **B. It can act on what a customer bought but cannot easily access the signed PDF contract or the sentiment of the last support call** ✅
- [ ] C. It can only analyze unstructured data
- [ ] D. It has too few data silos

**Answer:** B

> [!TIP]
>
> **Why:** Structured purchase data is easy to act on, but unstructured context stays trapped in silos.

### Question 9

Where does much of an enterprise's 'tribal knowledge' typically live?

- [ ] A. Only in structured CRM tables
- [x] **B. In Slack channels, emails, call transcripts, meeting notes and documents** ✅
- [ ] C. In predefined schemas
- [ ] D. In segment definitions

**Answer:** B

> [!TIP]
>
> **Why:** This valuable context lives in unstructured sources, which Data 360 brings together with structured data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B |
| 4 | A, C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Leverage All Data Types](https://trailhead.salesforce.com/content/employee/modules/the-business-data-problem-and-strategic-value-of-data-360/leverage-all-data-types)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Business Data Problem and Strategic Value of Data 360**](../README.md) · [⬅️ Previous **1️⃣ Uncover Untapped Data Opportunities with Data 360**](../01-uncover-untapped-data-opportunities-with-data-360/README.md) · [↪️ Next **3️⃣ Demonstrate Data 360’s Impact**](../03-demonstrate-data-360s-impact/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
