# Build a POV That Lands with Any Buyer

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce Use Case Discovery and Point of View](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view) · original page: [Build a POV That Lands with Any Buyer](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view/build-a-pov-that-lands-with-any-buyer)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to turn a discovered Agentforce service use case into a point of view (POV) that fits each buyer. The same use case has to land differently with a CCO, COO, CIO, CFO and CEO. You structure the POV with the Why Change / Why Salesforce / Why Now framework. You translate the value proposition by persona. You then use Sales Agent and the Agentforce Discovery Prep Slackbot skill to generate a first draft, and you refine it with your discovery notes. The final check is whether the POV tells a different story depending on who reads it.

---
---

[↩️ Back to **Agentforce Use Case Discovery and Point of View**](../README.md) · [⬅️ Previous **2️⃣ Run a Discovery Session That Surfaces a Real Use Case**](../02-run-a-discovery-session-that-surfaces-a-real-use-case/README.md)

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

### 1. Learning objectives

- Articulate the Agentforce value proposition in language that resonates with C-suite executives.
- Structure a POV using the Why Change/Why Salesforce/Why Now framework.
- Use Sales Agent and the Agentforce Discovery Prep Slackbot skill to generate a first-draft POV before your next meeting.

### 2. One use case, three different conversations

- The same use case must land differently depending on who is in the room. A single generic story connects with one buyer and loses the others.
- A CCO cares about CSAT and resolution time. A COO cares about operational efficiency and cost per case. A CIO cares about platform consolidation and the cost of maintaining one more integration.
- The POV is not just a document. It shows each buyer that you understand their specific problem.
- Find a use case similar to the customer's need in the Data Cloud + Agentforce Guide canvas and in the public Agentforce Use Cases and 100+ Industry AI Use Cases pages, and refer to it when building the POV.

### 3. The three-part structure

- The framework comes from ARH Module 5: Discovery & POV. A strong Agentforce POV answers three questions in order.
- Why Change? covers the cost of the current state. Be specific: the number of support cases per month and what they cost per year. Give a number the COO can act on.
- Why Salesforce? covers why Agentforce is the right answer at this stage. Be specific about how many cases Agentforce could handle, based on examples from other customers, and calculate the savings.
- Why Now? covers urgency: competitive pressure, a growing service backlog, an opening budget cycle, or the fact that each quarter of waiting adds another quarter of avoidable cost.

### 4. Translate the value proposition by persona

- Use the persona table as pre-meeting prep, not as a script to read in the room. Estimate the concerns of the person you are meeting before you arrive.
- CCO: CSAT, NPS and first response time. Pitch: instant, personalized service 24/7, freeing the team for high-value interactions.
- COO: cost per transaction, throughput and process cycle time. Pitch: handle routine volume at scale without proportional headcount increases.
- CIO/Chief AI Officer: platform consolidation, integration cost and governance. Pitch: one trusted platform, with agents built on existing Salesforce data and the Einstein Trust Layer built in, not bolted on.
- CFO: ROI, payback period and cost reduction. Pitch: 40-60% operational cost reduction in the first 90 days for well-defined, high-volume use cases.
- CEO: revenue growth and competitive differentiation. Pitch: 24/7 customer engagement and new capacity without new headcount, which is how competitors are moving.
- The frames come from the Agent-Ready persona discovery questions in ARH Module 5. The best AEs internalize each persona's core concern rather than memorizing talk tracks.

### 5. Build the POV with Sales Agent

- Sales Agent generates a first-draft account POV in a single click.
- It pulls from CRM data, Data 360 (for example sales plays, competitive intel and industry POV) and external sources such as Demandbase, Crunchbase and Google News.
- The output includes customer challenges, value proposition by challenge, three discovery questions to validate, and three insights to lead with.
- Your job is to refine, not build from zero. Layer in your discovery notes and the persona frame.
- The UKI FY27 Fast Start: Build Your Industry Agentic POVs deck gives an industry-specific POV structure. Use it when the customer's vertical needs industry framing rather than a horizontal Service story.

### 6. Put Slackbot to work

