# Navigate AIforce Pricing Conversations

> [!NOTE]
>
> Section 5 of 5 · Module [Introduction to AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360) · original page: [Navigate AIforce Pricing Conversations](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/navigate-headless-360-pricing-conversations)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to talk to customers about AIforce pricing. It covers how capacity is measured (in tool calls through the MCP server) and what is included with existing licenses. It also covers how built-in and external agents consume capacity, how customers can add capacity with Flex Credits, and how pay-as-you-go overages and capacity bundles work. It then gives honest answers to the two most common pricing questions: what happens to Agentforce pricing, and whether platform-hosted MCP Servers cost extra. It ends with where to send people for more detail. The key message is that what customers have today is protected, and the pricing model for agentic workloads is still evolving.

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **4️⃣ Discover the Solution and Why It Matters**](../04-discover-the-solution-and-why-it-matters/README.md)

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

### 1. Learning objectives

- Explain the AIforce pricing model and describe how existing Agentforce pricing applies.
- Identify where to direct customers and colleagues when pricing questions need more detail.

### 2. How capacity is measured and what is included

- In AIforce, capacity is measured in tool calls. Each time an agent or user invokes a tool through the MCP server, it counts as one call against the allotment.
- Customers can start right away with licenses they already have. This is the most important thing to land in a conversation.
- For User Editions (Enterprise Edition and above), the API calls already included per user give the same number of tool calls from AIforce.
- This lets users be productive on any surface: in Salesforce apps, via the Headless Experience Layer, or in tools like Claude, Frontier or CoPilot.

### 3. Context determines consumption

- Salesforce opens AIforce to the customer's agent platform of choice. External agents simply need to be registered on the platform.
- If an agent runs in the context of a specific user, its actions deduct from that user's monthly allotment.
- If an agent runs autonomously as an agent, it needs its own capacity.
- Built-in agents that Salesforce creates on its own platform, such as Piper or standard Agentforce agents, already have the AIforce price included. Customers need to buy nothing extra for them.

### 4. Scaling and billing

- When customers need more capacity, either because users exceed their included limits or because standalone agents need platform access, you can sell blocks of AIforce capacity.
- These blocks use Flex Credits as their fuel source. Customers use the same SKU they already use for Data 360 and Agentforce.
- Customers don't have to predict capacity upfront. They can start with existing user licenses, and any overages are billed automatically on a pay-as-you-go schedule.
- For predictable, high-volume agent usage, capacity bundles are the recommended path. They give cost certainty and remove the risk of unexpected overages.

### 5. Anticipating common pricing questions

- What happens to Agentforce pricing? It remains in place, including Service Cloud, Sales Cloud and platform-level SKUs. Customers already using Agentforce see no change with AIforce.
- Agentforce Vibes is moving from a free tool to a paid SKU after a grace period that ends on May 31, 2026.
- What is evolving: Salesforce is exploring new pricing models because agent consumption patterns can differ significantly from traditional user-based access.
- The honest message: what customers have today is protected, and what comes next is being thoughtfully designed.
- Is there an upfront cost for platform-hosted MCP Servers? They are part of the Salesforce Platform. Customers don't need separate infrastructure or a separate payment to access them as part of their Salesforce footprint.
- The value is that any AI agent can connect to Salesforce trust and data without custom integration work.
- For specific entitlement and licensing questions, loop in the account team or check the resources.

### 6. The pricing model is still evolving

- The pricing model for agentic workloads is still being developed. Salesforce is leaning into transparency.
- Agentic work changes consumption patterns in ways that traditional per-seat models weren't built for.
- The details in this unit reflect the current model. Check the #ask-headless-toolkit Slack channel for updates.
- You don't need every answer, but you should know what's true today, what's still evolving, and where to point people.

### 7. Resources

- Slack channel: #ask-headless-toolkit.
- Document: Headless Toolkit First Call Deck.
- Document: Headless 360 Objection Handling & FAQ.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Tool call | The unit of AIforce capacity. Each time an agent or user invokes a tool through the MCP server, it counts as one call against their allotment. |
| MCP server | The server through which agents and users invoke tools. Platform-hosted MCP Servers are part of the Salesforce Platform and have no separate upfront cost. |
| Flex Credits | The fuel source for blocks of AIforce capacity. It is the same SKU customers already use for Data 360 and Agentforce. |
| Capacity bundle | A block of AIforce capacity recommended for predictable, high-volume agent usage. It gives cost certainty and avoids unexpected overages. |
| Pay-as-you-go overage | Automatic billing for usage beyond included capacity, so customers don't have to predict needs upfront. |
| Agentforce Vibes | A tool that is moving from free to a paid SKU after a grace period ending May 31, 2026. |
| Autonomous agent | An agent that runs as itself rather than in a user's context. It needs its own capacity. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define capacity as tool calls through the MCP server.
- [ ] I can explain that customers start with existing licenses (Enterprise Edition and above) and their included API calls.
- [ ] I can explain user-context versus autonomous agent consumption.
- [ ] I know built-in agents like Piper and standard Agentforce agents are already covered.
- [ ] I can describe Flex Credits, the same SKU as Data 360 and Agentforce, pay-as-you-go overages, and when to recommend capacity bundles.
- [ ] I can say that Agentforce pricing is unchanged and that Agentforce Vibes becomes paid after May 31, 2026.
- [ ] I can say that platform-hosted MCP Servers have no separate upfront cost.
- [ ] I know to use the account team, #ask-headless-toolkit, the First Call Deck and the Objection Handling & FAQ for more detail.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How are tool call costs handled for built-in Salesforce agents like Piper or standard Agentforce agents?

