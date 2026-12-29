# Customize Agentforce Based on Customer Needs

> [!NOTE]
>
> Section 4 of 4 · Module [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features) · original page: [Customize Agentforce Based on Customer Needs](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/customize-agentforce-360-based-on-customer-needs)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to move from the standard Agentforce top 10 use cases to solutions tailored to a customer's data, processes and culture. It covers five areas. First, a discovery framework that goes beyond requirements gathering. Second, the data and integration architecture that customization depends on. Third, examples of turning standard patterns into specific ones. Fourth, an agile three-phase lifecycle for building and rolling out customizations. Fifth, how to troubleshoot common traps. It closes with a seller's decision matrix for answering "Can it do X?" and a list of common pitfalls. The reading takes about 5 minutes.

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **3️⃣ Enhance End-User Experience**](../03-enhance-end-user-experience/README.md)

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

### 1. Why customize

- Standard implementations get standard results. Tailoring Agentforce to a customer's data, processes and culture is what drives transformation.
- The top 10 use cases are a starting point. You adapt those patterns to solve specific, high-value challenges.

### 2. Discovery Framework

- Discovery must go beyond requirements gathering to uncover the business context. You can't customize what you don't understand.
- Industry-specific requirements: Nebraska Medicine (20% call reduction via Epic integration) and Hero Fincorp (straight-through loan processing) are the patterns cited. For manufacturing, focus on ERP data, IoT signals and supply chain visibility.
- Business process analysis asks three things. Volume: when are the peaks (seasonal or daily)? Friction: where do humans get stuck today? Tech stack: which third-party systems hold the critical data?

### 3. Technical Architecture: Data Foundation

- Customization fails if the data foundation is weak.
- Single Org: use standard objects. It is simple and fast.
- MuleSoft: for complex APIs. The example is DIRECTV pulling from three billing systems.
- Zero Copy Federation: view external data in Data 360 without moving it.
- Bring Your Own Model (BYOM): connect custom models from AWS or Azure for specialized reasoning.
- Agent-to-Agent (A2A): one agent delegates a complex task to a specialized agent.
- MuleSoft AI chain: securely connects agents to legacy systems such as SAP and Oracle.

### 4. Customizing the Top 10 Use Cases

- Take a standard pattern and make it specific.
- Appointment scheduling (standard) becomes resource optimization routing based on technician skill level and service vehicle inventory.
- Account research (standard) becomes a pre-meeting digest that pulls news, stock performance and recent support tickets for a specific strategic account.

### 5. Customization Lifecycle (Agile Approach)

- Don't try to build the perfect agent on day one.
- Phase 1, Discovery and Design (Weeks 1-2): map the business process, define the North Star metrics, and assess risks such as data quality and compliance.
- Phase 2, Iterative Build (Weeks 3-6): Sprint 1 is core configuration with standard actions. Sprint 2 is custom actions (Apex/Flows). Sprint 3 is UX and channel optimization. Sprint 4 is testing and security validation.
- Phase 3, Deploy and Optimize (Weeks 7+): pilot with a friendly user group, monitor Thumbs Up/Thumbs Down feedback, then expand to the enterprise.
- Channel optimization (Sprint 3) means tailoring the experience to the channel. On a messaging channel such as WhatsApp, that means short, punchy responses and avoiding long paragraphs.

### 6. Troubleshooting Customization

- 'It Works in Testing' trap: agents behave differently in Production than in Sandbox. The fix is to ensure data parity. If Production has dirty data, the agent will fail there even if it worked in the clean Sandbox.
- Performance trap: custom actions become a bottleneck. The fix is to move long-running processes to asynchronous (background) execution. Don't make the user wait 30 seconds for a spinner.

### 7. Seller's Consultation Framework

- When a customer asks 'Can it do X?', use a decision matrix based on impact and complexity.
- High Impact / Low Complexity (the sweet spot): standard features applied to high-value data. Do this first.
- High Impact / High Complexity (strategic): multi-system integration. Plan it for Phase 2.
- Low Impact / High Complexity: avoid. It is over-engineering.

