# Advanced Agentic Workflow Architecture

> [!NOTE]
>
> Study guide for the Trailhead module [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture) · 4 sections · 43 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣7️⃣ MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide**](../37-master-pbo-data-360-operational-excellence-hands-on-lab-part/README.md) · [↪️ Next **3️⃣9️⃣ Advanced Integration, Security, and Trust**](../39-advanced-integration-security-and-trust/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Your Demo Org and Slide Template](01-get-your-demo-org-and-slide-template/README.md) · 12 questions
   - This unit gets you ready for the Agentforce trail and its 5-day live training. You provision a demo org from a template called Agentforce NOW Workshop - Headless 360 & Agentforce Vibes. You can get it either through OrgFarm or through Solutions Workspace. Then you turn on Einstein, Agentforce Agents and Data Cloud, and create a baseline agent called Customer Support Assistant from an Agent Script. You also get the slide template for the capstone executive presentation. You use the demo org throughout the trail to practice features hands-on, such as state variables in Agentforce Builder. The unit takes about 15 minutes to read, but org provisioning can take much longer.
2. [2️⃣ Operationalize Hybrid Reasoning and Agent Script](02-operationalize-hybrid-reasoning-and-agent-script/README.md) · 10 questions
   - This unit explains how to move from fragile, prompt-only agents ("doom-prompting") to a compiled agent graph that combines LLM reasoning with deterministic business rules, using Agent Script in Agentforce 360. You learn where to use non-deterministic versus deterministic logic, how to manage state with variables, how to prevent parameter drift by binding action outputs to inputs, how to gate transitions, how to hydrate reasoning by running actions first, how to keep business logic in actions, how to test with simulation mode and tracing, and how to avoid common pitfalls such as variable scope, latency and missing context.
3. [3️⃣ Explore Advanced Context Engineering for Unstructured Data](03-explore-advanced-context-engineering-for-unstructured-data/README.md) · 10 questions
   - This unit explains how to turn enterprise "dark data" (diagrams, flowcharts, complex tables, Slack threads, annotated PDFs) into usable agent memory. It covers the advanced context pipeline (AI-assisted extraction, perspective tuning, native integration), agentic RAG, the four components of high-precision grounding (ensemble retrievers, advanced retriever mode, semantic search, inline citations), and troubleshooting patterns for moving a pilot into production. It takes about 5 minutes to read.
4. [4️⃣ Scale Enterprise Data Models in Data 360](04-scale-enterprise-data-models-in-data-360/README.md) · 11 questions
   - This unit explains how to scale enterprise data models in Data 360 so Agentforce agents can act on trusted, well-structured data. It covers moving Data 360 from a system of record to a system of action, the three layers of the semantic layer (data, metadata, semantics), three calculated insight patterns, the pass-by-reference flow pattern, zero-copy federation with governance controls, and a troubleshooting table of common pitfalls (permissions, slow queries, authentication failures, sensitive data exposure).

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Your Demo Org and Slide Template

- [ ] Name both ways to get a demo org (OrgFarm and Solutions Workspace) and what each needs (Okta login; TTID for Solutions Workspace).
- [ ] Remember the OrgFarm expiry limit of 30 days and the 30-day expiry without an opportunity in Solutions Workspace.
- [ ] Know the setup order: turn on Einstein, refresh, turn on Agentforce Agents, then run Data Cloud Setup (Retry on the metadata error).
- [ ] Know the steps to create the agent: Agentforce Studio, New from Script, Create Agent and Save, Select User, Commit Version, Activate.
- [ ] Know what blue and red dots in the Explorer pane mean.
- [ ] Know the slide template and the Messaging Guidebook.
- [ ] Know the help channel: #agentforce-now-in-a-box.

### Operationalize Hybrid Reasoning and Agent Script

- [ ] Explain doom-prompting and why a compiled agent graph is preferred.
- [ ] Distinguish deterministic from non-deterministic logic and give examples of each.
- [ ] Describe parameter drift and the context-variable fix.
- [ ] Write the wire transfer gate with `transition to @subagent.escalate`.
- [ ] Explain hydrating reasoning by running actions before instructions.
- [ ] Explain why the action owns the decision.
- [ ] Contrast Simulation mode and tracing, and list simulation limitations.
- [ ] Recall the pitfalls: variable scope, 10-second delays, reasoning without context.

### Explore Advanced Context Engineering for Unstructured Data

- [ ] Name five types of dark data.
- [ ] List the three pipeline stages and what each does.
- [ ] Explain how agentic RAG differs from standard RAG.
- [ ] Name the four high-precision grounding components and their roles.
- [ ] Match each problem (incorrect answers, visual gaps, outdated info, interpretation conflicts) to its fix.
- [ ] Explain faithfulness score vs. context relevance score.
- [ ] Recall the Tableau Next features for Conversational Analytics tuning.

### Scale Enterprise Data Models in Data 360

- [ ] Explain how Data 360 moves from system of record to system of action.
- [ ] Define data, metadata, and semantics with an example of each.
- [ ] Name the three calculated insight patterns and when to use each.
- [ ] Describe pass-by-reference and the Anchor vs Context outputs of a split-output flow.
- [ ] Explain what zero-copy federation is and its benefits.
- [ ] List the three governance safeguards: Agent user profile, audit trails, Trust Layer.
- [ ] Recall the four pitfalls with their symptoms and fixes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣7️⃣ MASTER PBO - Data 360 Operational Excellence Hands-On Lab Participant Guide**](../37-master-pbo-data-360-operational-excellence-hands-on-lab-part/README.md) · [↪️ Next **3️⃣9️⃣ Advanced Integration, Security, and Trust**](../39-advanced-integration-security-and-trust/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
