# Orchestrate Interoperability with Model Context Protocol

> [!NOTE]
>
> Section 1 of 3 · Module [Advanced Integration, Security, and Trust](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust) · original page: [Orchestrate Interoperability with Model Context Protocol](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust/orchestrate-interoperability-with-model-context-protocol)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Model Context Protocol (MCP) gives Agentforce a universal, open-standard way to connect agents to external systems such as ERP, legacy databases and third-party APIs. It covers how MCP reduces the "integration tax" and technical debt, how MCP differs from Agent-to-Agent (A2A) protocols, and how to choose between stateless and stateful API invocation patterns. It also walks through a factory-operations example with multi-agent orchestration, governance and security practices (rate limits, MuleSoft, zero-copy), and common MCP troubleshooting issues.

---
---

[↩️ Back to **Advanced Integration, Security, and Trust**](../README.md) · [↪️ Next **2️⃣ Harden the Enterprise: Advanced Einstein Trust Layer Patterns**](../02-harden-the-enterprise-advanced-einstein-trust-layer-patterns/README.md)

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

### 1. Standardize Agent Communications

- Agents need data from many sources, for example order data in an ERP, customer history in a legacy database, or inventory levels from a third-party API.
- Historically each integration needed a custom connector, which is slow, expensive and hard to maintain as the agent ecosystem grows.
- Model Context Protocol (MCP) is a universal standard for agent-to-system communication. Agentforce uses it to create a consistent integration layer based on open standards.
- Result: reduced technical debt and efficient scaling of the digital workforce.

### 2. Reduce the Integration Tax

- The integration tax is the time spent mapping APIs and managing different authentication methods each time a new system is added.
- MCP removes this tax by giving agents and external tools a common language.
- With MCP, agents can discover tools (identify available external functions without manual configuration), access context (external systems provide relevant data in a format the agent understands) and execute actions (trigger processes in external systems with standardized commands).
- This lets Agentforce reason across the whole enterprise, not limited by individual application boundaries.

### 3. MCP versus Agent-to-Agent (A2A)

- MCP connects agents to external systems and data sources.
- A2A lets agents communicate and delegate tasks to other agents.
- They are complementary, not interchangeable.
- Example: a Sales Agent uses A2A to ask a Legal Agent to review a contract; the Legal Agent then uses MCP to pull contract terms from an external legacy database.

### 4. Choose the Right API Invocation Pattern

- Inbound Automation API (stateless): executes single tasks without keeping history of previous interactions. Best for nightly batch jobs, automated data enrichment and scheduled health checks.
- Conversational API (stateful): maintains full conversation history and context across multiple exchanges. Best for customer-facing chat where the agent must remember details such as an order number.

### 5. Real-World Pattern: Factory Operations

- Challenge: production agents need real-time data from SAP ERP (inventory), AWS IoT (machine telemetry) and Slack (shift notes), each with a different authentication method. One hour of downtime costs $50,000.
- Solution: deploy MCP servers. Each server handles authentication internally, so the agent does not manage OAuth for SAP or API keys for AWS and just speaks standardized MCP.
- Examples: check inventory via the SAP ERP MCP Server, monitor schedules via the Oracle Database MCP Server, track machine health via the AWS IoT MCP Server.
- A2A delegation: if a Production Scheduler agent finds inventory too low for the schedule, it hands the task to a Procurement Agent, which uses an MCP tool to create a purchase order in SAP, without manual human intervention.

### 6. Secure Your AI Workforce with Governance

- Uncontrolled interoperability can jeopardize the organization, so implement observability and governance to monitor how agents work.
- Manage access and rate limits: use the interoperability layer to set strict limits on how agents access external tools, to manage costs and prevent unauthorized actions.
- MuleSoft manages secure connectivity and data transformation (for systems like SAP or Oracle) and separates connectivity orchestration from the agent's core reasoning.
- Zero-copy architecture accesses sensitive third-party data without moving it from its source, keeping data within the Salesforce trust boundary even when agents interact with external LLMs.