### 8. Common Pitfalls to Avoid

- Over-engineering: building custom code when a standard Flow would work.
- Ignoring change management: building a great tool that no one is trained to use.
- Underestimating data quality: building a smart agent on poor data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Zero Copy Federation | A data strategy that lets you view external data in Data 360 without moving it. |
| Bring Your Own Model (BYOM) | Connecting custom models from AWS or Azure to Agentforce for specialized reasoning. |
| Agent-to-Agent (A2A) | An integration pattern where one agent delegates a complex task to a specialized agent. |
| MuleSoft AI chain | An integration pattern that securely connects agents to legacy systems such as SAP and Oracle. |
| North Star metrics | The key success metrics defined in Phase 1 (Discovery and Design) of the customization lifecycle. |
| Data parity | Keeping Sandbox and Production data comparable, so an agent that works in testing also works in Production. |
| Asynchronous execution | Background processing of long-running custom actions, so users don't wait on a spinner. |
| Sweet Spot | High Impact / Low Complexity work in the decision matrix: standard features on high-value data, done first. |
| Over-engineering | Building custom code or complex solutions when a standard feature, such as a standard Flow, would work. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why discovery must go beyond requirements gathering, and name the three business process questions (volume, friction, tech stack).
- [ ] Match each data strategy to its use: Single Org, MuleSoft, Zero Copy Federation, BYOM.
- [ ] Distinguish A2A from MuleSoft AI chain.
- [ ] Give an example of customizing a standard use case (appointment scheduling, account research).
- [ ] Recall the three lifecycle phases with timings and the four build sprints in order.
- [ ] Explain the 'It Works in Testing' trap and its fix (data parity).
- [ ] Explain the performance trap and its fix (asynchronous execution).
- [ ] Place a request in the impact/complexity matrix and say what to do with it.
- [ ] List the three common pitfalls.
- [ ] Describe the best practice for messaging channels such as WhatsApp (short, punchy responses).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When tailoring the Agentforce user experience for a deployment on WhatsApp, which configuration strategy aligns with best practices for that specific channel?

- [ ] A. Replicating the exact rich media elements and long-form paragraphs used in the web chat deployment to ensure total brand consistency.
- [x] **B. Configuring the agent to use short, punchy responses and avoiding long paragraphs.** ✅
- [ ] C. Implementing complex custom Lightning Web Components to handle intricate data entry tasks directly within the messaging interface.
- [ ] D. Configuring the agent to default to voice-only interactions to bypass the visual limitations of text-based messaging on small screens.

**Answer:** B

> [!TIP]
>
> **Why:** UX and channel optimization (Sprint 3) means adapting the agent to the channel. On a mobile messaging channel like WhatsApp, short, punchy responses without long paragraphs work best. Copying web chat's long-form content ignores the channel. Complex LWCs for data entry don't fit a messaging interface. Defaulting to voice-only discards the text channel the customer chose.

### Question 2

Which set of questions belongs to the Business Process Analysis part of discovery?

- [x] **A. Volume (peaks), Friction (where humans get stuck), Tech Stack (third-party systems holding critical data)** ✅
- [ ] B. Cost, Timeline, Headcount
- [ ] C. Sandbox, Production, Developer org
- [ ] D. Standard, Custom, Strategic

**Answer:** A

> [!TIP]
>
> **Why:** Business process analysis looks at volume (seasonal or daily peaks), friction (where humans get stuck today) and the tech stack (third-party systems holding critical data). The other options are not part of that framework.

### Question 3

A customer's critical data sits in an external system and they don't want to move it, but they want to see it in Data 360. Which approach fits?

- [x] **A. Zero Copy Federation** ✅
- [ ] B. Bring Your Own Model
- [ ] C. Single Org standard objects only
- [ ] D. Agent-to-Agent delegation

**Answer:** A

