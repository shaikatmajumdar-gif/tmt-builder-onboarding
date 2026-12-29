# Introduction to AIforce

> [!NOTE]
>
> Study guide for the Trailhead module [Introduction to AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360) · 5 sections · 54 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣2️⃣ The Value of Agent Fabric**](../12-the-value-of-agent-fabric/README.md) · [↪️ Next **1️⃣4️⃣ Agentforce Use Case Discovery and Point of View**](../14-agentforce-use-case-discovery-and-point-of-view/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Discover What Headless Means for Your Customers](01-discover-what-headless-means-for-your-customers/README.md) · 10 questions
   - This unit introduces AIforce, the Salesforce approach that makes the platform "headless". Business logic, data, workflows, permissions and governance can be reached from anywhere humans and agents work (Slack, Teams, WhatsApp, ChatGPT, Cursor, Claude Code, Windsurf, VS Code) without opening the Salesforce UI. You'll learn what the agentic enterprise is and why the shift is happening now. You'll see why AIforce is an "and, not an or" (Lightning Experience stays). You'll also learn the new opportunities for developers and business users, two customer use cases (retail and financial services), and four business value pillars: Adoption, Reach, Speed and AI Agent Strategy. Complete Introduction to AIforce first, because this unit builds on its terminology. The unit takes about 20 minutes.
2. [2️⃣ Learn the Language of AIforce](02-learn-the-language-of-aiforce/README.md) · 11 questions
   - This unit builds the shared vocabulary behind Salesforce AIforce (also referred to in the source as Headless 360). It explains what going headless means, how APIs, MCP, platform-hosted MCP servers, the Salesforce CLI, IDEs and ADLC Skills let developers and agents reach Salesforce from anywhere, and the agent concepts you will hear in customer conversations: deterministic vs probabilistic behavior, skills, A2A and orchestration. It also walks through the five systems of the Agentic Enterprise Architecture: Context (Data 360), Record (Customer 360), Agency (Agentforce), Insight (Tableau) and Engagement (Slack). The unit takes about 25 minutes.
3. [3️⃣ Understand the Customer Challenges AIforce Addresses](03-understand-the-customer-challenges-aiforce-addresses/README.md) · 9 questions
   - This unit explains why most enterprises are still stuck in the shift to agentic AI, even though the results are strong: deal cycles accelerating by 60% with Slack, employees saving 1.5+ hours daily, and 60% autonomous case resolution in customer service. It covers the five core challenges that AIforce addresses: the Context Gap, the Do-It-Yourself Trap, Infrastructure Lag, Artificial Intelligence Governance, and the Developer Tension. You will use these to anchor customer and partner conversations. The next unit covers AIforce's direct answers to each one.
4. [4️⃣ Discover the Solution and Why It Matters](04-discover-the-solution-and-why-it-matters/README.md) · 12 questions
   - This unit explains what AIforce is and why it matters when you talk to customers and partners. AIforce is not a new product. It is an architectural shift that opens the Salesforce platform to any agent, any IDE and any surface. Competitors offer a DIY kit or proprietary gateway. Salesforce offers a managed service built on an open standard, with the Salesforce Trust Layer enforcing security on every action. The unit covers three core capabilities, how coding agents like Claude Code fit in, the agent development lifecycle (ADLC), value by persona, cross-cloud MCPs, the impact on data infrastructure (Data 360) and apps, what is GA versus coming, and how to handle common objections. Use the tables and lists below for quick revision.
5. [5️⃣ Navigate AIforce Pricing Conversations](05-navigate-aiforce-pricing-conversations/README.md) · 12 questions
   - This unit explains how to talk to customers about AIforce pricing. It covers how capacity is measured (in tool calls through the MCP server) and what is included with existing licenses. It also covers how built-in and external agents consume capacity, how customers can add capacity with Flex Credits, and how pay-as-you-go overages and capacity bundles work. It then gives honest answers to the two most common pricing questions: what happens to Agentforce pricing, and whether platform-hosted MCP Servers cost extra. It ends with where to send people for more detail. The key message is that what customers have today is protected, and the pricing model for agentic workloads is still evolving.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Discover What Headless Means for Your Customers

