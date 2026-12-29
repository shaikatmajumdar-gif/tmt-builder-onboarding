# Explore Advanced Context Engineering for Unstructured Data

> [!NOTE]
>
> Section 3 of 4 · Module [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture) · original page: [Explore Advanced Context Engineering for Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/explore-advanced-context-engineering-for-unstructured-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to turn enterprise "dark data" (diagrams, flowcharts, complex tables, Slack threads, annotated PDFs) into usable agent memory. It covers the advanced context pipeline (AI-assisted extraction, perspective tuning, native integration), agentic RAG, the four components of high-precision grounding (ensemble retrievers, advanced retriever mode, semantic search, inline citations), and troubleshooting patterns for moving a pilot into production. It takes about 5 minutes to read.

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **2️⃣ Operationalize Hybrid Reasoning and Agent Script**](../02-operationalize-hybrid-reasoning-and-agent-script/README.md) · [↪️ Next **4️⃣ Scale Enterprise Data Models in Data 360**](../04-scale-enterprise-data-models-in-data-360/README.md)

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

### 1. Unlocking dark data

- Dark data is enterprise knowledge that traditional systems and standard keyword search cannot access or interpret.
- Examples: parts diagrams with specs and callouts; flowcharts of multi-step troubleshooting; complex tables in large service manuals; Slack conversations where engineers solved edge cases; annotated PDFs with handwritten field-technician notes.
- Advanced context engineering turns these unstructured files into actionable agent memory, so agents move from following rules to actively solving problems.

### 2. The advanced context pipeline

- The pipeline lets you process documents in hours instead of days.
- AI-assisted extraction: automatically brings in accurate context from complex visuals such as parts diagrams, using LLM-based parsing to read labels and preserve table structures.
- Perspective tuning: configure context so agents interpret the same content from multiple business perspectives, for example a Service view versus a Sales view of the same technical manual.
- Native integration: native connectors ingest data from SharePoint, Google Drive and Zendesk directly into the vector database within Data 360.

### 3. Implementing agentic RAG

- Standard RAG simply fetches text. Agentic RAG makes the agent an intelligent orchestrator.
- The agent autonomously decides when to search external knowledge bases, reformulates vague queries, and evaluates retrieved information for relevance. It does not wait for a perfect keyword match.
- Benefits: handles ambiguous questions without escalation, synthesizes information from multiple sources, and provides built-in validation through inline citations.

### 4. Key components of high-precision grounding

- Ensemble retrievers: combine multiple data sources (such as case history and technical bulletins) and search types into a single prompt action to find the most relevant information.
- Advanced retriever mode: automatically rewrites vague user queries before searching the index, for example turning "It's not working" into "Product troubleshooting and error diagnosis".
- Semantic search: uses vector embeddings to search by meaning and intent, not just keywords.
- Inline citations: platform-native validation for every claim in a generated response, so users can verify claims instantly.

### 5. Troubleshooting context engineering

- Incorrect answers despite having the documentation: in the Agentforce Testing Center, check the faithfulness score (is the agent inventing facts?) and the context relevance score (is search returning the wrong documents?).
- Visual data gaps: if the agent can't find information in complex diagrams, make sure AI-assisted extraction is enabled during ingestion so labels and callouts are read.
- Outdated information: use native connectors for SharePoint or Google Drive for real-time syncing and version control.
- Interpretation conflicts: if different teams need different explanations of the same document, use perspective tuning to create specialized views (for example sales vs. service) of the same knowledge base.
- For Conversational Analytics (the Data Analysis Subagent), interpretation conflicts can be improved with Semantic Model tuning and calibration in Tableau Next: Business Preferences, Q&A Calibration and Optimize Model. The unit refers to the related Design Semantic Models for AI Readiness content.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dark data | Enterprise knowledge in complex unstructured formats (diagrams, flowcharts, tables, chats, annotated PDFs) that traditional systems and keyword search cannot interpret. |
| AI-assisted extraction | Pipeline stage that uses LLM-based parsing to read labels and callouts in visuals and preserve table structures during ingestion. |
| Perspective tuning | Configuring context so agents interpret the same content from different business perspectives, such as Service vs. Sales. |
| Native integration | Native connectors (SharePoint, Google Drive, Zendesk) that ingest data into the vector database within Data 360. |
| Agentic RAG | RAG in which the agent orchestrates retrieval: decides when to search, reformulates vague queries, and evaluates relevance of results. |
| Ensemble retrievers | Retrievers that combine multiple data sources and search types into a single prompt action. |
| Advanced retriever mode | Feature that automatically rewrites vague user queries before searching the index. |
| Semantic search | Search using vector embeddings to match meaning and intent rather than keywords only. |
| Inline citations | Platform-native validation attached to claims in a generated response, letting users verify them. |
| Faithfulness score | Testing Center metric indicating whether the agent is sticking to the source or inventing facts. |
| Context relevance score | Testing Center metric indicating whether search returns the right documents. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name five types of dark data.
- [ ] List the three pipeline stages and what each does.
- [ ] Explain how agentic RAG differs from standard RAG.
- [ ] Name the four high-precision grounding components and their roles.
- [ ] Match each problem (incorrect answers, visual gaps, outdated info, interpretation conflicts) to its fix.
- [ ] Explain faithfulness score vs. context relevance score.
- [ ] Recall the Tableau Next features for Conversational Analytics tuning.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When an agent provides incorrect answers despite having access to documentation, which advanced tool should an architect use to identify knowledge gaps?