> [!TIP]
>
> **Why:** Zero Copy Federation lets you view external data in Data 360 without moving it. BYOM connects custom AI models, Single Org uses standard objects, and A2A delegates tasks between agents.

### Question 4

Which scenario is the source's example for using MuleSoft in the data strategy?

- [ ] A. A single org using only standard objects
- [x] **B. DIRECTV pulling from three billing systems** ✅
- [ ] C. Connecting a custom model from Azure
- [ ] D. Viewing external data without copying it

**Answer:** B

> [!TIP]
>
> **Why:** MuleSoft is for complex APIs, with DIRECTV pulling from three billing systems as the example. Standard objects are Single Org, a custom Azure model is BYOM, and viewing data without copying is Zero Copy.

### Question 5

In the agile customization lifecycle, what is built in Sprint 2?

- [ ] A. Core configuration with standard actions
- [x] **B. Custom actions (Apex/Flows)** ✅
- [ ] C. UX and channel optimization
- [ ] D. Testing and security validation

**Answer:** B

> [!TIP]
>
> **Why:** Sprint 1 is core configuration (standard actions). Sprint 2 is custom actions (Apex/Flows). Sprint 3 is UX and channel optimization. Sprint 4 is testing and security validation.

### Question 6

An agent works well in Sandbox but fails in Production. According to the unit, what is the most likely cause and fix?

- [x] **A. Production has dirty data. Ensure data parity between environments.** ✅
- [ ] B. Sandbox has too little storage. Increase the limits.
- [ ] C. The agent has too many standard actions. Remove them.
- [ ] D. The channel is wrong. Switch to voice.

**Answer:** A

> [!TIP]
>
> **Why:** This is the 'It Works in Testing' trap. If Production has dirty data, the agent fails there even though it worked in the clean Sandbox. The fix is data parity.

### Question 7

A custom action takes about 30 seconds and users stare at a spinner. What is the recommended fix?

- [ ] A. Add more standard actions
- [x] **B. Move the long-running process to asynchronous (background) execution** ✅
- [ ] C. Pilot with a friendlier user group
- [ ] D. Replace the action with Zero Copy Federation

**Answer:** B

> [!TIP]
>
> **Why:** This is the performance trap. Long-running custom actions should run asynchronously in the background so users don't wait.

### Question 8

Using the Seller's Consultation Framework, how should you treat a request that is High Impact / High Complexity, such as a multi-system integration?

- [ ] A. Do it first as the sweet spot
- [ ] B. Avoid it as over-engineering
- [x] **C. Treat it as strategic and plan it for Phase 2** ✅
- [ ] D. Ignore it until after enterprise rollout

**Answer:** C

> [!TIP]
>
> **Why:** High Impact / High Complexity work is strategic and is planned for Phase 2. The sweet spot is High Impact / Low Complexity (do first), and Low Impact / High Complexity is avoided.

### Question 9

Which are listed as common pitfalls to avoid when customizing Agentforce? (Select all that apply.)

- [x] **A. Over-engineering with custom code when a standard Flow would work** ✅
- [x] **B. Ignoring change management** ✅
- [x] **C. Underestimating data quality** ✅
- [ ] D. Piloting with a friendly user group

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three pitfalls are over-engineering, ignoring change management and underestimating data quality. Piloting with a friendly user group is a recommended Phase 3 practice, not a pitfall.

### Question 10

Which activities belong to Phase 1: Discovery and Design (Weeks 1-2)? (Select all that apply.)

- [x] **A. Map the business process** ✅
- [x] **B. Define the North Star metrics** ✅
- [x] **C. Assess risks such as data quality and compliance** ✅
- [ ] D. Expand to the enterprise

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Phase 1 covers mapping the process, defining North Star metrics and assessing risks. Expanding to the enterprise happens in Phase 3 (Weeks 7+).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A, B, C |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Agentforce Based on Customer Needs](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/customize-agentforce-360-based-on-customer-needs)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **3️⃣ Enhance End-User Experience**](../03-enhance-end-user-experience/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