- In Slackbot, paste the prompt and replace [account name] and [customer roles or titles] with your customer's details. It asks the Agentforce Discovery Prep skill to build a first-draft POV in the Why Change/Why Salesforce/Why Now structure and to suggest the persona angle for the people you are meeting.
- Before sending, ask: does this POV tell a different story depending on who reads it? If yes, it is ready. If it reads the same for the CIO and the COO, sharpen the persona framing.
- For the challenge, launch the Maximize Agentforce Adoption skill in Slackbot. The prompt uses the skill name, and you start it by pressing enter/return.
- Answer the 3 questions based on your current customer's situation, then review the action plan Slackbot writes. Ask it to improve or update the plan as needed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| POV (point of view) | A tailored narrative showing a buyer you understand their specific problem and how Agentforce addresses it. |
| Why Change | The part of the POV that quantifies the cost of the current state, such as monthly case volume and annual cost. |
| Why Salesforce | The part of the POV that explains why Agentforce is the right answer, with the number of cases it could handle based on other customers' examples and the calculated savings. |
| Why Now | The part of the POV that creates urgency, such as competitive pressure, backlog, budget cycle or the cost of waiting. |
| Sales Agent | A tool that generates a first-draft account POV in one click from CRM data, Data 360 and external sources. |
| Agentforce Discovery Prep skill | A Slackbot skill that builds a first-draft Why Change/Why Salesforce/Why Now POV and suggests persona angles. |
| Einstein Trust Layer | The built-in trust and governance layer for Salesforce agents, a key point for CIO and Chief AI Officer conversations. |
| Data 360 | A source Sales Agent uses for sales plays, competitive intel and industry POV. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Slackbot prompt for a first-draft POV

