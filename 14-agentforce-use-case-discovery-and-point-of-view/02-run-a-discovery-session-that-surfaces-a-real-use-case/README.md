# Run a Discovery Session That Surfaces a Real Use Case

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce Use Case Discovery and Point of View](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view) · original page: [Run a Discovery Session That Surfaces a Real Use Case](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view/run-a-discovery-session-that-surfaces-a-real-use-case)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches a short, repeatable way to run an Agentforce discovery call that ends with a real use case and a clear next step, not a vague platform story. The chain is: ask where the customer is today and where they want to be in 12 months, place them on the Agentic Maturity Model, check their ambition, qualify the deal with the Agent-Ready framework, then anchor your POV (point of view) on a service use case. Involve solution engineers (SEs) who know current product gaps and limitations before you build a use case or POV. The unit takes about 10 minutes. It ends with a Slackbot prompt that builds a pre-meeting checklist.

---
---

[↩️ Back to **Agentforce Use Case Discovery and Point of View**](../README.md) · [⬅️ Previous **1️⃣ Turn Your Agentforce Sale into a Success**](../01-turn-your-agentforce-sale-into-a-success/README.md) · [↪️ Next **3️⃣ Build a POV That Lands with Any Buyer**](../03-build-a-pov-that-lands-with-any-buyer/README.md)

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

### 1. Where most discovery calls go wrong

- Discovery sessions usually stall because the conversation stays at the vision level, not because the customer lacks interest. The seller arrives with a platform story and the customer leaves with no clear next step.
- The fix is to start with where the customer is, not where you want them to be.
- Ask two questions before anything else: 'Where are you today with AI?' and 'Where do you want to be in 12 months?'
- The chain is: answers place the customer on a maturity model, the maturity model tells you which use case fits, and the use case gives you the POV.
- Do not run use case discovery or create a POV without SEs who know current product gaps and limitations. A good use case depends on customer readiness variables such as data, tech stack, and industry (regulated or not, and more).

### 2. Step 1: Place the customer on the Agentic Maturity Model

- The Agentic Maturity Model is a Salesforce framework with five levels (0 to 4). It assesses where an organization is today and where it needs to go. CIO-level buyers are starting to use it to evaluate their own readiness. The unit's learning objective calls it a 'three-stage' model, but the unit body describes five levels.
- Level 0, Fixed Rules and Repetitive Tasks: rules-based automation such as chatbots and scripted workflows, with no real AI reasoning. Example: 'We have a bot that handles FAQs.'
- Level 1, Information Retrieval Agents: agents assist and make recommendations, and reps review and act.
- Level 2, Simple Orchestration, Single Domain: autonomous agents handle end-to-end tasks within one domain without rep approval. Most initial Agentforce deployments land here. Example: 'Our service agent resolves password resets on its own.'
- Level 3, Complex Orchestration, Multiple Domain: agents run multistep workflows across domains, for example closing a case and triggering a credit memo. Example: agents in Sales and Service that don't share data cleanly.
- Level 4, Multi-Agent Orchestration: multiple agents, potentially from different providers, collaborate across the enterprise. This requires interoperability standards and enterprise-level governance. Example: 'We're running six agents but need a way to coordinate them.'
- You can usually place a customer within the first 10 minutes by listening to what they describe. A VP of service with 8,000 cases a month, 60% of them password resets, where agents flag them but reps still close them, is at level 1 with a clear path to level 2. A CTO with agents in Sales and Finance that don't talk to each other is at level 3.
- The level tells you what to sell, what to prove, and how fast to move. It also shows where the governance and data readiness conversation should go.
- The model includes five organizational readiness factors that deepen discovery for ready customers: strategy, expertise and culture, security and guardrails, technology platform, and data foundation.

### 3. Step 2: Check their ambition

- Knowing the level isn't enough. You also need to know how fast the customer wants to move.
- Ask: 'In 12 months, what would success with AI look like for your organization?'
- A level 1 customer with high ambition is a fast track to an autonomous agent deployment in 90 days. A level 2 customer with low ambition needs proof of value before expanding.
- Misreading ambition is how deals stall at proposal.
- Use the readiness factors to assess ambition. One strategy-alignment question, 'How well does your AI strategy support your business objectives?', tells you more about pace and commitment than a BANT qualification question.

### 4. Step 3: Qualify with Agent-Ready

- Check that the opportunity is real before you invest in a full POV. Agent-Ready is a qualification framework from ARH Module 5: Discovery & POV. It extends the MEDDIC sales methodology for agentic deals.
- A (Agentic maturity): data readiness, API connectivity, and existing automation.
- G (Governance and trust): AI policies, data privacy, and compliance requirements.
- E (Executive sponsorship): C-suite buy-in and budget allocated for AI.
- N (Need urgency): compelling events such as labor costs, CX gaps, and competitive pressure.
- T (Technical foundation): CRM readiness, integration capability, and change capacity.
- You don't need to ask every question out loud, but you need answers to all five before you spend time building a POV.

