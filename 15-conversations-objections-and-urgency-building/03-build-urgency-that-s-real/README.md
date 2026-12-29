# Build Urgency That's Real

> [!NOTE]
>
> Section 3 of 3 · Module [Conversations, Objections, and Urgency Building](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency) · original page: [Build Urgency That's Real](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency/build-urgency-thats-real)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you to tell real urgency from sales pressure and to build urgency that comes from the customer's own situation. Manufactured urgency, such as "this deal needs to close this quarter", creates resistance. Real urgency links the customer's context to the cost of delay: what they lose each month they wait, what competitors are doing, and which internal event makes now the right time. It covers three types of compelling event that work for Agentforce deals: adoption metrics, third-party analyst data (451 Research) and customer proof points by industry and segment. It also gives a pre-call routing guide that matches the urgency lever to the buyer persona. Finally, it shows how to use Slackbot skills, including the Agentforce Objections and Urgency Coach skill, to build the narrative for a stalled deal. The unit takes about 5 minutes.

---
---

[↩️ Back to **Conversations, Objections, and Urgency Building**](../README.md) · [⬅️ Previous **2️⃣ Respond Effectively to COMMIT Phase Objections**](../02-respond-effectively-to-commit-phase-objections/README.md)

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

- Distinguish manufactured urgency (pressure), compelling events (real urgency), and why only one of them works.
- Apply the right urgency lever for each buyer persona, using real use case metrics, third-party analyst data and externally approved customer proof points.
- Use the Agentforce Objections and Urgency Coach skill to identify the most relevant compelling event for a specific stalled deal.

### 2. Urgency versus pressure

- Manufactured urgency (for example, 'this deal needs to close this quarter') is not a compelling event for the customer. They hear sales pressure, not business logic, so it creates resistance.
- Real urgency connects the customer's specific situation to the cost of delay: what they lose every month they wait, what competitors are doing, and what critical internal event makes this the right moment.
- Real urgency doesn't come from you. It comes from the customer's own context, reflected back clearly.
- Your job is to surface that context and put the right proof point next to it.
- Three types of compelling event work consistently for Agentforce deals: adoption metrics, third-party analyst data, and customer proof points.

### 3. Type 1: Adoption metrics

- This is the most credible urgency because it shows competitive differentiation is already in motion.
- Find a use case similar to the customer's need in the Data Cloud + Agentforce Guide canvas, or in the public Agentforce Use Cases and 100+ Industry AI Use Cases, and use it when building the point of view (POV).
- Example from Salesforce's own use: Sales Agent Account POV adoption hit 55% in Q1 FY27, up from Q4 FY26. That is across 20,000+ sellers in a single quarter, so it is broad deployment at scale, not a pilot or controlled test.
- Telling this story means you are not asking the customer to risk something unproven. You are pointing at something already working in the field.
- Urgency frame: competitors are starting to run agents across their sales motion, and sellers who adopted in Q1 FY27 are having different conversations today than those who didn't. That gap compounds.
- The Slackbot prompt names the stalled deal account, the buyer (CEO, CFO, COO or VP of Sales) and the Agentforce Objections and Urgency Coach skill, and asks for a real customer use case.

### 4. Type 2: Third-party analyst data (451 Research)

- Some buyers need validation from a source with no stake in the sale. The report is 451 Research: The Rise of Agentic Sales (March 2026).
- The report is for internal use only. Summarize key data points in your own words and do not share the document directly with customers.
- Proof point: AI agents reduce prospecting, follow-up and administrative time by roughly one-third of the sales day, enabling 30-40% reallocation to higher-value activities.
- Proof point: 50% of sales and sales operations respondents are 'very interested' in agentic AI for front-line sales, which signals that the customer's peers are already moving.
- Proof point: organizations that deploy agents across interconnected systems (not as isolated tools) see the greatest performance gains, so early movers with a full platform approach compound the advantage.
- Urgency frame: buyers expect this level of engagement, half of competitors' sales ops teams are planning to deploy it, and the question is whether you are early or late, not whether it becomes standard.
- The Slackbot prompt tells the skill not to refer to the research directly, because it can only be summarized and cannot be shared with customers.

### 5. Type 3: Customer proof points by industry and segment

- The Top Agentforce Customer Stories canvas offers externally approved, customer-ready proof points, browsable by industry, use case, segment and cloud. They can be said out loud in a customer meeting.
- Use the collection that matches where the customer's deal is, not just their industry.
- Urgency frame: 'Here's what [comparable company] accomplished in their first 90 days. This isn't a 12-month program story, it's a 90-day outcome. What would that outcome be worth to you?'
- The Slackbot prompt gives the account, industry, use case or pain point and buyer role. It asks for a proof point that creates urgency around acting now rather than next quarter, grounded in the Top Agentforce Customer Stories Canvas.

### 6. Match the compelling event to the buyer (routing guide)

- CEO / Board: competitive differentiation gap; analyst data on market movement.
- CFO: cost of delay in hours and operational spend; ROI within 90 days.
- COO: case volume that an agent could already be handling right now.
- CIO / Chief AI Officer: integration window; governance advantage of acting on a mature platform.
- VP of Sales / Revenue: seller time reallocation; real customer adoption rates as a benchmark.
- Slackbot routing prompt: state that the deal stalled after the proposal, give the buyer role, and ask for the most credible compelling event and the recommended next step, using the Agentforce Objections and Urgency Coach skill.

### 7. Put Slackbot to work

- Launch the Maximize Agentforce Adoption skill from within Slackbot.
- The prompt contains only the skill name, so press enter/return to start it.
- Answer the 3 questions based on your current customer's situation.
- Review the action plan Slackbot writes, and ask it to improve or update it as needed.
- The unit ends with a Challenge worth +100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Manufactured urgency | Seller-driven pressure, such as 'this needs to close this quarter', that isn't tied to the customer's business and creates resistance. |
| Real urgency / compelling event | A reason to act now drawn from the customer's own context: cost of delay, competitor movement or a critical internal event. |
| Adoption metrics | Type 1 compelling event: evidence of real-world use at scale, such as Sales Agent Account POV adoption of 55% across 20,000+ sellers in Q1 FY27. |
| 451 Research: The Rise of Agentic Sales (March 2026) | Type 2 source: internal-use-only third-party analyst report. Summarize it in your own words and never share the document with customers. |
| Top Agentforce Customer Stories canvas | Type 3 source: externally approved, customer-ready proof points browsable by industry, use case, segment and cloud. |
| Agentforce Objections and Urgency Coach skill | A Slackbot skill that helps identify the most relevant compelling event and next step for a stalled deal. |
| Maximize Agentforce Adoption skill | A Slackbot skill that asks 3 questions about your customer's situation and writes an action plan. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why 'close this quarter' pressure creates resistance while real urgency reflects the customer's cost of delay.
- [ ] I can name the three types of compelling event: adoption metrics, third-party analyst data, customer proof points.
- [ ] I can recall the Sales Agent Account POV example: 55% adoption in Q1 FY27 across 20,000+ sellers.
- [ ] I can state the three 451 Research proof points and I know the report is internal-only and must be summarized in my own words.
- [ ] I know the Top Agentforce Customer Stories canvas holds externally approved proof points and that I should match the collection to where the deal is.
- [ ] I can match CEO/Board, CFO, COO, CIO/Chief AI Officer and VP of Sales to their urgency levers.
- [ ] I can describe the steps to run the Maximize Agentforce Adoption skill and use the Agentforce Objections and Urgency Coach skill in Slackbot.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the key difference between "manufactured urgency" and "real urgency" in the COMMIT phase?

- [ ] A. Manufactured urgency is based on quarter-end deadlines, while real urgency is based on annual budget cycles.
- [ ] B. Real urgency uses generic industry benchmarks, while manufactured urgency uses specific customer data.
- [ ] C. Manufactured urgency is about what the competitor is doing, while real urgency comes from the seller's sales target.
- [x] **D. Real urgency reflects the customer's specific cost of delay or a critical internal event, while manufactured urgency creates resistance.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Real urgency comes from the customer's own context (cost of delay, competitors, a critical internal event). Manufactured urgency, like a quarter-end close, is heard as sales pressure and creates resistance. The other options reverse or distort these ideas.

### Question 2

According to the pre-call routing guide, which urgency lever is most effective when engaging with a Chief Financial Officer (CFO)?

- [ ] A. Competitive differentiation gap and analyst data on market movement.
- [ ] B. Seller time reallocation and adoption rate as a benchmark.
- [ ] C. Integration window and governance advantage of acting on a mature platform.
- [x] **D. Cost of delay in hours and operational spend; ROI within 90 days.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The CFO responds to cost of delay in hours and operational spend and to ROI within 90 days. The first option is for the CEO/Board, the second for the VP of Sales, and the third for the CIO/Chief AI Officer.

### Question 3

Which urgency lever does the routing guide recommend for a COO?

- [x] **A. Case volume that an agent could already be handling right now** ✅
- [ ] B. Competitive differentiation gap
- [ ] C. Integration window and governance
- [ ] D. Seller time reallocation

**Answer:** A

> [!TIP]
>
> **Why:** The COO is matched with case volume an agent could already be handling. The other levers belong to the CEO/Board, CIO/Chief AI Officer and VP of Sales.

### Question 4

Why is the Sales Agent Account POV adoption example credible for building urgency?

- [ ] A. It was a small controlled pilot with hand-picked users.
- [x] **B. It reached 55% adoption across 20,000+ sellers in a single quarter, which shows broad deployment at scale.** ✅
- [ ] C. It is third-party analyst data from 451 Research.
- [ ] D. It guarantees a 90-day ROI for every customer.

**Answer:** B

> [!TIP]
>
> **Why:** The point is that this is not a pilot or controlled test. It is a real, at-scale deployment, so the customer isn't asked to risk something unproven.

### Question 5

How should you use the 451 Research: The Rise of Agentic Sales (March 2026) report in customer conversations?

- [ ] A. Send the PDF to the customer after the meeting.
- [ ] B. Quote it and share the document in the proposal.
- [x] **C. Summarize the key data points in your own words and do not share the document.** ✅
- [ ] D. Avoid it, because third-party data doesn't help create urgency.

**Answer:** C

> [!TIP]
>
> **Why:** The report is for internal use only, so you may use its data points in your own words but must not share the document directly.

### Question 6

Which of the following are key proof points from the 451 Research report as described in this unit? Select all that apply.

- [x] **A. AI agents reduce prospecting, follow-up and admin time by about one-third of the sales day, enabling 30–40% reallocation to higher-value work.** ✅
- [x] **B. 50% of sales and sales ops respondents are 'very interested' in agentic AI for front-line sales.** ✅
- [x] **C. Agents deployed across interconnected systems see the greatest performance gains.** ✅
- [ ] D. Agentforce deals always close within one quarter.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the report's proof points. The last is not from the source and would also be manufactured pressure.

### Question 7

Which source gives externally approved, customer-ready proof points that you can say out loud in a customer meeting?

- [ ] A. The 451 Research report
- [x] **B. The Top Agentforce Customer Stories canvas** ✅
- [ ] C. Internal adoption dashboards only
- [ ] D. The Maximize Agentforce Adoption skill's action plan

**Answer:** B

> [!TIP]
>
> **Why:** The Top Agentforce Customer Stories canvas is browsable by industry, use case, segment and cloud, and its stories are externally approved.

### Question 8

When using the Top Agentforce Customer Stories canvas, which collection should you pick?

- [ ] A. Only the one matching the customer's industry
- [x] **B. The one that matches where the customer's deal is, not just their industry** ✅
- [ ] C. Always the largest customer story
- [ ] D. Any story, since all are equally relevant

**Answer:** B

> [!TIP]
>
> **Why:** The guidance is to match the collection to where the deal is (use case, segment and so on), not only to the industry.

### Question 9

A deal has stalled after the proposal and the buyer is a CIO. What is the best way to find a credible compelling event and next step?

- [ ] A. Tell the CIO the pricing expires at quarter end.
- [x] **B. Use the Agentforce Objections and Urgency Coach skill in Slackbot, stating the account, the stall point and the buyer role.** ✅
- [ ] C. Share the 451 Research report with the CIO.
- [ ] D. Wait until the next quarter and re-engage.

**Answer:** B

> [!TIP]
>
> **Why:** The unit's routing prompt asks the Urgency Coach skill for the most credible compelling event and recommended next step. For a CIO, the integration window and governance advantage are the levers. Quarter-end pressure creates resistance, and the report can't be shared.

### Question 10

Which steps are part of running the Maximize Agentforce Adoption skill in Slackbot? Select all that apply.

- [x] **A. Launch the skill from within Slackbot and press enter/return on the prefilled skill-name prompt.** ✅
- [x] **B. Answer 3 questions about your current customer's situation.** ✅
- [x] **C. Review the action plan and ask Slackbot to improve or update it.** ✅
- [ ] D. Provide a signed contract before the skill will run.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The skill starts from a prompt containing just its name, asks 3 questions and writes an action plan you can refine. No contract is required.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A, B, C |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build Urgency That's Real](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency/build-urgency-thats-real)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Conversations, Objections, and Urgency Building**](../README.md) · [⬅️ Previous **2️⃣ Respond Effectively to COMMIT Phase Objections**](../02-respond-effectively-to-commit-phase-objections/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
