# Calculate Your Project’s CCR

> [!NOTE]
>
> Section 2 of 3 · Module [Sandbox Project Implementation and Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff) · original page: [Calculate Your Project’s CCR](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/calculate-your-projects-ncr)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Customer Consumed Revenue (CCR), the metric Salesforce uses to measure customer success in a consumption-based AI model such as Agentforce. You learn to define CCR, estimate the CCR impact of an agentic workflow with a simple formula (total annual interactions multiplied by average credits per interaction), and design agents for credit efficiency by pruning grounding context, using atomic actions, and monitoring latency. The goal is for technical leads to build sticky, valuable agents that drive sustainable, consistent credit consumption.

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [⬅️ Previous **1️⃣ Build an Agent in a Sandbox**](../01-build-an-agent-in-a-sandbox/README.md) · [↪️ Next **3️⃣ Execute Change Management and Project Handoff**](../03-execute-change-management-and-project-handoff/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Understand the Customer Consumed Revenue Metric

- Customer Consumed Revenue (CCR) is the metric Salesforce uses to measure customer success.
- In a consumption-based model like Agentforce, CCR represents the value of the credits used by the customer.
- High CCR indicates the agent is actively solving problems and performing work.
- For an advanced architect, success is not just go-live but sustainable value.
- Technical leads should design agents that are sticky: efficient and valuable enough to become part of the customer's daily operations, leading to consistent credit consumption.

### 2. Calculate Credit Impact

- Model the expected workload of the agent to estimate consumption.
- Formula: [Total Annual Interactions] x [Average Credits Per Interaction] = Estimated CCR.
- Consider reasoning depth: an agent doing simple record lookups consumes fewer credits than one doing multistep reasoning across unstructured data using advanced MCP connectors.
- Calculating during the design phase helps ensure the customer has allocated enough flex credits to support their business goals.

### 3. Optimize for Credit Efficiency

- Architect for CCR by maximizing the Value-to-Credit Ratio.
- Prune grounding context: do not send unnecessary data to the LLM, because more tokens mean more credit consumption without increasing accuracy.
- Use atomic actions: design actions that resolve tasks in the fewest possible turns.
- Monitor latency: high latency often indicates inefficient reasoning loops that waste credits on unproductive thinking time.

### 4. Resources

- Slack canvas: FY27 Consumption and Customer Consumed Revenue (CCR) Resource Hub.
- Google Slides: FY27 CCR Comp Enablement.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Customer Consumed Revenue (CCR) | The metric Salesforce uses to measure customer success; in consumption-based models like Agentforce it represents the value of credits the customer uses. |
| Flex credits | Credits allocated to the customer to fund agent consumption; they should be sized during design to support business goals. |
| Value-to-Credit Ratio | The value delivered relative to credits consumed; architects aim to maximize it. |
| Grounding context | Data sent to the LLM to ground its responses; it should be pruned to avoid unneeded tokens and credits. |
| Atomic action | An action designed to resolve a task in the fewest possible turns. |
| Sticky agent | An agent so efficient and valuable that it becomes core to daily operations, driving consistent consumption. |
| Reasoning depth | How complex the agent's reasoning is, from simple record lookups to multistep reasoning over unstructured data; deeper reasoning consumes more credits. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### CCR estimate formula (worked example)

```text
Estimated CCR = Total Annual Interactions x Average Credits Per Interaction

Example (illustrative numbers): 200,000 interactions x 5 credits = 1,000,000 credits
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define CCR as the value of credits used by the customer in a consumption-based model.
- [ ] Recall the formula: Total Annual Interactions x Average Credits Per Interaction = Estimated CCR.
- [ ] Explain how reasoning depth affects credits per interaction.
- [ ] Explain why to model CCR in design: ensure enough flex credits are allocated.
- [ ] List the three efficiency practices: prune grounding context, use atomic actions, monitor latency.
- [ ] Explain what a sticky agent is and why it matters.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In a consumption-based AI model like Agentforce, how is CCR specifically defined to represent customer success?

- [ ] A. The initial licensing fee paid by the customer for access to the Agentforce platform.
- [x] **B. The total value of credits used by the customer as the agent performs work.** ✅
- [ ] C. The number of active users currently logged into the AI management console.
- [ ] D. The total amount of data stored within the customer’s unstructured data cloud.

**Answer:** B

> [!TIP]
>
> **Why:** CCR represents the value of the credits the customer uses as the agent performs work. It is not a licensing fee, user count, or data storage measure.

### Question 2

A technical lead is designing an agentic workflow and needs to estimate the CCR impact. Which set of variables should they use to calculate this projection?

- [ ] A. Total API calls multiplied by the average latency per reasoning loop.
- [ ] B. Total annual interactions multiplied by the number of active MCP connectors.
- [x] **C. Total annual interactions multiplied by the average credits used per interaction.** ✅
- [ ] D. Total system uptime multiplied by the reasoning depth of the specific LLM.

**Answer:** C

> [!TIP]
>
> **Why:** The formula is Total Annual Interactions x Average Credits Per Interaction = Estimated CCR. The other options use variables (latency, connector count, uptime) not in the formula.

### Question 3

What does a high CCR indicate?

- [x] **A. The agent is actively solving problems and performing work.** ✅
- [ ] B. The agent is idle and rarely used.
- [ ] C. The customer has not purchased enough credits.
- [ ] D. The agent has low latency only.

**Answer:** A

> [!TIP]
>
> **Why:** High CCR indicates the agent is actively solving problems and performing work, reflecting real consumption.

### Question 4

Why should you calculate estimated CCR during the design phase?

- [x] **A. To ensure the customer has allocated enough flex credits to support business goals.** ✅
- [ ] B. To avoid needing to monitor latency later.
- [ ] C. To eliminate the need for grounding data.
- [ ] D. To set the number of licensed users.

**Answer:** A

> [!TIP]
>
> **Why:** Modeling during design lets you confirm the customer has enough flex credits allocated for the expected workload.

### Question 5

Which agent is likely to consume MORE credits per interaction?

- [ ] A. An agent performing simple record lookups.
- [x] **B. An agent performing multistep reasoning across unstructured data using advanced MCP connectors.** ✅
- [ ] C. Both consume the same.
- [ ] D. Neither consumes credits.

**Answer:** B

> [!TIP]
>
> **Why:** Greater reasoning depth, such as multistep reasoning over unstructured data with advanced MCP connectors, consumes more credits than simple lookups.

### Question 6

Why should you prune grounding context?

- [x] **A. More tokens mean more credit consumption without increasing accuracy.** ✅
- [ ] B. It increases the number of interactions.
- [ ] C. It is required to enable MCP connectors.
- [ ] D. It raises latency intentionally.

**Answer:** A

> [!TIP]
>
> **Why:** Sending unnecessary data to the LLM adds tokens and credit use without improving accuracy, so pruning improves the Value-to-Credit Ratio.

### Question 7

What is the purpose of designing atomic actions?

- [x] **A. To resolve tasks in the fewest possible turns.** ✅
- [ ] B. To maximize the number of reasoning loops.
- [ ] C. To store more data in the agent.
- [ ] D. To increase token count.

**Answer:** A

> [!TIP]
>
> **Why:** Atomic actions resolve tasks in as few turns as possible, reducing wasted credits.

### Question 8

High latency in an agent often indicates what?

- [x] **A. Inefficient reasoning loops that waste credits on unproductive thinking time.** ✅
- [ ] B. A high Value-to-Credit Ratio.
- [ ] C. Too few annual interactions.
- [ ] D. Optimal grounding context.

**Answer:** A

> [!TIP]
>
> **Why:** High latency often signals inefficient reasoning loops that burn credits without productive work, so monitor it.

### Question 9

Which are credit-efficiency practices for architects? (Select all that apply.)

- [x] **A. Prune grounding context** ✅
- [x] **B. Use atomic actions** ✅
- [x] **C. Monitor latency** ✅
- [ ] D. Send all available data to the LLM for safety

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Pruning context, atomic actions, and monitoring latency maximize the Value-to-Credit Ratio. Sending all data adds tokens and credits without accuracy gains.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Calculate Your Project’s CCR](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/calculate-your-projects-ncr)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [⬅️ Previous **1️⃣ Build an Agent in a Sandbox**](../01-build-an-agent-in-a-sandbox/README.md) · [↪️ Next **3️⃣ Execute Change Management and Project Handoff**](../03-execute-change-management-and-project-handoff/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
