# Advanced Integration, Security, and Trust

> [!NOTE]
>
> Study guide for the Trailhead module [Advanced Integration, Security, and Trust](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust) · 3 sections · 30 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣8️⃣ Advanced Agentic Workflow Architecture**](../38-advanced-agentic-workflow-architecture/README.md) · [↪️ Next **4️⃣0️⃣ Strategic Performance and Operational Excellence**](../40-strategic-performance-and-operational-excellence/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Orchestrate Interoperability with Model Context Protocol](01-orchestrate-interoperability-with-model-context-protocol/README.md) · 10 questions
   - This unit explains how Model Context Protocol (MCP) gives Agentforce a universal, open-standard way to connect agents to external systems such as ERP, legacy databases and third-party APIs. It covers how MCP reduces the "integration tax" and technical debt, how MCP differs from Agent-to-Agent (A2A) protocols, and how to choose between stateless and stateful API invocation patterns. It also walks through a factory-operations example with multi-agent orchestration, governance and security practices (rate limits, MuleSoft, zero-copy), and common MCP troubleshooting issues.
2. [2️⃣ Harden the Enterprise: Advanced Einstein Trust Layer Patterns](02-harden-the-enterprise-advanced-einstein-trust-layer-patterns/README.md) · 9 questions
   - This unit shows how the Einstein Trust Layer hardens AI agents for enterprise use, building on the earlier Model Context Protocol (MCP) connection work. It uses an iceberg analogy. The LLM is the visible tip, and the security foundation underneath is the Trust Layer. You learn the core protections: zero data retention, data masking and reasoning tracing. You then learn the three guardrail stages (preventative, runtime and auditability) and the compliance features that matter in regulated industries. A financial services example and a short list of Setup best practices round it out: assign permission sets, enable LLM data masking, and test with adversarial edge cases.
3. [3️⃣ Multi-Cloud Architectures: Beyond Sales and Service](03-multi-cloud-architectures-beyond-sales-and-service/README.md) · 11 questions
   - This unit explains how Salesforce's unified metadata framework and the Data 360 foundation let Agentforce agents work across Sales, Service and Industry Clouds (such as Agentforce Health, Manufacturing and Financial Services) without being re-integrated. It covers how agents inherit permissions and keep conversation context as users move between apps. It walks through the Nebraska Medicine multi-cloud EHR agent pattern, a five-step approach to architecting multi-cloud workflows, and common pitfalls with their fixes. Time estimate: about 10 minutes.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Orchestrate Interoperability with Model Context Protocol

- [ ] Define MCP and explain how it reduces technical debt and the integration tax.
- [ ] List the three things MCP lets agents do: discover tools, access context, execute actions.
- [ ] Distinguish MCP (agent-to-system) from A2A (agent-to-agent) with an example.
- [ ] Choose between stateless Inbound Automation API and stateful Conversational API.
- [ ] Explain how MCP servers handle authentication in the factory scenario.
- [ ] Describe governance controls: access and rate limits, MuleSoft, zero-copy.
- [ ] Recall troubleshooting: timeouts (3–5 seconds target), authentication failures (service accounts), malformed data (schema validation).

### Harden the Enterprise: Advanced Einstein Trust Layer Patterns

- [ ] Explain the iceberg analogy: the LLM is the tip and the Trust Layer is the foundation below.
- [ ] Name the three core mechanisms: zero data retention, data masking and reasoning tracing.
- [ ] Sort controls into preventative (Agent User Profiles, Prompt Defense), runtime (Toxicity Detection, Adherence Checks) and auditability (Data 360 logs).
- [ ] Recall the compliance examples: HIPAA, SOX, FedRAMP, plus FINRA and GDPR in the finance example.
- [ ] Remember AES-256 and TLS 1.2+.
- [ ] Know that the Reasoning Engine respects the user's Salesforce permissions.
- [ ] List the Setup best practices: assign permission sets, enable LLM data masking, and test with adversarial prompts.

### Multi-Cloud Architectures: Beyond Sales and Service

- [ ] I can explain how the unified metadata framework lets agents work across apps without re-integration.
- [ ] I know agents inherit permissions, sharing rules and field-level security.
- [ ] I can explain how Data 360 carries conversation state across clouds.
- [ ] I can describe the Nebraska Medicine pattern: Reasoning (Agentforce 360), Memory (Data 360), Connectivity (MuleSoft).
- [ ] I can list its results: 20% faster calls, zero duplication, HIPAA support via the Einstein Trust Layer.
- [ ] I can recite the five architecture steps.
- [ ] I can match each pitfall (lost context, unreadable legacy data, inconsistent definitions, API limits, latency) to its fix.
- [ ] I can say what headless automation is and give an example.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Advanced Integration, Security, and Trust](https://trailhead.salesforce.com/content/employee/modules/advanced-integration-security-and-trust)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣8️⃣ Advanced Agentic Workflow Architecture**](../38-advanced-agentic-workflow-architecture/README.md) · [↪️ Next **4️⃣0️⃣ Strategic Performance and Operational Excellence**](../40-strategic-performance-and-operational-excellence/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
