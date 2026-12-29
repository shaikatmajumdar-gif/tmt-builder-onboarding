# Defend Data 360 Architecture

> [!NOTE]
>
> Section 1 of 1 · Module [Data 360 Technical Objection Handling: Quick Look](https://trailhead.salesforce.com/content/employee/modules/data-360-technical-objection-handling-quick-look) · original page: [Defend Data 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-technical-objection-handling-quick-look/defend-data-360-architecture)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches Solution Engineers and Specialist AEs how to defend Data 360 architecture when customers push back. Customers often compare Data 360 with their existing data lakes, legacy Master Data Management (MDM) systems and standalone AI tools. You practice with Slackbot as an AI sparring partner. You set a skeptical persona, such as an Enterprise Architect or CIO, then work through six scenarios. They cover Zero Copy, the Key Ring and identity resolution, Data Spaces and ABAC, Insights, RAG with Agentforce, and Segmentation and Activation. The unit takes about 5 minutes and ends with a challenge.

---
---

[↩️ Back to **Data 360 Technical Objection Handling: Quick Look**](../README.md)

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

### 1. Learning objectives and purpose

- Apply your knowledge of Data 360's core architecture to confidently handle common technical customer objections.
- Use Slackbot to simulate customer conversations and practice objection handling.
- Knowing the features is only the first step. The real test is how well you defend the architecture when a customer pushes back.
- Customers will compare Data 360 to their existing data lakes, legacy MDM systems and standalone AI tools.

### 2. Setting up the Slackbot sparring partner

- Open Slackbot and paste the persona prompt. Choose a role for the skeptic, such as Enterprise Architect, and a role for yourself, such as Solution Engineer.
- The prompt tells Slackbot to give a tough technical objection on a topic you supply. The objection might say Data 360 won't work for the enterprise, is too expensive or is redundant.
- You respond, and Slackbot grades you on accuracy, conciseness and architectural best practices. It then asks a follow-up question and keeps replies brief and conversational.
- Paste the scenario prompts one at a time.
- Slackbot may produce stubborn or inaccurate objections. To end the roleplay, tell Slackbot to 'stop this scenario'. If it gives no feedback, ask for feedback.

### 3. Scenario 1: Data ingestion and Zero Copy

- Customer context: Snowflake is the enterprise data lake.
- Explain Zero Copy Data Federation. Customers do not need to physically copy petabytes of transaction history into Salesforce.
- Use External Data Lake Objects to create reference pointers. This keeps storage costs down while giving access to live data.

### 4. Scenario 2: Data modeling and unification (Key Ring vs Golden Record)

- Customer context: a legacy MDM system already exists.
- Contrast the MDM Golden Record with the Data 360 Key Ring.
- MDM is destructive. It picks one best email and ignores the others.
- Data 360 is non-destructive. It keeps all contact points linked to the Unified Individual. This makes it flexible for Marketing, Sales and Service contexts.

### 5. Scenario 3: Governance and security

- Customer context: a global brand that cannot let European marketers see North American data and cannot expose PII to service agents.
- Use Data Spaces for macro-level logical partitioning.
- Then explain Attribute-Based Access Control (ABAC) using Data Tagging.
- Use Dynamic Data Masking to obfuscate PII, such as Social Security Numbers, from specific users in real time.

### 6. Scenario 4: Insights and performance

- Customer concern: compute cost and latency when calculating Lifetime Value and real-time website clicks.
- Complex, historical metrics such as Lifetime Value should use Calculated Insights on optimized batch schedules. This saves Data Services or Flex Credits.
- Real-time website clicks should use Streaming Insights or Real-Time Insights to drive immediate actions.

### 7. Scenario 5: Agentforce and trusted AI

- Customer concern: LLM hallucinations and agents giving incorrect answers about complex policies.
- Explain Retrieval Augmented Generation (RAG).
- Data 360 ingests unstructured data, such as 50-page policy PDFs, and chunks it.
- Vector Search Indexes then ground the AI agent in trusted, enterprise-specific knowledge.

### 8. Scenario 6: Segmentation and activation

- Customer fears: sending a B2C retail promo to a B2B corporate email, bypassing a system-level opt-out, and passing complex 1:N purchase history into flat marketing tables.
- Defend the Hybrid Strategy. Marketers filter the audience on the Unified Individual to evaluate aggregate metrics.
- They set the Activation Membership to output the standard Individual. This strictly preserves source-specific consent and context.
- Data 360 handles 1:N Related Attributes, such as a list of recent purchases, by automatically packaging them as JSON code blocks. Downstream marketing platforms can parse them easily.

### 9. Summary

- Objection handling is a muscle that must be trained.
- Practicing with Slackbot prepares you to articulate the value of Zero Copy, the Key Ring model, Data Spaces, optimized Insights, RAG-powered Agentforce and secure Segmentation and Activation in real customer meetings.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Zero Copy Data Federation | Accessing data in an external platform, such as a Snowflake data lake, without physically copying it into Salesforce. |
| External Data Lake Object | An object that creates a reference pointer to external data. It keeps storage costs down and gives access to live data. |
| Golden Record | The MDM approach of choosing one best value, such as one email, and ignoring the others. This is destructive. |
| Key Ring | The Data 360 approach that keeps all contact points linked to the Unified Individual. It is non-destructive. |
| Unified Individual | The unified profile that links a person's contact points across sources. |
| Data Space | A mechanism for macro-level logical partitioning of data, for example by region or brand. |
| Attribute-Based Access Control (ABAC) | Access control based on attributes, implemented with Data Tagging. |
| Dynamic Data Masking | Real-time obfuscation of PII, such as Social Security Numbers, from specific users. |
| Calculated Insights | Complex, historical, multidimensional metrics, such as Lifetime Value, that run on optimized batch schedules. |
| Streaming Insights / Real-Time Insights | Insights for real-time events, such as website clicks, that drive immediate actions. |
| Retrieval Augmented Generation (RAG) | A technique that grounds an AI agent in trusted, enterprise-specific knowledge retrieved from ingested, chunked unstructured data. |
| Vector Search Index | An index over chunked unstructured data. It is used to retrieve relevant content to ground the agent. |
| Hybrid Strategy | Filtering an audience on the Unified Individual while setting Activation Membership to the standard Individual to preserve consent and context. |
| Related Attributes (1:N) | One-to-many data, such as recent purchases. Data 360 packages it as JSON code blocks for activation. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain Zero Copy and External Data Lake Objects against a Snowflake data lake objection.
- [ ] I can contrast the destructive MDM Golden Record with the non-destructive Key Ring.
- [ ] I can describe Data Spaces, ABAC, Data Tagging and Dynamic Data Masking.
- [ ] I can choose Calculated Insights or Streaming/Real-Time Insights depending on the metric.
- [ ] I can explain RAG, chunking and Vector Search Indexes for grounding Agentforce.
- [ ] I can defend the Hybrid Strategy and the JSON packaging of 1:N Related Attributes.
- [ ] I know how to set up the Slackbot persona, stop a scenario and ask for feedback.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary benefit of using a Slackbot to practice technical objection handling?

- [ ] A. It automatically builds Data 360 dashboards for your customer.
- [ ] B. It generates custom SQL code for complex Calculated Insights.
- [x] **C. It simulates realistic, dynamic customer scenarios so you can safely test your knowledge.** ✅
- [ ] D. It permanently masks your customer's PII data.

**Answer:** C

> [!TIP]
>
> **Why:** Slackbot acts as a sparring partner. It plays a skeptical CIO or Enterprise Architect so you can practice in a safe environment. It does not build dashboards, generate SQL or mask data.

### Question 2

What is the primary reason a Technical Seller must understand Data 360's distinct architectural concepts?

- [ ] A. To write complex SQL queries for legacy database migrations.
- [ ] B. To bypass the need for any data transforms or harmonization during implementation.
- [ ] C. To manually configure physical servers and storage nodes for the customer's tenant.
- [x] **D. To effectively counter common technical objections regarding data duplication, rigid data models, and enterprise security governance.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Sellers must defend the architecture against objections about duplication (Zero Copy), rigid models (Key Ring) and governance (Data Spaces, ABAC). The other options describe tasks that are not the seller's role or are not true.

### Question 3

A customer uses Snowflake as their data lake and worries about copying petabytes of transaction history. What should you explain?

- [x] **A. Zero Copy Data Federation with External Data Lake Objects as reference pointers** ✅
- [ ] B. They must migrate all history into Salesforce first
- [ ] C. Use Calculated Insights to compress the data
- [ ] D. Use Data Spaces to archive the history

**Answer:** A

> [!TIP]
>
> **Why:** Zero Copy lets Data 360 reference live data in place through External Data Lake Objects. This keeps storage costs down. The other options do not address copying.

### Question 4

How does the Data 360 Key Ring differ from an MDM Golden Record?

- [ ] A. Both are destructive
- [ ] B. The Golden Record keeps all contact points, and the Key Ring keeps one
- [x] **C. The Key Ring is non-destructive and keeps all contact points linked to the Unified Individual, while MDM picks one best value** ✅
- [ ] D. The Key Ring only works for Marketing

**Answer:** C

> [!TIP]
>
> **Why:** MDM is destructive because it picks one best email and ignores the rest. Data 360 keeps all contact points linked, which makes it flexible across Marketing, Sales and Service.

### Question 5

Which combination addresses a requirement to keep European marketers from seeing North American data and to hide PII from service agents?

- [ ] A. Zero Copy and Vector Search Indexes
- [x] **B. Data Spaces for logical partitioning, plus ABAC with Data Tagging and Dynamic Data Masking** ✅
- [ ] C. Streaming Insights and Calculated Insights
- [ ] D. Key Ring and Golden Record

**Answer:** B

> [!TIP]
>
> **Why:** Data Spaces partition data at the macro level. ABAC through Data Tagging and Dynamic Data Masking obfuscates PII in real time for specific users.

### Question 6

Which approach fits Lifetime Value versus real-time website clicks?

- [ ] A. Streaming Insights for Lifetime Value and Calculated Insights for clicks
- [x] **B. Calculated Insights on batch schedules for Lifetime Value, and Streaming or Real-Time Insights for clicks** ✅
- [ ] C. Calculated Insights for both
- [ ] D. Zero Copy for both

**Answer:** B

> [!TIP]
>
> **Why:** Complex historical metrics suit optimized batch Calculated Insights, which saves Data Services or Flex Credits. Real-time clicks need Streaming or Real-Time Insights to trigger immediate actions.

### Question 7

How do you address concerns about LLM hallucinations about complex customer policies?

- [x] **A. Retrieval Augmented Generation, where unstructured data such as policy PDFs is ingested and chunked and Vector Search Indexes ground the agent** ✅
- [ ] B. Disable the agent
- [ ] C. Use Dynamic Data Masking on the policies
- [ ] D. Use Calculated Insights to write the answers

**Answer:** A

> [!TIP]
>
> **Why:** RAG grounds the agent in trusted, enterprise-specific knowledge. Data 360 ingests unstructured data, chunks it and retrieves it through Vector Search Indexes.

### Question 8

In the Hybrid Strategy for segmentation and activation, what is done to preserve consent and context?

- [ ] A. Filter on the standard Individual and activate the Unified Individual
- [x] **B. Filter the audience on the Unified Individual, and set the Activation Membership to the standard Individual** ✅
- [ ] C. Copy all profiles into a Golden Record
- [ ] D. Remove all opt-outs

**Answer:** B

> [!TIP]
>
> **Why:** Filtering on the Unified Individual gives aggregate metrics. Outputting the standard Individual strictly preserves source-specific consent and context, which avoids mixing B2C and B2B or bypassing opt-outs.

### Question 9

How does Data 360 deliver 1:N Related Attributes, such as recent purchases, to flat-table marketing platforms?

- [ ] A. It drops them
- [x] **B. It packages them automatically as JSON code blocks that downstream platforms can parse** ✅
- [ ] C. It requires manual CSV exports
- [ ] D. It converts them into a single Golden Record

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 automatically packages 1:N Related Attributes as JSON code blocks for easy parsing downstream.

### Question 10

Which are correct ways to run a Slackbot practice session? Select all that apply.

- [x] **A. Paste the persona prompt first, then paste the scenario prompts one at a time** ✅
- [x] **B. Tell Slackbot to 'stop this scenario' when you want to end the roleplay** ✅
- [x] **C. Ask for feedback if Slackbot does not provide any** ✅
- [ ] D. Assume every Slackbot objection is technically accurate

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit says to set the persona and then paste scenarios one at a time. It also says to use 'stop this scenario' to end a roleplay and to ask for feedback if none is given. Slackbot may give stubborn or inaccurate objections, so you shouldn't assume they are accurate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Defend Data 360 Architecture](https://trailhead.salesforce.com/content/employee/modules/data-360-technical-objection-handling-quick-look/defend-data-360-architecture)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Technical Objection Handling: Quick Look**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
