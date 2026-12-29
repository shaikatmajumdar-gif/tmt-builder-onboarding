# Understand the Agentic Landscape

> [!NOTE]
>
> Section 1 of 3 · Module [The Value of Agent Fabric](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric) · original page: [Understand the Agentic Landscape](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric/understand-the-agentic-landscape)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why AI agents are multiplying across the enterprise and why that growth becomes a problem when it is unmanaged. It introduces the shift from digital transformation to agentic transformation. It lists the five sources of agent growth and defines agent sprawl and fragmented intelligence. It then covers the four main risks of unmanaged agents. It ends by setting up Agent Fabric, the agent control plane you will study in the next unit. Agent Fabric is meant to discover, manage and govern every agent, wherever it was built.

---
---

[↩️ Back to **The Value of Agent Fabric**](../README.md) · [↪️ Next **2️⃣ Explore Agent Fabric**](../02-explore-agent-fabric/README.md)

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

### 1. From digital transformation to agentic transformation

- Digital transformation moved paper and manual processes into the cloud.
- Agentic transformation is the next phase. It moves from using software to execute work to using AI agents, which are digital workers that act on your behalf to get things done.
- IDC projects that the number of actively deployed AI agents will exceed 1 billion worldwide by 2029.

### 2. Where the explosion of agents comes from

- Hyperscalers such as Google and AWS bundle agentic capabilities with their foundational models and provide the raw infrastructure for large-scale deployment.
- Embedded SaaS: agents are becoming a native feature of the software stack. Within a year, roughly 40% of enterprise apps, including marketing platforms, CRMs and HR systems, will have AI agents built in.
- Specialized platforms: purpose-built AI vendors offer turnkey agent solutions for specific functions, such as high-volume customer service or automated IT service management.
- In-house frameworks: teams build custom agents and workflows with frameworks such as CrewAI and LangGraph to handle complex multi-agent scenarios.
- New frontiers: startups and established players such as Anthropic and OpenAI are pushing autonomy further, with agent platforms capable of cross-application reasoning and long-term planning.

### 3. The innovation bottleneck: agent sprawl

- Deploying agents in silos without a centralized governance framework creates innovation silos. The rush to adopt new tools adds so much complexity and risk that innovation can halt.
- The early build-agents-anywhere approach helped teams move fast. It has now led to agent sprawl.
- Agent sprawl is like the earlier explosion of apps that produced tangled spaghetti code, which MuleSoft solved for APIs. It is now a challenge of fragmented intelligence.
- Agents built on different platforms have varying security guardrails and no unified strategy. This compounds technical debt and slows innovation.
- Fragmented intelligence means each agent streamlines tasks in its own lane but is blind to the broader enterprise. These agents cannot orchestrate actions across domains and lack the guardrails for secure cross-system collaboration.
- Agentforce does not have this problem because the guardrails, the trust layer and the orchestration are built in. Other vendors may not put trust first. Building agents yourself and standardizing management and governance across platforms at scale is very complex.

### 4. Risks of unmanaged agents

- Siloed agents and trapped value: agents cannot communicate across systems. Valuable business data stays trapped, and humans must bridge departmental gaps.
- Inconsistent experiences: different agents behave differently depending on where they were built.
- Security and compliance risk: policies cannot be applied uniformly, which creates exposure.
- Unauthorized access: without proper access controls, agents may operate outside their intended boundaries.
- Customers need a solution that brings visibility and control without limiting the speed of innovation. Agent Fabric, covered in the next unit, is the agent control plane built to discover, manage and govern every agent across the enterprise, no matter where it was built.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentic transformation | The shift from using software to execute work to using AI agents, which are digital workers that act on your behalf. |
| AI agent | A digital worker that actively works on your behalf to get things done. |
| Agent sprawl | The uncontrolled spread of agents built across different platforms, with varying security guardrails and no unified strategy. It compounds technical debt and slows innovation. |
| Fragmented intelligence | The result of agent sprawl. Each agent works within its own lane, is blind to the broader enterprise, and cannot orchestrate across domains. |
| Innovation silos | What results when agents are deployed in silos without centralized governance. Complexity and risk grow until innovation halts. |
| Hyperscalers | Cloud giants such as Google and AWS that bundle agentic capabilities with their foundational models. |
| Embedded SaaS agents | Agents built natively into SaaS applications such as marketing, CRM and HR systems. |
| CrewAI and LangGraph | Frameworks teams use to build custom in-house agents and multi-agent workflows. |
| Agent Fabric | The agent control plane that discovers, manages and governs every agent across the enterprise, wherever it was built. It is covered in the next unit. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can contrast digital transformation with agentic transformation.
- [ ] I remember the IDC projection of more than 1 billion deployed agents by 2029.
- [ ] I can name the five sources of agent growth: hyperscalers, embedded SaaS, specialized platforms, in-house frameworks and new frontiers.
- [ ] I remember that roughly 40% of enterprise apps will have built-in agents within a year.
- [ ] I can define agent sprawl and fragmented intelligence.
- [ ] I can explain why agent sprawl compounds technical debt and slows innovation.
- [ ] I can list the four risks: siloed agents, inconsistent experiences, security and compliance risk, and unauthorized access.
- [ ] I can explain why Agentforce differs from other agents: its guardrails, trust layer and orchestration are built in.
- [ ] I know Agent Fabric is the agent control plane covered in the next unit.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What term describes the crisis created when AI agents operate in isolation, blind to the broader enterprise and lacking necessary guardrails?

