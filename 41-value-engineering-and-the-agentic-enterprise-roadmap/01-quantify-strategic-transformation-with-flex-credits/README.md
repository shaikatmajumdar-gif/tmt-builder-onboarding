# Quantify Strategic Transformation with Flex Credits

> [!NOTE]
>
> Section 1 of 3 · Module [Value Engineering and the Agentic Enterprise Roadmap](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap) · original page: [Quantify Strategic Transformation with Flex Credits](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/quantify-strategic-transformation-with-flex-credits)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains Flex Credits, the consumption-based pricing currency for Agentforce, and shows how to turn them into a CFO-ready business case. It covers the credit math (100,000 credits = $500), the rate card, the Digital Wallet, cost-avoidance and revenue-uplift examples (Asymbl, Lennar), a 3-year global bank ROI pattern, value engineering best practices, a six-step ROI model, and responses to common finance and procurement objections.

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [↪️ Next **2️⃣ Use Complex Solution Blueprints for Global Industries**](../02-use-complex-solution-blueprints-for-global-industries/README.md)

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

### 1. The Currency of Agility

- Traditional software pricing relies on fixed seat licenses. The Agentic Enterprise needs a more flexible approach.
- Flex Credits are the consumption-based pricing model for Agentforce. Customers pay for the actual work the agent performs, not for a set number of users who may or may not use the tool.
- Cost aligns with value. As agents resolve more cases, process more orders or qualify more leads, they consume more credits. If demand drops, costs scale down automatically.
- The single source of truth for Agentforce pricing is the FY27 Agentforce SKU Quoting Guide canvas.

### 2. How to Calculate Flex Credits

- Foundation: 100,000 Flex Credits = $500, so 1 Flex Credit = $0.005.
- 1 Standard Action in production = 20 credits = $0.10. 1 Standard Action in sandbox = 16 credits = $0.08.
- Rate card (effective June 17, 2026): Custom Action (production) 20 credits/$0.10. Standard Voice Action (production) 30 credits/$0.15. Basic Prompt 2 credits/$0.01. Standard Prompt 6 credits/$0.03. Advanced Prompt 16 credits/$0.08. Help Agent Resolution 400 credits/$2.00. Data 360 Queries 3 credits/$0.02. Data 360 Segmentation 50 credits/$0.25.
- Standard Prompts were updated from 4 to 6 credits effective June 17, 2026. AIforce usage types were added June 17, 2026, and CRUD and Process Invocation multipliers are to be confirmed at Dreamforce. Help Agent Resolutions ($2.00 per successful autonomous resolution) are GA as of July 6, 2026.
- Quick formula: estimate the number of actions, multiply by 20 (production) or 16 (sandbox) to get total credits, then divide by 100,000 and multiply by $500. Example: 10,000 actions x 20 = 200,000 credits, which is $1,000.
- Data 360 Credits are a separate currency from Flex Credits with a different tiered multiplier model. Do not combine them in the same Flex Credits calculation.
- Flex Credits replace the old conversation-based model. They are a unified currency covering every action a deployment performs, including data queries, prompt calls and voice interactions. A business case that only counts conversations leaves value on the table.

### 3. Customer Examples: Cost Avoidance and Revenue Uplift

- Cost avoidance (Asymbl): you could save $575K annually by avoiding additional hiring while scaling operations 5x. Flex Credits consumption replaces labor spend rather than adding to it.
- Revenue uplift (Lennar): Lennar expects a 25% increase in home sales through after-hours engagement. The consumption cost funds the capability, and the capability generates the return.
- Combining conversation-based ROI, cost avoidance and revenue uplift presents a strategic multiplier, not just a pricing model.

### 4. The Digital Wallet

- The Digital Wallet is a centralized account that holds a customer's purchased Flex Credits. It gives a transparent view of consumption across agents and departments.
- Track usage in real time: see exactly how many credits each agent consumes.
- Forecast future needs: use historical data to predict when to top up credits.
- Allocate resources: distribute credits to specific business units based on priority and performance.

### 5. Build the Business Case Framework

