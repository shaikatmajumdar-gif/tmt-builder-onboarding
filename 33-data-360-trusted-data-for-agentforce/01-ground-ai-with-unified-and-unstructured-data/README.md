# Ground AI with Unified and Unstructured Data

> [!NOTE]
>
> Section 1 of 3 · Module [Data 360 Trusted Data for Agentforce](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce) · original page: [Ground AI with Unified and Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/ground-ai-with-unified-and-unstructured-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why Data 360 is the prerequisite for trustworthy AI with Agentforce. Without deep context about the customer and the business, an agent can only give generic answers. Data 360 consolidates disparate data sources into unified customer profiles (structured data grounded in the Customer 360 Data Model). It also ingests and indexes unstructured data such as PDFs, HTML, social content, web content and chat logs, so agents can be grounded with Retrieval Augmented Generation (RAG). Combining both kinds of data turns a generic chatbot into a trusted, context-aware agent that gives accurate, personalized answers.

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [↪️ Next **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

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

### 1. The prerequisite for trustworthy AI

- Customers are excited about generative AI and autonomous agents, but worry about hallucinations and data security.
- Position Data 360 as the prerequisite for trustworthy AI. The most helpful AI is grounded in trusted, accurate and relevant data.
- Without deep contextual awareness of the customer and the business, an agent can only give generic responses.
- Data 360 is the foundation of a strong Agentforce implementation. It provides tools such as zero-copy data federation and the ingestion and indexing of unstructured data.

### 2. Grounding with unified structured data

- An agent first needs to know exactly who it is interacting with.
- Data 360 consolidates disparate data sources into unified profiles of customers or accounts that supercharge AI and Agentforce.
- Grounding Agentforce in the Customer 360 Data Model gives the agent a unified view of the customer's structured data. Examples are current loyalty tier, recent purchase history, calculated lifetime value and open support cases.
- This unified structured data is the baseline context the agent uses to make intelligent, customer-specific decisions. It provides the who and the what.

### 3. The power of unstructured data

- Enterprises hold large amounts of knowledge trapped in text-heavy files.
- Data 360 can ingest unstructured data such as PDFs, HTML files, social media content, web content and chat logs.
- Once this data is in Data 360, agents can be grounded with Retrieval Augmented Generation (RAG).
- RAG improves AI responses by grounding them in unstructured data, which makes them more relevant and accurate.

### 4. Business value for the enterprise

- When pitching Agentforce powered by Data 360, emphasize combining structured and unstructured data.
- Agents can look at unstructured data such as emails, support tickets and knowledge articles to answer customer questions more accurately.
- Example: the agent knows a customer holds an Auto Policy (structured). It can also search and read the 50-page policy PDF (unstructured) to say whether rental car coverage is included in that plan.
- Combining unified profiles with unstructured knowledge turns a generic chatbot into a trusted, context-aware Agentforce agent.
- Organizations can then deploy agents that give accurate, personalized, context-aware resolutions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The Salesforce platform that unifies disparate data sources into unified profiles and ingests and indexes unstructured data. It is the foundation for trustworthy Agentforce. |
| Grounding | Giving an AI agent trusted, relevant business and customer data as context so its responses are accurate rather than generic or hallucinated. |
| Unified profile | A consolidated view of a customer or account built from disparate data sources. |
| Customer 360 Data Model | The data model that Agentforce is grounded in to get a unified view of a customer's structured data. |
| Structured data | Record-style data such as CRM records, loyalty tier, purchase history, lifetime value and open cases. |
| Unstructured data | Text-heavy content such as PDFs, HTML files, social media content, web content, chat logs, emails, knowledge articles and call transcripts. |
| Retrieval Augmented Generation (RAG) | A technique that grounds AI responses in unstructured data, making them more relevant and accurate. |
| Zero-copy data federation | A Data 360 capability for accessing data without copying it. It helps provide the context agents need. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why Data 360 is the prerequisite for trustworthy AI.
- [ ] I can describe how unified profiles and the Customer 360 Data Model ground Agentforce.
- [ ] I can give examples of structured and unstructured data.
- [ ] I can say what RAG does and why it improves responses.
- [ ] I can explain the business value of combining structured and unstructured data, using the Auto Policy example.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why is Data 360 considered a foundational prerequisite for deploying Agentforce?

- [ ] A. It provides the pre-built prompt templates for the LLM.
- [ ] B. It replaces the need for a CRM by storing all data externally.
- [ ] C. It automatically generates the Python code required to run the agent.
- [x] **D. It consolidates disparate sources into unified profiles to provide trusted, accurate context for the AI.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Data 360 consolidates disparate data sources into unified profiles, which gives the agent trusted, accurate context. The unit does not say it provides prompt templates, replaces the CRM or generates Python code.

### Question 2

How does Retrieval Augmented Generation (RAG) utilizing unstructured data improve an AI agent's performance?

- [x] **A. It improves responses by grounding them in complex files like PDFs and chat logs, making answers more relevant and accurate.** ✅
- [ ] B. It allows the agent to execute real-time payment transactions.
- [ ] C. It converts all unstructured PDFs into strictly structured relational database tables.
- [ ] D. It permanently deletes PII from the LLM's training data.

**Answer:** A

> [!TIP]
>
> **Why:** RAG grounds responses in unstructured data such as PDFs and chat logs, so answers are more relevant and accurate. It does not run payments, convert files into tables or delete PII from training data.

### Question 3

What problem does grounding an agent in trusted data primarily address?

- [x] **A. Generic responses and hallucination concerns** ✅
- [ ] B. Slow network speeds
- [ ] C. Lack of user licenses
- [ ] D. Missing page layouts

**Answer:** A

> [!TIP]
>
> **Why:** Without contextual awareness an agent gives only generic responses. Customers also worry about hallucinations, and grounding in trusted data addresses both.

### Question 4

Which are examples of structured data an agent gains access to through the Customer 360 Data Model? (Select all that apply.)

- [x] **A. Loyalty tier** ✅
- [x] **B. Recent purchase history** ✅
- [ ] C. A 50-page policy PDF
- [x] **D. Open support cases** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Loyalty tier, purchase history, lifetime value and open cases are structured data. A PDF is unstructured.

### Question 5

Which of these unstructured data types can Data 360 ingest? (Select all that apply.)

- [x] **A. PDFs** ✅
- [x] **B. HTML files** ✅
- [x] **C. Chat logs** ✅
- [x] **D. Web content** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists PDFs, HTML files, social media content, web content and chat logs as unstructured data that Data 360 can ingest.

### Question 6

In the Auto Policy example, what does the unstructured data add?

- [ ] A. It tells the agent that the customer holds an Auto Policy.
- [x] **B. It lets the agent read the specific policy PDF to say whether rental car coverage is included.** ✅
- [ ] C. It deletes the policy from the CRM.
- [ ] D. It sets the customer's loyalty tier.

**Answer:** B

> [!TIP]
>
> **Why:** The structured data shows the customer holds the policy. The unstructured 50-page PDF lets the agent answer detailed coverage questions.

### Question 7

What does unified structured data provide to an agent?

- [x] **A. The who and the what, as baseline context for customer-specific decisions** ✅
- [ ] B. Only generic answers
- [ ] C. A replacement for the LLM
- [ ] D. Automatic code generation

**Answer:** A

> [!TIP]
>
> **Why:** Unified structured data tells the agent who the customer is and what they have or have done. That is the baseline context for customer-specific decisions.

### Question 8

Which Data 360 capabilities help solve the problem of generic AI responses?

- [x] **A. Zero-copy data federation** ✅
- [x] **B. Ingestion and indexing of unstructured data** ✅
- [ ] C. Manual copy-pasting of records into prompts
- [ ] D. Disabling knowledge articles

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit names zero-copy data federation and the ingestion and indexing of unstructured data as the tools Data 360 provides.

### Question 9

What transforms a generic chatbot into a trusted, context-aware Agentforce agent?

- [x] **A. Combining unified profiles with unstructured knowledge** ✅
- [ ] B. Using only unstructured data
- [ ] C. Using only a larger model
- [ ] D. Removing CRM data

**Answer:** A

> [!TIP]
>
> **Why:** The unit says the synthesis of unified profiles and unstructured knowledge makes the agent trusted and context-aware. Either data type alone is not enough.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | A |
| 4 | A, B, D |
| 5 | A, B, C, D |
| 6 | B |
| 7 | A |
| 8 | A, B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Ground AI with Unified and Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/data-360-trusted-data-for-agentforce/ground-ai-with-unified-and-unstructured-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Trusted Data for Agentforce**](../README.md) · [↪️ Next **2️⃣ Ingest and Process Unstructured Data**](../02-ingest-and-process-unstructured-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