### 5. Step 4: Start with service

- Service is the highest-probability entry point for three reasons.
- The process is documented. Customers know their case volume, resolution rates, and escalation paths.
- The ROI is visible and fast. A service agent that resolves 40% of cases end to end produces a measurable outcome within 90 days.
- The case resonates with multiple buyers. A COO sees operational efficiency, a chief customer officer sees CSAT improvement, and a CFO sees cost reduction without headcount changes.
- The unlocking discovery question is: 'What percentage of your customer service inquiries are routine and repetitive?' Most customers answer between 40% and 70%. That number is your use case and your opening.

### 6. Put Slackbot to work

- Before a customer meeting, open Slackbot and paste: 'Help me prep for an Agentforce discovery call with [account name] by using the ARH Module 3 Your Agentic Journey: Discovery & Assessment canvas to create a pre-meeting checklist.' Replace [account name] with the customer's name.
- Pay attention to the first next step that Slackbot proposes. That lets you arrive with a plan and leave with a use case.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| POV (point of view) | The tailored perspective you build for a customer, anchored on a specific use case. |
| SE (solution engineer) | A product and technical expert who knows current product gaps and limitations. SEs should help with use case discovery and POV creation. |
| Agentic Maturity Model | A Salesforce framework with levels 0 to 4 that shows where an organization is today with AI agents and where it needs to go. |
| Level 2: Simple Orchestration, Single Domain | Autonomous agents handle end-to-end tasks within one domain without rep approval. Most initial Agentforce deployments land here. |
| Organizational readiness factors | Strategy, expertise and culture, security and guardrails, technology platform, and data foundation. |
| Agent-Ready | A qualification framework that extends MEDDIC for agentic deals. It stands for Agentic maturity, Governance and trust, Executive sponsorship, Need urgency, and Technical foundation. |
| Ambition | How fast a customer wants to move with AI, assessed by asking what success looks like in 12 months. |
| Service use case | The recommended starting point: automating routine, repetitive customer service inquiries, which have documented processes, fast ROI, and appeal to multiple buyers. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state the two opening questions: where are you today with AI, and where do you want to be in 12 months.
- [ ] I can name and describe the five maturity levels (0 to 4) and say which one most initial Agentforce deployments land on.
- [ ] I can place a customer on a level from what they say in the first 10 minutes.
- [ ] I can list the five readiness factors in the maturity model.
- [ ] I can explain how level and ambition together determine pace, for example level 1 with high ambition versus level 2 with low ambition.
- [ ] I can spell out Agent-Ready (A, G, E, N, T) and say what each letter assesses.
- [ ] I know that Agent-Ready extends MEDDIC and that I need answers to all five areas before building a POV.
- [ ] I can give three reasons service is the best entry point and the question that unlocks it.
- [ ] I know to involve SEs before building a use case or POV.
- [ ] I know the Slackbot prompt and what to do with its suggested first next step.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A head of customer service says, “We handle about 5,000 cases a month. Our team spends most of their time on password resets and order status questions. We’d love to free them up for complex issues.” Which stage best describes this customer?

- [ ] A. Stage 1: They’re experimenting with AI assistance.
- [x] **B. Stage 2: They’re ready to discuss options for autonomous agent deployment for the most basic use cases.** ✅
- [ ] C. Stage 3: They need enterprise agent orchestration.
- [ ] D. None: They don’t have a clear Agentforce use case.

**Answer:** B

> [!TIP]
>
> **Why:** The customer has high-volume, routine, single-domain work (password resets, order status) and wants staff freed for complex issues. That fits autonomous agents handling simple end-to-end tasks in one domain, which is where most initial Agentforce deployments land. Stage 1 is only assistive experimentation, Stage 3 needs multi-domain orchestration that the customer hasn't described, and the customer clearly does have a service use case.

### Question 2

Which Agent-Ready criterion addresses whether a customer has a CIO-level sponsor and budget allocated for AI initiatives?

- [ ] A. Agentic maturity
- [ ] B. Need urgency
- [ ] C. Technical foundation
- [x] **D. Executive sponsorship** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The E in Agent-Ready is Executive sponsorship: C-suite buy-in and budget allocated for AI. Agentic maturity covers data readiness, APIs, and existing automation. Need urgency covers compelling events. Technical foundation covers CRM readiness, integration, and change capacity.

### Question 3

According to the unit, why do most Agentforce discovery sessions stall?

- [ ] A. The customer isn't interested in AI.
- [x] **B. The conversation stays at the vision level and ends with no clear next step.** ✅
- [ ] C. The seller asks too many questions about the customer's current state.
- [ ] D. The customer already has level 4 multi-agent orchestration.

**Answer:** B

> [!TIP]
>
> **Why:** Sessions stall because the seller brings a platform story and the conversation stays at the vision level, not because the customer lacks interest. The fix is to start with where the customer is.