### 7. Troubleshoot MCP Integrations

- Timeout errors: usually the MCP server responds too slowly because of network latency or unoptimized queries. Aim for conversational responses within 3–5 seconds.
- Authentication failures: expired OAuth tokens or invalid API keys block access. Use long-lived service accounts rather than individual user credentials for production servers.
- Malformed data: unexpected formats or null values from an MCP server can make the agent return inaccurate information. Implement schema validation so agents can read the data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Model Context Protocol (MCP) | An open, universal standard for agent-to-system communication that lets agents discover tools, access context and execute actions in external systems. |
| Agent-to-Agent (A2A) | A protocol that enables agents to communicate and delegate tasks to other agents. |
| Integration tax | The development cost of mapping APIs and managing different authentication methods for each new system. |
| MCP server | A server that exposes an external system to agents via MCP and handles authentication internally. |
| Inbound Automation API (stateless) | An API pattern that executes single tasks without maintaining history of previous interactions. |
| Conversational API (stateful) | An API pattern that keeps full conversation history and context across multiple exchanges. |
| Zero-copy architecture | An approach that accesses third-party data without moving it from its source, keeping it within the Salesforce trust boundary. |
| MuleSoft | Platform used for secure connectivity and data transformation, separating connectivity orchestration from agent reasoning. |
| Schema validation | A check that ensures data returned by an MCP server is in a format agents can read, guarding against malformed data. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define MCP and explain how it reduces technical debt and the integration tax.
- [ ] List the three things MCP lets agents do: discover tools, access context, execute actions.
- [ ] Distinguish MCP (agent-to-system) from A2A (agent-to-agent) with an example.
- [ ] Choose between stateless Inbound Automation API and stateful Conversational API.
- [ ] Explain how MCP servers handle authentication in the factory scenario.
- [ ] Describe governance controls: access and rate limits, MuleSoft, zero-copy.
- [ ] Recall troubleshooting: timeouts (3–5 seconds target), authentication failures (service accounts), malformed data (schema validation).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a primary benefit of using Model Context Protocol for connecting agents to external data sources?

- [ ] A. It requires copying all data into Salesforce.
- [x] **B. It provides a universal, no-code method to eliminate API complexity and reduce setup time.** ✅
- [ ] C. It bypasses the Einstein Trust Layer.
- [ ] D. It only works with internal Salesforce objects.

**Answer:** B

> [!TIP]
>
> **Why:** MCP is a universal standard that gives a consistent integration layer, reducing API complexity and setup time. It does not require copying data (zero-copy keeps data at source), does not bypass trust controls, and is designed for external systems, not only internal objects.

### Question 2

A Maintenance Agent must retrieve real-time telemetry from an external AWS IoT system, then send a repair request to a Scheduling Agent. Which combination of protocols is required for this multi-agent workflow?

- [ ] A. Use Agent-to-Agent to connect to the AWS IoT system and Model Context Protocol to delegate the repair request to the Scheduling Agent.
- [ ] B. Use the Inbound Automation API for the external telemetry data and Zero-Copy Federation for the communication between the two agents.
- [x] **C. Use Model Context Protocol to connect the Maintenance Agent to the AWS IoT system and Agent-to-Agent to delegate the task to the Scheduling Agent.** ✅
- [ ] D. Use a Conversational API to manage the external telemetry connection and a stateful Inbound Automation API for inter-agent delegation.

**Answer:** C

> [!TIP]
>
> **Why:** MCP connects agents to external systems (AWS IoT) and A2A delegates tasks between agents. The first option reverses the roles; the others misuse API patterns and zero-copy, which are not agent-communication protocols.

### Question 3

Which statement best describes the difference between MCP and A2A?