- [ ] I can explain the agentic enterprise and why the shift is happening now.
- [ ] I can state the core message: One platform. Anywhere humans and agents work.
- [ ] I can define headless and explain that agents inherit governance.
- [ ] I can explain "an and, not an or" and why Lightning Experience stays.
- [ ] I can describe developer opportunities (APIs, MCP servers, 30+ coding skills, 60+ MCP tools).
- [ ] I can describe business user opportunities (Slack, Teams, WhatsApp, ChatGPT).
- [ ] I can summarize the retail and financial services use cases.
- [ ] I can name and explain the four pillars: Adoption, Reach, Speed, AI Agent Strategy.
- [ ] I know the resources: #ask-headless-toolkit, First Call Deck and the Objections & FAQ doc.

### Learn the Language of AIforce

- [ ] I can define Headless in one sentence.
- [ ] I can explain APIs, MCP and platform-hosted MCP servers and why hosted servers cut integration time.
- [ ] I can describe the Salesforce CLI and IDEs and how developers use them with AIforce.
- [ ] I can name the three ADLC Skills (Develop, Test, Observe) and say that no Salesforce login is required.
- [ ] I can contrast deterministic and probabilistic agents with an example of each.
- [ ] I can define skills, A2A and orchestration.
- [ ] I can match each system to its product: Context (Data 360), Record (Customer 360), Agency (Agentforce), Insight (Tableau), Engagement (Slack).
- [ ] I can explain Slack's two roles in a headless architecture.
- [ ] I know where to find the resources: #ask-headless-360, the First Call Deck, the Objection Handling & FAQ and Agentforce Vibes IDE.

### Understand the Customer Challenges AIforce Addresses

- [ ] Recall the three proof-point stats: 60% faster deal cycles with Slack, 1.5+ hours saved daily, and 60% autonomous case resolution.
- [ ] Name the five challenges: Context Gap, DIY Trap, Infrastructure Lag, AI Governance, Developer Tension.
- [ ] Explain why a raw database is not enough context for agents.
- [ ] Explain why DIY headless connections fail: they are brittle, complex, and a maintenance burden.
- [ ] Explain that infrastructure lag is about governed execution, not technology readiness.
- [ ] State how AIforce handles governance: the platform security model travels with it, and agents operate within controls.
- [ ] Describe the developer tension and the coding agents named: Cursor, Windsurf, Claude Code.
- [ ] Remember the resources: #ask-headless-360, First Call Deck, and Objection Handling & FAQ.

### Discover the Solution and Why It Matters

- [ ] I can explain that AIforce is an architectural shift, not a new product.
- [ ] I can contrast a managed service on the open standard with a competitor's DIY kit.
- [ ] I can name the three core capabilities: any coding agent/IDE, any UI framework, any surface.
- [ ] I can list the five ADLC phases and describe Agentforce Labs.
- [ ] I can state the value for developers, architects, admins, stakeholders, end users and partners.
- [ ] I can describe each cross-cloud MCP (Tableau, Informatica, Data 360, MuleSoft, Slack, Commerce Cloud).
- [ ] I can explain the three ways Data 360 powers agents, and the under-3-minutes vs 4-24 hours comparison.
- [ ] I know which capabilities are GA, Developer Preview, Beta or coming soon.
- [ ] I can answer the objections on Agentforce, data warehouses, cloud licenses, model lock-in and multiple agents.

### Navigate AIforce Pricing Conversations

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

## 🔗 Source

- [Introduction to AIforce](https://trailhead.salesforce.com/content/employee/modules/introduction-to-know-headless-360)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **1️⃣2️⃣ The Value of Agent Fabric**](../12-the-value-of-agent-fabric/README.md) · [↪️ Next **1️⃣4️⃣ Agentforce Use Case Discovery and Point of View**](../14-agentforce-use-case-discovery-and-point-of-view/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