- To move from pilot to full-scale rollout, prove ROI to the CFO.
- Labor displacement: calculate the hours saved by automating routine tasks.
- Increased throughput: measure the additional volume of work (such as lead qualification) handled without increasing headcount.
- Scalability: contrast the cost of adding 1,000 agents via Flex Credits with the cost of hiring and training 1,000 human employees.
- Position Flex Credits as a strategic asset, not just a cost.

### 6. Real-World Pattern: Global Bank 3-Year ROI Model

- A multinational bank deploys Agentforce across customer service, fraud detection and loan underwriting, and projects 5 million agent conversations per year by year 3. Seat-based licensing is often cost-prohibitive where thousands of employees only need occasional access.
- Year 1 (Pilot): high-volume tasks such as password resets and order tracking. 5x ROI by avoiding the cost of three full-time employees.
- Year 2 (Expansion): adds fraud detection and loan underwriting. Cost per conversation drops due to enterprise discounts, giving 6.8x ROI.
- Year 3 (Scale): all channels, including Slack, mobile and SMS. 8x ROI and $12 million in traditional labor costs avoided.
- The investment pays for itself in the first year and keeps scaling profitably.

### 7. Value Engineering Best Practices

- Prioritize high-utility topics: start with high-volume, low-complexity topics for immediate ROI and a controlled test of credit consumption.
- Audit chit-chat consumption: use analytics to see whether agents spend credits on non-business conversations, and refine instructions to keep them task-focused.
- Right-size the model: not every task needs a high-performance LLM. Use Model Builder to choose a model that fits the task's complexity, saving credits while maintaining performance.

### 8. Six Steps to Build Your Business Case

- Step 1, Baseline current costs: identify the work to automate and calculate what human agents cost today (for example, 15 agents handling 10,000 tickets a month).
- Step 2, Estimate conversation volume: use historical data and the number of turns or interactions per ticket or lead to get monthly volume.
- Step 3, Calculate the cost of credits: apply pricing to projected volume, factor in volume discounts as the deployment grows, and remember credits cover every action, including data queries and voice.
- Step 4, Calculate net savings and ROI: for example, $1.5M baseline labor minus $283,000 credit cost gives over $1.2M net savings. Ratio: for every $1 spent on Flex Credits, the organization saves $4.30 in labor costs.
- Step 5, Model multi-year scaling: Year 1 is 708,000 conversations, $283,000 cost and $1.505M labor avoided. Year 2 is 1.06M, $382,000 and $2.25M. Year 3 is 1.59M, $509,000 and $3.37M. Total is 3.35M conversations, $1.17M cost and $7.12M labor avoided, a 3-year net ROI of about 3.8x.
- Step 6, Quantify redeployed talent: service agents handle complex escalations (higher CSAT), sales reps focus on enterprise deals (higher win rates), and operations specialists build process improvements (fewer errors). Shifting 28 FTEs to strategic work projects about $2 million per year in additional revenue uplift.

### 9. Handling Common Objections

- Can't forecast consumption: start with a committed consumption agreement, committing to credits over 12 months with volume discounts upfront, and use monthly dashboards to track spend in real time.
- Usage spikes and budget overruns: build in guardrails such as monthly caps and alerts at 80% of the limit. A spike signals the agent is delivering significant value.
- Vendor lock-in: multi-year agreements with locked-in rates give cost predictability for 3-5 years. Flex Credits can scale up or down, unlike idle seat licenses.
- Switch to seat-based licensing: this is cost-prohibitive for agents because one agent can serve thousands of users. You shouldn't pay for 10,000 licenses so employees can occasionally ask a question.
- Fixed-price contract with no variable costs: use a hybrid model with a fixed annual commitment and overage protection. Unused credits can often roll over to the next year.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Flex Credits | The consumption-based, unified currency for Agentforce. 100,000 credits = $500, and customers pay only for actions agents perform. |
| Digital Wallet | A centralized account that holds purchased Flex Credits and lets customers track usage in real time, forecast needs and allocate credits to business units. |
| Standard Action | A unit of agent work costing 20 credits ($0.10) in production and 16 credits ($0.08) in sandbox. |
| Help Agent Resolution | A usage type costing 400 credits ($2.00) per successful autonomous resolution, GA as of July 6, 2026. |
| Data 360 Credits | A separate currency from Flex Credits with a tiered multiplier model. They must not be combined in Flex Credits calculations. |
| Committed consumption agreement | A commitment to a set amount of credits over 12 months in return for upfront volume discounts, which helps with budget forecasting. |
| Cost avoidance | Savings from scaling operations without adding headcount, such as Asymbl's $575K annual saving. |
| Revenue uplift | New revenue enabled by agent capabilities, such as Lennar's expected 25% increase in home sales via after-hours engagement. |
| Model Builder | The tool used to choose an LLM that fits a task's complexity, saving credits while maintaining performance. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Flex Credits cost formula

