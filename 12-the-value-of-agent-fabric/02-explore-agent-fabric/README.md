# Explore Agent Fabric

> [!NOTE]
>
> Section 2 of 3 · Module [The Value of Agent Fabric](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric) · original page: [Explore Agent Fabric](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric/explore-mulesoft-agent-fabric)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agent Fabric, MuleSoft's unified agent control plane. It lets enterprises discover, govern, orchestrate, and observe any AI agent, wherever it is built or hosted. Agent Fabric extends MuleSoft's integration platform to manage AI agents. It turns agent sprawl (disconnected AI tools on different platforms) into a governed agent network. The unit covers the four capabilities (Discover, Govern, Orchestrate, Observe), the Enterprise Actionability foundation, customer signals that point to Agent Fabric opportunities, and the business value to use when positioning it with customers.

---
---

[↩️ Back to **The Value of Agent Fabric**](../README.md) · [⬅️ Previous **1️⃣ Understand the Agentic Landscape**](../01-understand-the-agentic-landscape/README.md) · [↪️ Next **3️⃣ Position Agentforce and Agent Fabric**](../03-position-agentforce-and-agent-fabric/README.md)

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

### 1. What Agent Fabric is

- Agent Fabric is a unified agent control plane. It brings all your agents into one place so they are easy to discover.
- It supports complex processes that need multiple agents and tools, with reliability, security and governance at the forefront.
- It gives a holistic view of all agent interactions, no matter where the agent was built or hosted.
- It extends MuleSoft's integration platform and existing infrastructure to manage AI agents.
- It launched in September 2025 and has managed thousands of agentic instances, from MCP servers to automatically discovered agents and governed, orchestrated AI assets.

### 2. Four capabilities (pillars)