- [x] **A. Agent sprawl** ✅
- [ ] B. Digital déjà vu
- [ ] C. The agentic singularity
- [ ] D. System shock

**Answer:** A

> [!TIP]
>
> **Why:** Agent sprawl is the term the unit uses for agents built across many platforms, with varying guardrails and no unified strategy. The other options are not terms used in the unit.

### Question 2

Which of these is a primary risk associated with agent sprawl and agents operating in isolation?

- [ ] A. Agents become too intelligent and take over human jobs.
- [ ] B. Agents automatically fix all the data quality issues.
- [x] **C. Security and compliance risks rise due to a lack of governance.** ✅
- [ ] D. Enterprise application counts decrease significantly.

**Answer:** C

> [!TIP]
>
> **Why:** Without uniform governance, security and compliance policies cannot be applied consistently, which creates exposure. The other options are not risks the unit describes. Agents also do not fix data quality, and app counts do not fall.

### Question 3

According to the unit, IDC projects the number of actively deployed AI agents worldwide will exceed what by 2029?

- [ ] A. 1 million
- [ ] B. 100 million
- [x] **C. 1 billion** ✅
- [ ] D. 10 billion

**Answer:** C

> [!TIP]
>
> **Why:** IDC projects more than 1 billion actively deployed AI agents by 2029.

### Question 4

Which of the following are sources of the rapid growth in AI agents described in the unit?

- [x] **A. Hyperscalers bundling agents with foundational models** ✅
- [x] **B. Embedded SaaS agents** ✅
- [x] **C. In-house frameworks such as CrewAI and LangGraph** ✅
- [ ] D. Reduced demand for automation

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists hyperscalers, embedded SaaS, specialized platforms, in-house frameworks and new frontiers. Reduced demand for automation is not a source.

### Question 5

What does 'fragmented intelligence' mean in this context?

- [ ] A. Agents share one unified knowledge base
- [x] **B. Each agent works in its own lane, blind to the broader enterprise and unable to orchestrate across domains** ✅
- [ ] C. Agents are too slow to respond
- [ ] D. Data is split across multiple Salesforce orgs

**Answer:** B

> [!TIP]
>
> **Why:** Fragmented intelligence is the result of agent sprawl. Agents streamline tasks within their own lane but cannot orchestrate across domains or collaborate securely across systems.

### Question 6

Which problem did MuleSoft previously solve for APIs that the unit compares to agent sprawl?

- [x] **A. Spaghetti code** ✅
- [ ] B. Data deletion
- [ ] C. License overuse
- [ ] D. Slow networks

**Answer:** A

> [!TIP]
>
> **Why:** The unit compares agent sprawl to the tangled 'spaghetti code' challenge that MuleSoft solved for APIs.

### Question 7

Which are risks of unmanaged agents named in the unit?

- [x] **A. Siloed agents and trapped value** ✅
- [x] **B. Inconsistent experiences** ✅
- [x] **C. Unauthorized access beyond intended boundaries** ✅
- [ ] D. Guaranteed lower cloud costs

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names siloed agents, inconsistent experiences, security and compliance risk, and unauthorized access. Lower cloud costs is not a risk.

### Question 8

Why is Agentforce said not to suffer from the sprawl problem in the same way as other agents?

- [ ] A. It has no agents
- [x] **B. Guardrails, the trust layer and orchestration are built in** ✅
- [ ] C. It only runs on hyperscalers
- [ ] D. It does not use AI

**Answer:** B

> [!TIP]
>
> **Why:** The unit says that with Agentforce the guardrails, the trust layer and the orchestration are built in.

### Question 9

What is Agent Fabric, which is introduced at the end of this unit?

- [ ] A. A frontend UI framework
- [x] **B. The agent control plane that discovers, manages and governs every agent across the enterprise, regardless of where it was built** ✅
- [ ] C. A foundational model from a hyperscaler
- [ ] D. A CRM embedded agent

**Answer:** B

> [!TIP]
>
> **Why:** Agent Fabric is described as the agent control plane that brings visibility and control to agent chaos without limiting the speed of innovation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | C |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Agentic Landscape](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric/understand-the-agentic-landscape)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Value of Agent Fabric**](../README.md) · [↪️ Next **2️⃣ Explore Agent Fabric**](../02-explore-agent-fabric/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
