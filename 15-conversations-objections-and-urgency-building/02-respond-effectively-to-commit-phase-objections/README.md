# Respond Effectively to COMMIT Phase Objections

> [!NOTE]
>
> Section 2 of 3 · Module [Conversations, Objections, and Urgency Building](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency) · original page: [Respond Effectively to COMMIT Phase Objections](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency/respond-effectively-to-commit-phase-objections)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to respond to the four objections that most often stall Agentforce deals in the COMMIT phase: AI trust and data security, ROI and business case, implementation complexity, and change management and user adoption. For each one, you give a specific, grounded answer instead of a generic reassurance. You back it with the right kind of proof point (architectural, data-backed, or story-based). You then finish with a deal-advancing question that moves the customer toward a decision. The unit also gives you a Slackbot prompt for each objection. These prompts use the Agentforce Objections and Urgency Coach skill. The previous unit covered reframing objections as requests for confidence.

---
---

[↩️ Back to **Conversations, Objections, and Urgency Building**](../README.md) · [⬅️ Previous **1️⃣ Turn Objections Into Commitments**](../01-turn-objections-into-commitments/README.md) · [↪️ Next **3️⃣ Build Urgency That's Real**](../03-build-urgency-that-s-real/README.md)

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

### 1. Learning objectives and approach

- Respond to each of the four COMMIT-phase objections with a specific, grounded answer, not a generic reassurance.
- Match the proof point to the objection type: architectural, data-backed, or story-based.
- Always ask a deal-advancing question after your response to move the customer toward a decision.
- Objections are requests for confidence, not rejections (the reframe from the previous unit).

### 2. Objection 1: AI Trust and Data Security

- What you'll hear: 'We're not sure we're comfortable with our data going to an LLM', 'We need to understand how our data is protected', 'Our legal team has concerns about AI governance'.
- Why it appears: buyers have read headlines about organizations exposing sensitive data through poorly governed AI tools, so the question is legitimate.
- Response (architectural proof): Agentforce operates on Salesforce's Trust Layer, with zero data retention with third-party LLMs, prompt injection detection, and comprehensive data masking. The agent operates within the same permissions model your admins already control.
- Advancing question: 'What specific governance requirements or compliance standards are most important for your organization when evaluating AI solutions?' This moves a general fear to a specific requirement you can address.
- Typical buyers: CIO, Legal, CISO.

### 3. Objection 2: ROI and Business Case

- What you'll hear: 'We need to see a stronger business case before we can get executive approval', 'Can you show me the ROI?', 'We've heard the AI productivity story before and it didn't pan out'.
- Why it appears: finance and procurement are asking harder questions about AI spend, and buyers must defend the investment internally. 'AI productivity' is hard to sell without tying it to specific workflow changes.
- Response (data-backed proof): don't argue the generic ROI story. Use third-party numbers from the 451 Research: The Rise of Agentic Sales (March 2026) report. AI agents reduce time spent on prospecting, follow-up and admin by roughly one-third of the sales day, so sellers can redirect about 30-40% of their time to higher-value, revenue-generating activities. 50% of sales operations leaders say they are 'very interested' in agentic capabilities for inbound engagement, objection handling and meeting scheduling.
- The 451 Research report is marked internal use only.
- For deal-specific ROI, use Sales Agent to generate the Account POV and build the business case with the customer's specific volume and use case, not generic benchmarks.
- Advancing question: 'What would a successful business case for your CFO need to include, specifically which metrics and time horizon?'

### 4. Objection 3: Implementation Complexity

- What you'll hear: 'This looks like a big implementation project we don't have the bandwidth for', 'Our IT team is already stretched', 'We tried a big AI project before and it didn't go well'.
- Why it appears: buyers have been burned by scope creep, and enterprise software has taught them to expect complexity. 'AI projects' carry associations with 12-month programs that didn't deliver.
- Response: reframe around the starting point, not the full roadmap. Agentforce in Slack deploys in about 5 minutes once the agent is built in Salesforce. Pre-built templates for FAQ agents or employee help agents can be live in about 45 minutes. The first agent needs a clean, scoped use case and the right permissions, not a multi-quarter program.
- Story-based proof: Andres Rodriguez (AE) used Sales Agent POV, a product playbook and an account channel in Slackbot to build a complete sales play. He progressed deals faster with better objection prep.
- Advancing question: 'If we could get one high-value use case live in 30 days with no disruption to your current infrastructure, what would that use case be?'

### 5. Objection 4: Change Management and User Adoption

- What you'll hear: 'Our team won't adopt another tool', 'We've had tool fatigue before', 'Getting people to actually use this is the hard part'.
- Why it appears: buyers are right about this one. Tool adoption is the number one reason AI projects fail post-deployment, so address it directly and don't minimize it.
- Response: Agentforce in Slack is not a new tool. It enhances the tool they already use every day, with no new login, no new interface and no training program required. If a user can send a Slack message, they can use Agentforce.
- Adoption pathway: existing behavior, then slightly enhanced behavior, then a high-value outcome without workflow disruption.
- Advancing question: 'What are the two or three tasks your team does every day in Slack that, if they could be handled automatically, would save the most time?'
- Typical buyers: COO, VP of Sales, Head of Enablement.

### 6. Slackbot prompts

- Each objection has a Slackbot prompt template with placeholders such as [industry], [account name], [stage] and buyer role.
- Each prompt ends by telling Slackbot to use the Agentforce Objections and Urgency Coach skill.
- Trust prompt asks for the strongest response and the question that moves it forward. ROI prompt asks for a business case response with proof points and an industry customer story. Implementation prompt asks for a fast-start reframe and a proposed 30-day first use case. Adoption prompt asks for a relevant customer proof point for the change management case.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| COMMIT phase | The stage of the sales conversation where buyers raise objections that stall a decision on Agentforce. |
| Trust Layer | Salesforce's architecture underlying Agentforce, with zero data retention with third-party LLMs, prompt injection detection and data masking. |
| Zero data retention | Third-party LLM providers do not retain the customer's data sent to them through the Trust Layer. |
| Data masking | Part of the Trust Layer that protects sensitive data before it is sent to an LLM. |
| Prompt injection detection | A Trust Layer protection that detects attempts to manipulate the AI through malicious prompts. |
| Account POV | A point of view on the account generated by Sales Agent, used to build a customer-specific business case. |
| Deal-advancing question | A question asked after your response that turns a concern into a specific requirement or next step toward a decision. |
| Agentforce Objections and Urgency Coach skill | The skill that the Slackbot prompts invoke to produce responses to objections. |
| 451 Research report | The Rise of Agentic Sales (March 2026), a third-party, non-Salesforce source for ROI proof points, marked internal use only. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the four COMMIT-phase objections.
- [ ] Recall the three Trust Layer elements plus the permissions model.
- [ ] Quote the 451 Research stats: about one-third of the sales day saved, 30-40% redirected, and 50% of sales ops leaders very interested.
- [ ] Remember the deployment timings: about 5 minutes for Agentforce in Slack once the agent is built, and about 45 minutes for pre-built FAQ or employee help agent templates.
- [ ] State the adoption message: no new login, interface or training, because it works inside Slack.
- [ ] Recall the advancing question for each objection.
- [ ] Match each objection to its proof type: architectural, data-backed, or story-based.
- [ ] Know that each Slackbot prompt invokes the Agentforce Objections and Urgency Coach skill.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When a customer raises an AI Trust and Data Security objection, which statement best represents the specific, grounded response recommended for Agentforce?

- [ ] A. The platform guarantees full end-to-end transparency for all data sent to every third-party LLM.
- [ ] B. Data is processed locally within the Salesforce instance, eliminating the need for a Trust Layer.
- [x] **C. Agentforce operates on Salesforce's Trust Layer, utilizing Zero Data Retention with third-party LLMs and respecting existing permissions.** ✅
- [ ] D. The best approach is to immediately ask about their specific governance requirements and compliance standards.

**Answer:** C

> [!TIP]
>
> **Why:** The recommended response is architectural: the Trust Layer, zero data retention with third-party LLMs, prompt injection detection, data masking and the existing permissions model. The first option overpromises. The second is false because the Trust Layer is central. The fourth is the follow-up question, which comes after the response, not instead of it.

### Question 2

Which data-backed proof point from the 451 Research report is recommended to address the ROI and Business Case objection?

- [ ] A. All sales operations leaders are "very interested" in agentic capabilities for inbound engagement.
- [x] **B. AI agents enable sellers to redirect approximately 30–40% of their time toward higher-value, revenue-generating activities.** ✅
- [ ] C. Salesforce's internal Sales Agent adoption rate reached 55% in Q1 FY27 across 20K+ sellers.
- [ ] D. Customers achieve full Agentforce deployment and enablement within one fiscal quarter.

**Answer:** B

> [!TIP]
>
> **Why:** The report says agents let sellers redirect about 30-40% of their time to higher-value work. Only 50% of sales ops leaders (not all) are very interested. The other two options are not in the source.

### Question 3

Which question is recommended to advance the deal after an ROI objection?

- [x] **A. What would a successful business case for your CFO need to include, specifically which metrics and time horizon?** ✅
- [ ] B. Which LLM vendors are you worried about?
- [ ] C. Can you get your whole team trained this quarter?
- [ ] D. Would you like a discount?

**Answer:** A

> [!TIP]
>
> **Why:** The ROI advancing question focuses on what the CFO needs, in terms of metrics and time horizon, so the business case can be tailored.

### Question 4

Which are elements of the Trust Layer response to a data security objection? (Select all that apply.)

- [x] **A. Zero data retention with third-party LLMs** ✅
- [x] **B. Prompt injection detection** ✅
- [x] **C. Comprehensive data masking** ✅
- [ ] D. A new separate permissions model for agents

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The agent operates within the same permissions model admins already control, so a new separate model is incorrect.

### Question 5

How should you handle an Implementation Complexity objection?

- [ ] A. Present the full multi-quarter roadmap to show thoroughness.
- [x] **B. Reframe around the starting point: a clean, scoped first use case that can go live quickly.** ✅
- [ ] C. Argue that implementation concerns are unfounded.
- [ ] D. Defer the topic until after contract signature.

**Answer:** B

> [!TIP]
>
> **Why:** The guidance is to reframe around the starting point, not the full roadmap. Agentforce in Slack deploys in about 5 minutes once the agent is built, and pre-built templates can be live in about 45 minutes.

### Question 6

Approximately how long can pre-built templates for FAQ agents or employee help agents take to go live?

- [ ] A. 5 minutes
- [x] **B. 45 minutes** ✅
- [ ] C. 12 months
- [ ] D. One fiscal quarter

**Answer:** B

> [!TIP]
>
> **Why:** Pre-built templates can be live in about 45 minutes. Five minutes is the deployment time of Agentforce in Slack once the agent is built. 12 months is the fear buyers associate with AI projects.

### Question 7

Why is the Change Management and User Adoption objection treated differently from the others?

- [ ] A. It is never a real concern.
- [x] **B. Buyers are right: adoption is the number one reason AI projects fail post-deployment, so address it directly without minimizing.** ✅
- [ ] C. It only comes from IT teams.
- [ ] D. It can only be answered with ROI statistics.

**Answer:** B

> [!TIP]
>
> **Why:** The source says the concern is legitimate and must be addressed directly. The response is that Agentforce in Slack enhances a tool users already use, with no new login, interface or training.

### Question 8

Which story-based proof point is used for the Implementation Complexity objection?

- [x] **A. Andres Rodriguez (AE) used Sales Agent POV, a product playbook and an account channel in Slackbot to build a complete sales play.** ✅
- [ ] B. A CISO audited the Trust Layer.
- [ ] C. A CFO approved a budget in one day.
- [ ] D. A customer replaced Salesforce with another tool.

**Answer:** A

> [!TIP]
>
> **Why:** Andres Rodriguez's story shows a seller adopting a new way of working and moving faster, which is not a heavy implementation project.

### Question 9

Which question best advances the deal for the adoption objection?

- [x] **A. What are the two or three tasks your team does every day in Slack that, if they could be handled automatically, would save the most time?** ✅
- [ ] B. What is your IT headcount?
- [ ] C. Which compliance standards matter most?
- [ ] D. Can you commit to a 12-month rollout?

**Answer:** A

> [!TIP]
>
> **Why:** It ties Agentforce to existing Slack behavior and identifies a high-value use case. The compliance question belongs to the trust objection.

### Question 10

What should you do for deal-specific ROI beyond third-party benchmarks?

- [x] **A. Use Sales Agent to generate the Account POV and build the business case with the customer's specific volume and use case.** ✅
- [ ] B. Use only generic industry benchmarks.
- [ ] C. Wait for the customer to build their own case.
- [ ] D. Offer free licenses.

**Answer:** A

> [!TIP]
>
> **Why:** The source says to ground ROI in specifics, not generic benchmarks, using Sales Agent for the Account POV.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Respond Effectively to COMMIT Phase Objections](https://trailhead.salesforce.com/content/employee/modules/conversations-objections-and-building-urgency/respond-effectively-to-commit-phase-objections)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Conversations, Objections, and Urgency Building**](../README.md) · [⬅️ Previous **1️⃣ Turn Objections Into Commitments**](../01-turn-objections-into-commitments/README.md) · [↪️ Next **3️⃣ Build Urgency That's Real**](../03-build-urgency-that-s-real/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