- [ ] A. They require a separate capacity bundle purchased in advance.
- [ ] B. They are billed on a pay-as-you-go basis per call.
- [x] **C. The cost is already included in AIforce, nothing extra needs to be purchased.** ✅
- [ ] D. They draw from the customer’s existing user seat licenses only.

**Answer:** C

> [!TIP]
>
> **Why:** For agents Salesforce builds on its own platform, such as Piper and standard Agentforce agents, the price of AIforce is already included. Customers have nothing extra to buy.

### Question 2

Where should you direct a customer if they have specific entitlement and licensing questions?

- [x] **A. Their account team and the provided pricing resources.** ✅
- [ ] B. The Agentforce Labs preview environment.
- [ ] C. The open-source GitHub repository.
- [ ] D. The external developers who built their coding agents.

**Answer:** A

> [!TIP]
>
> **Why:** For specific entitlement and licensing questions, loop in the account team or check the listed resources, such as #ask-headless-toolkit and the Headless 360 Objection Handling & FAQ.

### Question 3

How is AIforce capacity measured?

- [ ] A. In seats per month
- [x] **B. In tool calls made through the MCP server** ✅
- [ ] C. In gigabytes of data stored
- [ ] D. In number of registered agents

**Answer:** B

> [!TIP]
>
> **Why:** Each time an agent or user invokes a tool through the MCP server, it counts as one tool call against the allotment.

### Question 4

A registered external agent runs in the context of a specific user. Where does its consumption come from?

- [x] **A. That user's monthly allotment** ✅
- [ ] B. A separate Agentforce Vibes grace pool
- [ ] C. Nowhere, because external agents are free
- [ ] D. Only from Flex Credits

**Answer:** A

> [!TIP]
>
> **Why:** If an agent runs in a specific user's context, its actions deduct from that user's monthly allotment. Only autonomous agents need their own capacity.

### Question 5

An agent runs autonomously as itself. What does it need?

- [x] **A. Its own capacity** ✅
- [ ] B. Nothing, because it uses the nearest user's allotment
- [ ] C. Only an Enterprise Edition license
- [ ] D. A custom integration

**Answer:** A

> [!TIP]
>
> **Why:** Autonomous agents aren't tied to a user's allotment, so they require their own capacity.

### Question 6

Which customers get included AIforce tool calls through their existing licenses?

- [ ] A. Only customers who buy Flex Credits
- [x] **B. User Editions of Enterprise Edition and above, based on the API calls already included per user** ✅
- [ ] C. Only Agentforce Vibes customers
- [ ] D. Only customers with no external agents

**Answer:** B

> [!TIP]
>
> **Why:** For Enterprise Edition and above, the API calls included per user give the same number of tool calls from AIforce.

### Question 7

Which statements about adding capacity are true? (Select all that apply.)

- [x] **A. Blocks of AIforce capacity use Flex Credits.** ✅
- [x] **B. Customers use the same SKU as for Data 360 and Agentforce.** ✅
- [ ] C. Customers must forecast needs exactly before starting.
- [x] **D. Overages are billed automatically on a pay-as-you-go schedule.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Capacity blocks use Flex Credits through the existing Data 360/Agentforce SKU, and overages are billed pay-as-you-go. Customers do not have to guess their needs upfront.

### Question 8

Which option is recommended for customers with predictable, high-volume agent usage?

- [ ] A. Pay-as-you-go overages only
- [x] **B. Capacity bundles** ✅
- [ ] C. Relying on user licenses alone
- [ ] D. Waiting for new pricing models

**Answer:** B

> [!TIP]
>
> **Why:** Capacity bundles give cost certainty and remove the risk of unexpected overages.

### Question 9

What happens to existing Agentforce pricing with AIforce?

- [ ] A. It is replaced by AIforce pricing immediately.
- [x] **B. It remains in place, including Service Cloud, Sales Cloud and platform-level SKUs.** ✅
- [ ] C. It is doubled for existing customers.
- [ ] D. It applies only to Agentforce Vibes.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce pricing is unchanged: what customers have today is protected.

### Question 10

Is there a separate upfront cost to use platform-hosted MCP Servers?

- [ ] A. Yes, customers must buy separate infrastructure.
- [ ] B. Yes, a per-server fee applies.
- [x] **C. No, they are part of the Salesforce Platform and customers don't need to pay separately for them as part of their footprint.** ✅
- [ ] D. No, but customers must build custom integrations.

**Answer:** C

> [!TIP]
>
> **Why:** Platform-hosted MCP Servers are part of the Salesforce Platform. Any AI agent can connect to Salesforce trust and data without custom integration work.

### Question 11

What is true about Agentforce Vibes?

- [ ] A. It stays free forever.
- [x] **B. It moves to a paid SKU after a grace period ends on May 31, 2026.** ✅
- [ ] C. It is replaced by Piper.
- [ ] D. It is billed per tool call.

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce Vibes is transitioning from a free tool to a paid SKU after the grace period ends on May 31, 2026.

### Question 12

Where should you check for updates on the evolving AIforce pricing model?

- [x] **A. The #ask-headless-toolkit Slack channel** ✅
- [ ] B. A public blog only
- [ ] C. The customer's developers
- [ ] D. Release notes from two years ago

**Answer:** A

> [!TIP]
>
> **Why:** The unit says the details reflect the current model and tells you to check #ask-headless-toolkit for updates.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | A, B, D |
| 8 | B |
| 9 | B |
| 10 | C |
| 11 | B |
| 12 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Navigate AIforce Pricing Conversations](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360/navigate-headless-360-pricing-conversations)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to AIforce**](../README.md) · [⬅️ Previous **4️⃣ Discover the Solution and Why It Matters**](../04-discover-the-solution-and-why-it-matters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