```text
actions = 10,000
credits = actions x 20            # production (use 16 for sandbox)
        = 200,000
cost    = credits / 100,000 x $500
        = $1,000
```

### Net savings and ratio

```text
Net savings = $1.5M labor - $283,000 credits = over $1.2M
Ratio: $1 in Flex Credits saves $4.30 in labor
3-year: $7.12M avoided / $1.17M cost = about 6.1x gross labor avoided to cost; the source states ~3.8x net ROI
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] State that 100,000 Flex Credits = $500 and 1 credit = $0.005.
- [ ] Recall production vs sandbox Standard Action cost (20 credits/$0.10 vs 16 credits/$0.08).
- [ ] Recall other rate card entries: Voice 30, Basic Prompt 2, Standard Prompt 6, Advanced Prompt 16, Help Agent Resolution 400, Data 360 Queries 3, Segmentation 50.
- [ ] Apply the quick formula to calculate cost from an action count.
- [ ] Remember that Data 360 Credits are a separate currency.
- [ ] Explain the Digital Wallet's three capabilities.
- [ ] Cite Asymbl ($575K, 5x) and Lennar (25% home sales) examples.
- [ ] Recall the bank's 5x, 6.8x and 8x ROI progression and the $12M avoided.
- [ ] Walk through the six business case steps and the 3.8x 3-year ROI.
- [ ] Answer the five common objections with the recommended responses.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A CFO is concerned about over-provisioning AI licenses that may go unused. How do Flex Credits address this concern?

- [ ] A. They require a fixed monthly fee regardless of usage.
- [x] **B. They provide an elastic, unified currency that allows the company to pay only for the AI capabilities they consume across any cloud.** ✅
- [ ] C. They can only be used for human service agents.
- [ ] D. They expire every 24 hours to ensure rapid usage.

**Answer:** B

> [!TIP]
>
> **Why:** Flex Credits are consumption-based and unified, so customers pay only for the work consumed. A fixed fee, human-agent-only use or 24-hour expiry are not features of the model.

### Question 2

An architect is calculating the projected annual cost for an Agentforce deployment. Based on the standard rate card, what is the specific consumption and cost associated with a single Standard Action executed in a production environment?

- [ ] A. 16 credits at a cost of $0.08 per unit
- [ ] B. 2 credits at a cost of $0.01 per unit
- [x] **C. 20 credits at a cost of $0.10 per unit** ✅
- [ ] D. 30 credits at a cost of $0.15 per unit

**Answer:** C

> [!TIP]
>
> **Why:** A production Standard Action is 20 credits = $0.10. 16 credits/$0.08 is sandbox, 2 credits/$0.01 is a Basic Prompt, and 30 credits/$0.15 is a Standard Voice Action.

### Question 3

How much does 10,000 production Standard Actions cost in Flex Credits?

- [ ] A. $500
- [x] **B. $1,000** ✅
- [ ] C. $2,000
- [ ] D. $800

**Answer:** B

> [!TIP]
>
> **Why:** 10,000 x 20 = 200,000 credits. Divided by 100,000 and multiplied by $500, that is $1,000. The sandbox equivalent (16 credits) would be $800.

### Question 4

What is the dollar value of one Flex Credit?

- [ ] A. $0.05
- [x] **B. $0.005** ✅
- [ ] C. $0.01
- [ ] D. $0.10

**Answer:** B

> [!TIP]
>
> **Why:** 100,000 credits = $500, so 1 credit = $0.005. $0.10 is the cost of a production Standard Action, not one credit.

### Question 5

Which capabilities does the Digital Wallet provide?

- [x] **A. Tracking usage in real time** ✅
- [x] **B. Forecasting future credit needs** ✅
- [x] **C. Allocating credits to business units** ✅
- [ ] D. Converting Flex Credits into Data 360 Credits

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Digital Wallet tracks usage, supports forecasting from historical data and allocates credits by priority. The source does not describe converting Flex Credits into Data 360 Credits, which are a separate currency.

### Question 6

A finance team asks how to budget when they can't forecast consumption. What is the recommended response?

- [ ] A. Switch to seat-based licensing
- [x] **B. Offer a committed consumption agreement with upfront volume discounts and use monthly dashboards** ✅
- [ ] C. Tell them to avoid pilots
- [ ] D. Remove all usage caps

**Answer:** B

> [!TIP]
>
> **Why:** A 12-month committed consumption agreement gives predictability and discounts, and dashboards track spend in real time. Seat-based licensing is cost-prohibitive for agents.

### Question 7

In the global bank pattern, which year delivers 8x ROI and $12 million in avoided labor costs?

- [ ] A. Year 1 (Pilot)
- [ ] B. Year 2 (Expansion)
- [x] **C. Year 3 (Scale)** ✅
- [ ] D. None of the years

**Answer:** C

> [!TIP]
>
> **Why:** Year 3 deploys agents across all channels and achieves 8x ROI with $12M avoided. Year 1 is 5x and Year 2 is 6.8x.

### Question 8

Which are value engineering best practices for optimizing credit use?

- [x] **A. Start with high-volume, low-complexity topics** ✅
- [x] **B. Audit chit-chat consumption** ✅
- [x] **C. Right-size the model with Model Builder** ✅
- [ ] D. Always use the highest-performance LLM

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The source recommends prioritizing high-utility topics, auditing non-business conversation and right-sizing the model. Always using the largest LLM wastes credits.

### Question 9

Why is Data 360 Credits usage not added into a Flex Credits calculation?

- [x] **A. They are a separate currency with a different tiered multiplier model** ✅
- [ ] B. They are free
- [ ] C. They only apply to sandboxes
- [ ] D. They are identical to Flex Credits

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 Credits are a separate currency, so they must not be combined with Flex Credits in the same calculation.

### Question 10

A customer fears runaway costs if usage spikes. Which response fits?

- [ ] A. Nothing can be done
- [x] **B. Set monthly caps and alerts at 80% of the limit, and note that a spike signals the agent is delivering value** ✅
- [ ] C. Cancel the agent
- [ ] D. Move to 10,000 seat licenses

**Answer:** B

> [!TIP]
>
> **Why:** The platform supports guardrails such as monthly caps and alerts at 80%. Spikes indicate value, and seat licenses would be wasteful.

### Question 11

What does the 3-year model in the business case (Step 5) show as the approximate net ROI?

- [ ] A. 1.2x
- [x] **B. 3.8x** ✅
- [ ] C. 6.8x
- [ ] D. 8x

**Answer:** B

> [!TIP]
>
> **Why:** With $1.17M total credit cost and $7.12M labor avoided, the unit states the 3-year net ROI is approximately 3.8x. 6.8x and 8x are the bank's Year 2 and Year 3 figures.

### Question 12

What is the hybrid-model response to a procurement demand for a fixed-price contract with no variable costs?

- [ ] A. Refuse the request
- [x] **B. Commit to a fixed annual spend with overage protection, and unused credits can often roll over** ✅
- [ ] C. Pay per seat monthly
- [ ] D. Use only sandbox credits

**Answer:** B

> [!TIP]
>
> **Why:** The hybrid model gives budget certainty through a fixed commitment and overage protection, while keeping consumption flexibility through potential rollover.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | C |
| 8 | A, B, C |
| 9 | A |
| 10 | B |
| 11 | B |
| 12 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Quantify Strategic Transformation with Flex Credits](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/quantify-strategic-transformation-with-flex-credits)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [↪️ Next **2️⃣ Use Complex Solution Blueprints for Global Industries**](../02-use-complex-solution-blueprints-for-global-industries/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