- Discover: a central registry with automated discovery, so every agent and MCP server can be cataloged, found and reused. This reduces duplication. Products: Agent Registry (central catalog and trusted source of truth) and Agent Scanners (automatically find and register agents across ecosystems).
- Govern: enterprise-grade guardrails keep every agent, MCP server and LLM interaction secure, compliant and consistent. Products: Omni Gateway (applies consistent policies, compliance and security controls) and Trusted Agent Identity (agents act with a specific user's identity and proper authentication, so actions are secure and auditable).
- Orchestrate: coordinate agents and tools across ecosystems with guided determinism so multi-step processes run smoothly. Product: Agent Broker (agents reason and act with greater control and deterministic outcomes).
- Observe: end-to-end visibility into how agents decide and perform, turning black-box AI into transparent, accountable systems. Product: Agent Visualizer (a visual map of the agent network with key performance metrics).

### 3. Enterprise Actionability

- Enterprise Actionability underpins all four capabilities. It is MuleSoft's ability to make any existing asset immediately usable in an agentic workflow.
- MCP Connector and MCP Bridge convert existing APIs into MCP servers in minutes, so legacy and modern systems can join agent workflows.
- A2A Connector makes any agent A2A-compliant so it can interact with other agents.
- AI Connectors unlock LLMs, embeddings and vector databases to enrich agent reasoning and context.
- Intelligent Document Processing and Partner Integration turn documents and partner workflows into components agents can use.

### 4. Identifying opportunities (customer signals)

- 'We don't have visibility into agents built across different platforms (AWS, Azure, etc.)' signals Discovery: use Agent Scanners to find and register agents in Agent Registry.
- 'How do I manage LLM costs and enforce security across different AI systems?' signals Governance: use Omni Gateway to enforce consistent security guardrails.
- 'We want agents from different platforms to work together seamlessly' signals Orchestration: coordinate multi-agent workflows through Agent Broker.
- 'We need an audit trail of agent decisions for compliance and troubleshooting' signals Observation: monitor agent interactions with Agent Visualizer.
- 'I want to make my existing systems usable in agentic workflows' signals Enterprise Actionability: connect systems using MCP Connector and/or MCP Bridge.

### 5. Business value: closing the deal

- From risk to trust: universal governance policies apply to any agent, MCP server and LLM. Features include token management, semantic routing, PII masking and data redaction.
- From fragmented to visible: agents and tools built across platforms are automatically found and registered in a centralized catalog so they can be managed and governed.
- From siloed to connected: open protocols such as A2A and MCP let agents and tools built on different platforms (for example Google or AWS) communicate. Agents can collaborate across departments.
- From complexity to clarity: Agent Visualizer gives IT leaders a real-time map of the agent network and a visual trace of the logic and reasoning behind agent decisions, for trust, audit and optimization.
- Positioning goal: help customers move from AI experiments to AI at scale. You are providing the control plane to lead confidently into the agentic era, not just selling a tool.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent Fabric | A unified agent control plane to discover, govern, orchestrate and observe any agent, regardless of where it is built or hosted. |
| Agent sprawl | A disconnected mess of AI tools and agents built on different platforms, with little visibility or control. |
| Agent Registry | A central catalog of agents and MCP servers that serves as a trusted source of truth. |
| Agent Scanners | Tools that automatically find and register agents across ecosystems. |
| Omni Gateway | The Govern component that enforces consistent policies, compliance and security controls across agents, MCP servers and LLM interactions. |
| Trusted Agent Identity | Ensures agents act with a specific user's identity and proper authentication, keeping actions secure and auditable. |
| Agent Broker | The Orchestrate component that lets agents reason and act across the business with greater control and deterministic outcomes. |
| Agent Visualizer | A visual map of the agent network used to monitor performance and trace agent decisions. |
| Enterprise Actionability | MuleSoft's ability to make any existing asset immediately usable in an agentic workflow. |
| MCP Connector and MCP Bridge | Tools that convert existing APIs into MCP servers in minutes. |
| A2A Connector | Makes any agent A2A-compliant so it can interact with other agents. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define Agent Fabric as a control plane to discover, govern, orchestrate and observe any agent.
- [ ] Name the four pillars and the product behind each: Agent Registry and Agent Scanners, Omni Gateway and Trusted Agent Identity, Agent Broker, Agent Visualizer.
- [ ] Explain Enterprise Actionability and list MCP Connector/Bridge, A2A Connector, AI Connectors, and Intelligent Document Processing and Partner Integration.
- [ ] Match customer challenges to capabilities.
- [ ] Recall the four value shifts: risk to trust, fragmented to visible, siloed to connected, complexity to clarity.
- [ ] Explain how agent sprawl becomes a governed agent network.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of these is the best definition of Agent Fabric?

- [x] **A. It’s the agent control plane to discover, govern, orchestrate, and observe any AI agent, regardless of where it’s built or operating.** ✅
- [ ] B. It’s a hardware infrastructure that replaces traditional API management.
- [ ] C. It’s an automated tool designed to replace human sales professionals.
- [ ] D. It’s a standalone database for storing large language models (LLMs).

**Answer:** A

> [!TIP]
>
> **Why:** Agent Fabric is a unified agent control plane for discovering, governing, orchestrating and observing agents anywhere. It is not hardware, a sales replacement or an LLM database.

### Question 2

How does Agent Fabric provide business value to a company facing agent sprawl?

- [ ] A. It focuses on point-to-point connections to make agents work faster.
- [ ] B. It limits AI usage to only one department to reduce complexity.
- [x] **C. It provides a central solution to discover, govern, and coordinate agents across the enterprise.** ✅
- [ ] D. It requires the company to delete all third-party agents and start over.

**Answer:** C

> [!TIP]
>
> **Why:** Agent Fabric turns sprawl into a governed network through central discovery, governance and orchestration. It works with agents wherever they are built, so nothing needs deleting, and it does not restrict AI usage to one department.

### Question 3

A customer says, 'We don't have visibility into agents being built across AWS and Azure.' Which capability and tool fit best?

- [x] **A. Discover, using Agent Scanners and Agent Registry** ✅
- [ ] B. Govern, using Omni Gateway
- [ ] C. Observe, using Agent Visualizer
- [ ] D. Orchestrate, using Agent Broker

**Answer:** A

> [!TIP]
>
> **Why:** Lack of visibility into agents across platforms signals Discovery. Agent Scanners automatically find and register agents in Agent Registry.

### Question 4

Which component enforces consistent security and compliance policies across agents, MCP servers and LLM interactions?

- [ ] A. Agent Broker
- [x] **B. Omni Gateway** ✅
- [ ] C. Agent Scanners
- [ ] D. Agent Visualizer

**Answer:** B

> [!TIP]
>
> **Why:** Omni Gateway is the Govern component that applies consistent policies, compliance and security controls. Agent Broker orchestrates, Agent Scanners discover and Agent Visualizer observes.

### Question 5

Which are the four main capabilities of Agent Fabric?

- [x] **A. Discover** ✅
- [x] **B. Govern** ✅
- [x] **C. Orchestrate** ✅
- [x] **D. Observe** ✅
- [ ] E. Replace

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Agent Fabric is built on Discover, Govern, Orchestrate and Observe. 'Replace' is not a capability.

### Question 6

What does Enterprise Actionability mean?

- [ ] A. Replacing existing systems with new agent-native ones
- [x] **B. Making any existing asset immediately usable in an agentic workflow** ✅
- [ ] C. Limiting agents to actions approved by sales teams
- [ ] D. Storing agent logs for later audit only

**Answer:** B

> [!TIP]
>
> **Why:** Enterprise Actionability underpins all four capabilities. It makes existing assets usable in agentic workflows, for example by turning APIs into MCP servers.

### Question 7

A customer wants to make existing APIs usable by agents. Which tools help?

- [x] **A. MCP Connector** ✅
- [x] **B. MCP Bridge** ✅
- [ ] C. Agent Visualizer
- [ ] D. Omni Gateway

**Answer:** A, B

> [!TIP]
>
> **Why:** MCP Connector and MCP Bridge convert existing APIs into MCP servers in minutes. Agent Visualizer and Omni Gateway observe and govern but do not convert APIs.

### Question 8

A customer needs an audit trail of agent decisions for compliance and troubleshooting. Which fits best?

- [x] **A. Observation with Agent Visualizer** ✅
- [ ] B. Discovery with Agent Registry
- [ ] C. Orchestration with Agent Broker
- [ ] D. Enterprise Actionability with A2A Connector

**Answer:** A

> [!TIP]
>
> **Why:** Audit and troubleshooting needs signal Observation. Agent Visualizer provides a map and visual trace of agent decisions and interactions.

### Question 9

Which capability ensures agents act with a specific user's identity and proper authentication?

- [x] **A. Trusted Agent Identity** ✅
- [ ] B. Agent Registry
- [ ] C. A2A Connector
- [ ] D. Agent Scanners

**Answer:** A

> [!TIP]
>
> **Why:** Trusted Agent Identity, part of Govern, keeps every agent action secure and auditable by tying it to a user's identity.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A, B, C, D |
| 6 | B |
| 7 | A, B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agent Fabric](https://trailhead.salesforce.com/content/employee/modules/the-value-of-mulesoft-agent-fabric/explore-mulesoft-agent-fabric)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Value of Agent Fabric**](../README.md) · [⬅️ Previous **1️⃣ Understand the Agentic Landscape**](../01-understand-the-agentic-landscape/README.md) · [↪️ Next **3️⃣ Position Agentforce and Agent Fabric**](../03-position-agentforce-and-agent-fabric/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