### Question 4

Which two questions should you ask before anything else in discovery?

- [ ] A. What is your budget, and who is the decision maker?
- [x] **B. Where are you today with AI, and where do you want to be in 12 months?** ✅
- [ ] C. How many agents do you want, and which cloud do you prefer?
- [ ] D. What is your CSAT score, and how many reps do you have?

**Answer:** B

> [!TIP]
>
> **Why:** These two questions place the customer on the maturity model, which tells you which use case fits and gives you the POV.

### Question 5

A CTO says, “We have agents in Sales and Finance, but they don’t talk to each other.” Which maturity level fits best?

- [ ] A. Level 0
- [ ] B. Level 1
- [x] **C. Level 3** ✅
- [ ] D. Level 2

**Answer:** C

> [!TIP]
>
> **Why:** The unit places this CTO at level 3, Complex Orchestration, Multiple Domain. Agents already work across domains, but they need cleaner coordination and data sharing. Level 0 is rules-based bots, level 1 is assistive agents, and level 2 is a single domain.

### Question 6

Which statements about Agent-Ready are true? (Select all that apply.)

- [x] **A. It extends the MEDDIC methodology for agentic deals.** ✅
- [x] **B. The G stands for Governance and trust.** ✅
- [ ] C. You must ask all five questions out loud in the first meeting.
- [x] **D. You should have answers to all five areas before building a POV.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Agent-Ready extends MEDDIC, and G is Governance and trust (AI policies, data privacy, compliance). You don't need to ask every question out loud, but you do need answers to all five before you spend time on a POV.

### Question 7

Why is service the recommended entry point for Agentforce discovery? (Select all that apply.)

- [x] **A. The process is documented, with known case volume, resolution rates, and escalation paths.** ✅
- [x] **B. The ROI is visible and fast, for example within 90 days.** ✅
- [x] **C. It resonates with multiple buyers, such as the COO, chief customer officer, and CFO.** ✅
- [ ] D. It is the only domain Agentforce supports.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit gives these three reasons. Agentforce is not limited to service, so the fourth option is false.

### Question 8

A level 2 customer shows low ambition. What does the unit say you need to do?

- [ ] A. Push straight to multi-agent orchestration.
- [x] **B. Provide proof of value before they expand.** ✅
- [ ] C. Drop the opportunity.
- [ ] D. Skip the Agent-Ready check.

**Answer:** B

> [!TIP]
>
> **Why:** A level 2 customer with low ambition needs proof of value before expanding. A level 1 customer with high ambition is the fast track to a 90-day autonomous deployment. Misreading ambition causes deals to stall at proposal.

### Question 9

Which discovery question does the unit say unlocks the service use case?

- [ ] A. How many agents do you plan to deploy?
- [x] **B. What percentage of your customer service inquiries are routine and repetitive?** ✅
- [ ] C. Do you have a CIO-level sponsor?
- [ ] D. Which data cloud features do you use?

**Answer:** B

> [!TIP]
>
> **Why:** Most customers answer with a number between 40% and 70%, and that number becomes the use case and the opening.

### Question 10

Which are the five organizational readiness factors in the Agentic Maturity Model?

- [x] **A. Strategy, expertise and culture, security and guardrails, technology platform, data foundation** ✅
- [ ] B. Budget, authority, need, timeline, competition
- [ ] C. Metrics, economic buyer, decision criteria, decision process, pain
- [ ] D. Data, API, automation, compliance, sponsor

**Answer:** A

> [!TIP]
>
> **Why:** Those five factors deepen discovery for customers ready for a governance and data readiness conversation. The second option is BANT-style and the third is MEDDIC-style, so neither matches the model.

### Question 11

What should you do with the Slackbot prompt before a customer meeting?

- [ ] A. Use it to send the POV to the customer.
- [x] **B. Use it to generate a pre-meeting checklist and note the proposed first next step.** ✅
- [ ] C. Use it to replace the Agent-Ready check.
- [ ] D. Use it to place the customer on level 4.

**Answer:** B

> [!TIP]
>
> **Why:** The prompt uses the ARH Module 3 discovery and assessment canvas to build a pre-meeting checklist. Its suggested first next step helps you arrive with a plan and leave with a use case.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | A, B, D |
| 7 | A, B, C |
| 8 | B |
| 9 | B |
| 10 | A |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Run a Discovery Session That Surfaces a Real Use Case](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view/run-a-discovery-session-that-surfaces-a-real-use-case)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Use Case Discovery and Point of View**](../README.md) · [⬅️ Previous **1️⃣ Turn Your Agentforce Sale into a Success**](../01-turn-your-agentforce-sale-into-a-success/README.md) · [↪️ Next **3️⃣ Build a POV That Lands with Any Buyer**](../03-build-a-pov-that-lands-with-any-buyer/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