- [ ] A. Apex debug logs
- [x] **B. RAG Quality Analysis and the Agentforce Testing Center** ✅
- [ ] C. Standard Salesforce reports
- [ ] D. The LLM’s public training log

**Answer:** B

> [!TIP]
>
> **Why:** The unit points to the Agentforce Testing Center (with RAG quality metrics such as faithfulness and context relevance) to diagnose why answers are wrong. Apex debug logs, standard reports and an LLM's public training log don't measure retrieval or grounding quality.

### Question 2

A company notices their agent frequently provides inaccurate information to users, even though the relevant technical manuals are correctly ingested into the knowledge base. Which troubleshooting step should an architect take to identify the specific reason for these inaccuracies?

- [ ] A. Adjust the LLM temperature settings to more strictly align the agent with the provided knowledge base text.
- [ ] B. Implement perspective tuning to ensure the agent interprets the technical manuals from the correct viewpoint.
- [x] **C. Use the Agentforce Testing Center to analyze the faithfulness score and context relevance score to determine if the agent is inventing facts.** ✅
- [ ] D. Enable native connectors for external data sources to ensure the agent has access to the most recent version-controlled procedures.

**Answer:** C

> [!TIP]
>
> **Why:** Faithfulness (is the agent inventing facts?) and context relevance (is search returning wrong documents?) diagnose the cause. Perspective tuning addresses interpretation conflicts, native connectors address outdated information, and temperature changes are not the diagnostic step described.

### Question 3

Which pipeline stage uses LLM-based parsing to read labels and preserve table structures from parts diagrams?

- [ ] A. Perspective tuning
- [x] **B. AI-assisted extraction** ✅
- [ ] C. Native integration
- [ ] D. Inline citations

**Answer:** B

> [!TIP]
>
> **Why:** AI-assisted extraction reads labels and callouts in complex visuals and preserves tables. Perspective tuning changes interpretation, native integration handles ingestion connectors, and inline citations validate responses.

### Question 4

Sales and Service teams need different explanations of the same technical manual. What should you use?

- [ ] A. Ensemble retrievers
- [ ] B. Advanced retriever mode
- [x] **C. Perspective tuning** ✅
- [ ] D. Native connectors

**Answer:** C

> [!TIP]
>
> **Why:** Perspective tuning creates specialized views (e.g., sales vs. service) over the same knowledge base.

### Question 5

An agent references old procedures. Which fix does the unit recommend?

- [x] **A. Use native connectors for SharePoint or Google Drive for real-time syncing and version control** ✅
- [ ] B. Enable inline citations
- [ ] C. Turn on semantic search
- [ ] D. Rewrite the prompt manually

**Answer:** A

> [!TIP]
>
> **Why:** Native connectors keep content synced and version-controlled. Citations and semantic search don't fix stale source content.

### Question 6

Which are behaviors of agentic RAG rather than standard RAG?

- [x] **A. The agent autonomously decides when to search external knowledge bases** ✅
- [x] **B. The agent reformulates vague queries** ✅
- [ ] C. The agent only fetches text matching exact keywords
- [x] **D. The agent evaluates retrieved information for relevance** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Agentic RAG makes the agent an orchestrator that decides when to search, reformulates queries and evaluates relevance. Waiting for exact keyword matches is the limitation it removes.

### Question 7

Which component automatically rewrites "It's not working" into "Product troubleshooting and error diagnosis" before searching the index?

- [x] **A. Advanced retriever mode** ✅
- [ ] B. Inline citations
- [ ] C. Ensemble retrievers
- [ ] D. AI-assisted extraction

**Answer:** A

> [!TIP]
>
> **Why:** Advanced retriever mode rewrites vague user queries. Ensemble retrievers combine sources and search types instead.

### Question 8

What do ensemble retrievers do?

- [x] **A. Combine multiple data sources and search types into a single prompt action** ✅
- [ ] B. Provide a citation for each claim
- [ ] C. Read handwritten notes in PDFs
- [ ] D. Tune the semantic model in Tableau Next

**Answer:** A

> [!TIP]
>
> **Why:** Ensemble retrievers merge sources such as case history and technical bulletins and different search types into one prompt action.

### Question 9

An agent can't find information contained in callouts of complex diagrams. What is the most likely fix?

- [x] **A. Ensure AI-assisted extraction is enabled during document ingestion** ✅
- [ ] B. Lower the context relevance score
- [ ] C. Add more Slack channels
- [ ] D. Disable semantic search

**Answer:** A

> [!TIP]
>
> **Why:** Visual data gaps are resolved by enabling AI-assisted extraction at ingestion so labels and callouts are read.

### Question 10

For Conversational Analytics (Data Analysis Subagent), which Tableau Next features help improve interpretation conflicts?

- [x] **A. Business Preferences** ✅
- [x] **B. Q&A Calibration** ✅
- [x] **C. Optimize Model** ✅
- [ ] D. Ensemble retrievers

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists Business Preferences, Q&A Calibration and Optimize Model as semantic model tuning and calibration features. Ensemble retrievers belong to RAG grounding.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | A, B, D |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Advanced Context Engineering for Unstructured Data](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/explore-advanced-context-engineering-for-unstructured-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [⬅️ Previous **2️⃣ Operationalize Hybrid Reasoning and Agent Script**](../02-operationalize-hybrid-reasoning-and-agent-script/README.md) · [↪️ Next **4️⃣ Scale Enterprise Data Models in Data 360**](../04-scale-enterprise-data-models-in-data-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