```text
Use the Agentforce Discovery Prep skill and build an Agentforce POV for [account name], using account context to generate a first-draft POV using the Why Change/Why Salesforce/Why Now structure, and suggest the right persona angle based on who I will be meeting with, which is [customer roles or titles].
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three POV parts in order and what each must contain.
- [ ] Match CCO, COO, CIO/Chief AI Officer, CFO and CEO to their core concerns and value messages.
- [ ] List the sources Sales Agent pulls from and the four things its output includes.
- [ ] Recall the Slackbot prompt, including the skill name and the two placeholders.
- [ ] State the final check: does the POV tell a different story depending on who reads it?
- [ ] Describe the Maximize Agentforce Adoption skill steps: launch, press enter, answer 3 questions, review and refine the action plan.
- [ ] Know when to use the industry POV deck.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A COO at a retail company says, “We have 12 service agents handling about 6,000 cases a month—mostly order tracking and returns. Hiring more isn’t in the budget, but we need to still deliver a great customer experience.” Which Why Change framing is most effective for this POV?

- [ ] A. Agentforce consolidates your AI tools onto one platform, which reduces technical debt.
- [x] **B. If 65% of those cases are routine, that’s 3,900 cases a month your team is handling that an agent could resolve, without the cost of additional headcount.** ✅
- [ ] C. Agentforce improves NPS by delivering faster resolution times across all channels.
- [ ] D. Salesforce agents are built on Einstein Trust Layer, which ensures data security and compliance.

**Answer:** B

> [!TIP]
>
> **Why:** Why Change must quantify the cost of the current state with a number the COO can act on. Option 2 uses the customer's case volume and ties it to headcount. The other options are CIO (consolidation, trust) or CCO (NPS) framing, and they are not specific to this COO's problem.

### Question 2

When using Sales Agent to generate an account POV, which of the following sources does it pull from to build the output?

- [ ] A. LinkedIn profiles and public news only
- [ ] B. CRM data, Chatter history, and deal notes from closed-won opportunities
- [x] **C. CRM data, Data 360 (sales plays, competitive intel, and industry POV), and external sources such as Demandbase and Crunchbase** ✅
- [ ] D. Trailhead content and product documentation

**Answer:** C

> [!TIP]
>
> **Why:** Sales Agent draws on CRM data, Data 360 and external sources such as Demandbase, Crunchbase and Google News. The other options are too narrow or name sources that the unit does not list.

### Question 3

What are the three parts of the POV structure, in order?

- [ ] A. Why Now, Why Change, Why Salesforce
- [x] **B. Why Change, Why Salesforce, Why Now** ✅
- [ ] C. Why Salesforce, Why Change, Why Now
- [ ] D. Why Change, Why Now, Why Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** A strong POV answers Why Change, then Why Salesforce, then Why Now, in that order.

### Question 4

Which persona's core concern is cost per transaction, throughput and process cycle time?

- [ ] A. CCO
- [x] **B. COO** ✅
- [ ] C. CIO
- [ ] D. CEO

**Answer:** B

> [!TIP]
>
> **Why:** The COO focuses on cost per transaction, throughput and cycle time. The CCO focuses on CSAT, NPS and first response time. The CIO focuses on consolidation and governance. The CEO focuses on growth and differentiation.

### Question 5

Which message best fits a CIO or Chief AI Officer?

- [ ] A. Deliver instant, personalized service 24/7.
- [x] **B. One trusted platform with agents built on your existing Salesforce data and Einstein Trust Layer built in, not bolted on.** ✅
- [ ] C. 40–60% operational cost reduction in the first 90 days.
- [ ] D. Handle routine volume at scale without proportional headcount increases.

**Answer:** B

> [!TIP]
>
> **Why:** CIOs care about platform consolidation, integration cost and governance, so the Trust Layer and existing-data message fits. The other options suit the CCO, CFO and COO.

### Question 6

Which of the following does the Sales Agent first-draft POV output include?

- [x] **A. Customer challenges** ✅
- [x] **B. Value proposition by challenge** ✅
- [x] **C. Three discovery questions to validate** ✅
- [x] **D. Three insights to lead with** ✅
- [ ] E. A signed contract

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The output includes challenges, value proposition by challenge, three discovery questions and three insights to lead with. It does not produce a contract.

### Question 7

What is the final check to run before sending a POV?

- [ ] A. Whether it is under one page
- [x] **B. Whether it tells a different story depending on who reads it** ✅
- [ ] C. Whether it includes every Agentforce feature
- [ ] D. Whether it uses the same talk track for all executives

**Answer:** B

> [!TIP]
>
> **Why:** If the POV reads the same for the CIO and the COO, the persona framing needs sharpening. A POV that differs by reader is ready.

### Question 8

Which are valid Why Now urgency drivers?

- [x] **A. Competitive pressure** ✅
- [x] **B. A growing service backlog** ✅
- [x] **C. An opening budget cycle** ✅
- [x] **D. Each quarter of waiting adds avoidable cost** ✅
- [ ] E. The customer's preferred font

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists competitive pressure, a growing backlog, an opening budget cycle and the avoidable cost of each quarter of delay as urgency drivers.

### Question 9

How should you use the persona table?

- [ ] A. Read it as a script in the meeting
- [x] **B. As pre-meeting prep: internalize each persona's core concern and let the conversation find the words** ✅
- [ ] C. Send it to the customer unchanged
- [ ] D. Use it only for CFO meetings

**Answer:** B

> [!TIP]
>
> **Why:** The table is for preparation. The best AEs internalize core concerns instead of memorizing talk tracks.

### Question 10

When should you use the UKI FY27 Fast Start: Build Your Industry Agentic POVs deck?

- [x] **A. When the customer's vertical needs industry-specific framing rather than a horizontal Service story** ✅
- [ ] B. Only when the buyer is a CFO
- [ ] C. To replace the Why Change/Why Salesforce/Why Now structure
- [ ] D. To configure Slackbot

**Answer:** A

> [!TIP]
>
> **Why:** The deck adds an industry-specific POV structure for verticals that need it. It supplements the framework and does not replace it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B, C, D |
| 7 | B |
| 8 | A, B, C, D |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a POV That Lands with Any Buyer](https://trailhead.salesforce.com/content/employee/modules/agentforce-use-case-discovery-and-point-of-view/build-a-pov-that-lands-with-any-buyer)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Use Case Discovery and Point of View**](../README.md) · [⬅️ Previous **2️⃣ Run a Discovery Session That Surfaces a Real Use Case**](../02-run-a-discovery-session-that-surfaces-a-real-use-case/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