- [x] **A. MCP connects agents to external systems and data; A2A lets agents delegate tasks to other agents.** ✅
- [ ] B. MCP lets agents delegate to other agents; A2A connects agents to databases.
- [ ] C. They are competing standards and only one can be used at a time.
- [ ] D. Both are used only for stateless batch jobs.

**Answer:** A

> [!TIP]
>
> **Why:** The protocols are complementary: MCP is agent-to-system, A2A is agent-to-agent.

### Question 4

Which are capabilities MCP gives agents? Select all that apply.

- [x] **A. Discover tools** ✅
- [x] **B. Access context** ✅
- [x] **C. Execute actions** ✅
- [ ] D. Bypass authentication entirely

**Answer:** A, B, C

> [!TIP]
>
> **Why:** MCP provides a unified way to discover tools, access context and execute actions. Authentication is not bypassed; MCP servers handle it internally.

### Question 5

Which use case best fits the stateful Conversational API pattern?

- [ ] A. Nightly batch job
- [ ] B. Scheduled health check
- [x] **C. Customer-facing chat where the agent must remember an order number** ✅
- [ ] D. Automated data enrichment

**Answer:** C

> [!TIP]
>
> **Why:** Conversational APIs maintain history and context across exchanges. The other options are stateless Inbound Automation API use cases.

### Question 6

In the factory example, why does the agent not need to manage OAuth for SAP or API keys for AWS?

- [ ] A. Because those systems have no authentication.
- [x] **B. Because each MCP server handles authentication internally.** ✅
- [ ] C. Because Slack handles it for all systems.
- [ ] D. Because the agent copies the data into Salesforce first.

**Answer:** B

> [!TIP]
>
> **Why:** Each MCP server handles authentication, so the agent communicates only in standardized MCP language.

### Question 7

In the factory example, a Production Scheduler agent finds low inventory. What happens next?

- [ ] A. It waits for a human to create a purchase order.
- [x] **B. It uses A2A to hand off to a Procurement Agent, which uses an MCP tool to create a purchase order in SAP.** ✅
- [ ] C. It uses MCP to delegate to the Procurement Agent, which uses A2A to write to SAP.
- [ ] D. It disables the schedule.

**Answer:** B

> [!TIP]
>
> **Why:** A2A handles agent-to-agent delegation; the Procurement Agent then uses MCP to act in the external SAP system.

### Question 8

Which approach keeps sensitive third-party data within the Salesforce trust boundary even when agents interact with external LLMs?

- [x] **A. Zero-copy architecture** ✅
- [ ] B. Copying all data into every agent prompt
- [ ] C. Using individual user credentials
- [ ] D. Disabling rate limits

**Answer:** A

> [!TIP]
>
> **Why:** Zero-copy architecture accesses data without moving it from its source, keeping it within the trust boundary.

### Question 9

An MCP integration fails in production because OAuth tokens expired for the user whose credentials were used. What is the recommended practice?

- [x] **A. Use long-lived service accounts instead of individual user credentials.** ✅
- [ ] B. Ask each user to re-authenticate daily.
- [ ] C. Remove authentication.
- [ ] D. Increase the timeout to 60 seconds.

**Answer:** A

> [!TIP]
>
> **Why:** Authentication failures from expired tokens or invalid keys are mitigated by using long-lived service accounts for production servers.

### Question 10

An agent returns inaccurate information because an MCP server returns null values or an unexpected format. What should you implement?

- [x] **A. Schema validation** ✅
- [ ] B. Longer timeouts
- [ ] C. More rate limits
- [ ] D. A stateless API

**Answer:** A

> [!TIP]
>
> **Why:** Schema validation ensures agents can read the returned data and guards against malformed data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B, C |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Orchestrate Interoperability with Model Context Protocol](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust/orchestrate-interoperability-with-model-context-protocol)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Integration, Security, and Trust**](../README.md) · [↪️ Next **2️⃣ Harden the Enterprise: Advanced Einstein Trust Layer Patterns**](../02-harden-the-enterprise-advanced-einstein-trust-layer-patterns/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
