# Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows

> [!NOTE]
>
> Section 3 of 4 · Module [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials) · original page: [Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/analyze-industry-needs-to-determine-voice-use-cases-and-conversation-flows)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to turn customer needs into the right Agentforce Voice use case and conversation flow. It covers a Four-Step Translation Framework (map the process, identify the sweet spot with an Impact vs. Complexity Matrix, define user personas, set success metrics), industry mapping examples (Retail, Healthcare, Finance, Real Estate, Supply Chain), customer proof points (Sammons Financial, Engine, Canada Goose, Adecco, Florida Prepaid, Zing Health, Salesforce Customer Zero), how to demo with the Shared Agentforce Demo Environment (ADE), and the principle of starting simple with one clear problem before expanding.

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **2️⃣ Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio**](../02-preview-and-test-voice-agents-in-agentforce-builder-and-agen/README.md) · [↪️ Next **4️⃣ Unlock the Pro-Code Development Suite**](../04-unlock-the-pro-code-development-suite/README.md)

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

### 1. Learning objectives and mindset

- Apply a prioritization framework to identify the highest-value Agentforce Voice use case for a given customer.
- Map industry-specific pain points to Agentforce Voice capabilities and relevant customer proof points.
- To close enterprise deals, map the business process to the agent role instead of listing features. The goal is needs-based architecture, not feature matching.

### 2. The Four-Step Translation Framework

- Step 1, map the process: visualize the current workflow, find the bottlenecks, and find where humans waste time on low-value tasks.
- Step 2, identify the sweet spot with the Impact vs. Complexity Matrix. High impact/low complexity is where you start. These are quick wins such as FAQ agents or simple order lookups.
- High impact/high complexity use cases are planned for phase 2. They are multistep strategic initiatives such as lead qualification or complex loan processing.
- The skill accelerator: Salesforce provides 30+ preconfigured agentic skills and 60+ MCP tools out of the box. Developers can focus on behavior rather than infrastructure.
- Because of the skill accelerator, use cases once labeled complex can now be phase 1 quick wins using standard building blocks. Examples are telecom outage troubleshooting, retail returns, and prescription refills.
- Step 3, define user personas: determine who is calling. Novice users need guided, menu-driven flows. Expert users need direct commands and shortcuts.
- Step 4, set success metrics: translate business goals into KPIs such as case deflection rate, handle time reduction, and CSAT.

### 3. Industry-specific mapping examples

- Retail: the pain point is basic status checks and returns during peak surges. The role is The Always-On Associate. Key actions are order status lookup APIs and automated return initiation.
- Healthcare: the pain point is fragmented patient data wasting call center minutes. The role is The Care Coordinator. The key action is summarizing patient records from an EHR (like Epic) to reduce call handling time.
- Finance: the pain point is high volume of balance inquiries that need strict regulatory compliance. The role is The Compliance Officer. The key action is straight-through processing for balance checks grounded in real-time bank data.
- Real Estate: the pain point is zero engagement for leads calling after hours or on weekends. The role is The After-Hours Agent. Key actions are prequalifying buyers and scheduling tours autonomously.
- Supply Chain: the pain point is fragmented logistics data and siloed communication. The role is The Logistics Orchestrator. The key action is managing complex agentic implementations for grounding and inventory logic.

### 4. Customer proof points by segment

- Financial Services (Sammons Financial): agent 'Sam' autonomously handles about 20% of calls from 2M+ annual inbound calls, with $10M in savings.
- Travel and Hospitality (Engine): pilot to 75% of inbound traffic in 90 days, 100% CSAT in month 1, 71% deflection rate, live in 12 days. The unit also cites 30% autonomous inquiry resolution and a 10% reduction in service costs.
- Retail (Canada Goose): 15% call deflection, 13.9% reduction in wait times (down to 4.91 minutes), and 89% of routine work handled by Agentforce.
- HR/Recruiting (Adecco): 100K+ candidate prescreening conversations, 80% of candidates choose voice over chat, recruiters go from reaching about 10% of candidates to prescreening 100%, saving up to 15 minutes per interview, live in production in 3 weeks.
- Education/Government (Florida Prepaid): handles 75% of business-hours calls and 100% of after-hours cases for FAQ and policy answers. AI-handled calls average about 1.6 minutes versus 10.9 minutes for human-handled calls.
- Healthcare (Zing Health): 150,000+ member calls per month. AI agent Mia gives bilingual (EN/ES) support across 33 Medicare Advantage plans, with intelligent routing and seamless handoff.
- Salesforce Customer Zero: 100% of after-hours calls handled by Agentforce Voice, live since February 2026 (1-800-NO-SOFTWARE).

### 5. Demo by industry with the Shared ADE

- After mapping the industry to a use case, use the Shared Agentforce Demo Environment (ADE) to walk through a prebuilt scenario live.
- The ADE includes a utilities scenario that has resonated with utilities customers. Use it as a model for structuring industry-specific conversations.
- Register at agentforcesharedorgdemo.my.site.com/register and join the Slack channel #proj-service-channels-agentforce-shared-ade for demo scripts and scenario updates.
- Analyze the customer's needs and select the right conversation flow before the demo.
- Use the Internal Agentforce Voice FAQs to prepare for tough technical questions.

### 6. Strategic prioritization: start simple

- Not every problem needs an agent right now. A customer who wants AI to do everything is a red flag.
- Guide the customer to one clear problem, such as password resets or FAQs. This builds trust and validates metrics before expanding across the enterprise.
- You are selling a blueprint for future success, not just a bot. Use specific proof points, such as Engine's results, to resonate with the prospect's industry.
- The next topic is headless development, for engineering teams that want to build from a local environment instead of the low-code canvas.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Impact vs. Complexity Matrix | A prioritization tool that places use cases by business impact and implementation complexity. High impact/low complexity goes first. High impact/high complexity goes to phase 2. |
| Skill accelerator | Salesforce's 30+ preconfigured agentic skills and 60+ MCP tools out of the box. They lower complexity so that many use cases can become phase 1 quick wins. |
| Quick win | A high-impact, low-complexity use case, such as an FAQ agent or a simple order lookup. |
| User persona | A description of who is calling. Novices need guided, menu-driven flows. Experts need direct commands and shortcuts. |
| Case deflection rate | The share of contacts resolved by the agent without a human. It is a core KPI for voice agents. |
| Shared ADE | The Shared Agentforce Demo Environment, used to run prebuilt industry scenarios live, including a utilities scenario. |
| The Always-On Associate | The Agentforce Voice role for Retail: order status lookups and automated returns. |
| The Care Coordinator | The Agentforce Voice role for Healthcare: summarizing EHR patient records to cut call handling time. |
| The Compliance Officer | The Agentforce Voice role for Finance: straight-through balance checks grounded in real-time bank data. |
| The After-Hours Agent | The Agentforce Voice role for Real Estate: prequalifying buyers and scheduling tours. |
| The Logistics Orchestrator | The Agentforce Voice role for Supply Chain: managing complex agentic implementations for grounding and inventory logic. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the Four-Step Translation Framework steps.
- [ ] I can explain the Impact vs. Complexity Matrix and where quick wins versus phase 2 items go.
- [ ] I can explain how the skill accelerator (30+ skills, 60+ MCP tools) changes complexity.
- [ ] I can match novice and expert personas to flow styles.
- [ ] I can name the KPIs: case deflection, handle time reduction and CSAT.
- [ ] I can map Retail, Healthcare, Finance, Real Estate and Supply Chain to their roles and key actions.
- [ ] I can recall proof points for Sammons, Engine, Canada Goose, Adecco, Florida Prepaid, Zing Health and Customer Zero.
- [ ] I can describe how to prepare for and run a Shared ADE demo.
- [ ] I can explain why to start with one simple problem.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

You're meeting with a healthcare provider struggling with high call volumes for appointment scheduling and post-discharge follow-up. Which use case should you recommend as the highest-priority starting point?

- [ ] A. Post-discharge follow-up calls, because they involve clinical protocols and require complex integrations with EHR systems
- [ ] B. Live agent coaching during complex patient escalations, because it reduces average handle time across all call types
- [x] **C. Appointment scheduling automation, because it’s high-volume, repetitive, and low-complexity—delivering fast ROI with minimal integration risk** ✅
- [ ] D. Real-time insurance eligibility verification, because it resolves the most common reason patients call before an appointment

**Answer:** C

> [!TIP]
>
> **Why:** The framework says to start with high impact/low complexity quick wins. Appointment scheduling is high-volume, repetitive and low-complexity. Post-discharge follow-up involves clinical protocols and complex integrations, so it fits a later phase. The other options are not supported as the best starting point.

### Question 2

An insurance customer references Engine's Agentforce Voice deployment as a proof point they find compelling. Which outcome from Engine's rollout best illustrates the business value of Agentforce Voice at scale?

- [ ] A. Engine reduced average handle time by 30% across all inbound calls by deploying Agentforce Voice as a live agent coaching tool.
- [x] **B. Engine achieved 71% call deflection and 100% CSAT in month one, growing to handle 75% of all inbound traffic within 90 days.** ✅
- [ ] C. Engine used Agentforce Voice to replace their entire CCaaS stack with Agentforce Contact Center in an 11-week go-live.
- [ ] D. Engine saved $10M annually by automating Tier 1 support across 12 languages with Agentforce Voice.

**Answer:** B

> [!TIP]
>
> **Why:** Engine's documented results are 71% deflection, 100% CSAT in month 1, and 75% of inbound traffic in 90 days. The 30% figure is autonomous inquiry resolution, not a handle-time reduction from coaching. Engine went live in 12 days, not 11 weeks. The $10M savings belongs to Sammons Financial.

### Question 3

Which of the following are steps in the Four-Step Translation Framework? (Select all that apply.)

- [x] **A. Map the process** ✅
- [x] **B. Identify the sweet spot** ✅
- [x] **C. Define user personas** ✅
- [x] **D. Set success metrics** ✅
- [ ] E. Deploy to every channel at once

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The four steps are map the process, identify the sweet spot using the Impact vs. Complexity Matrix, define user personas, and set success metrics. Deploying everywhere at once contradicts the start-simple guidance.

### Question 4

Where should high impact/high complexity use cases, such as complex loan processing, normally be placed?

- [ ] A. Phase 1 as a quick win, always
- [x] **B. Phase 2** ✅
- [ ] C. Never pursued
- [ ] D. Only as a demo

**Answer:** B

> [!TIP]
>
> **Why:** High impact/high complexity use cases are multistep strategic initiatives planned for phase 2. The skill accelerator may move some of them into phase 1, but phase 2 is the default.

### Question 5

How does the skill accelerator change complexity analysis?

- [ ] A. It removes the need to define success metrics
- [x] **B. Its 30+ preconfigured agentic skills and 60+ MCP tools let some formerly complex use cases, like retail returns, become phase 1 quick wins** ✅
- [ ] C. It makes all use cases equally complex
- [ ] D. It replaces the need for user personas

**Answer:** B

> [!TIP]
>
> **Why:** Prebuilt skills and tools let developers focus on behavior rather than infrastructure. Use cases such as telecom outage troubleshooting, retail returns and prescription refills can now be phase 1 quick wins.

### Question 6

Which flow design best fits novice callers versus expert callers?

- [ ] A. Novices get direct commands and shortcuts. Experts get guided menus.
- [x] **B. Novices get guided, menu-driven flows. Experts get direct commands and shortcuts.** ✅
- [ ] C. Both always get the same flow.
- [ ] D. Both should be routed to a human.

**Answer:** B

> [!TIP]
>
> **Why:** Defining user personas means matching the flow to the caller. Novices need guidance and menus. Experts want direct commands and shortcuts.

### Question 7

A real estate customer loses leads who call after hours and on weekends. Which role and action map best?

- [ ] A. The Compliance Officer, straight-through balance checks
- [x] **B. The After-Hours Agent, prequalifying buyers and scheduling tours autonomously** ✅
- [ ] C. The Logistics Orchestrator, inventory logic
- [ ] D. The Care Coordinator, summarizing EHR records

**Answer:** B

> [!TIP]
>
> **Why:** Real Estate maps to The After-Hours Agent, which prequalifies buyers and schedules tours. The other roles belong to Finance, Supply Chain and Healthcare.

### Question 8

A prospect says they want AI to handle everything immediately. How should you respond?

- [ ] A. Agree, because broad scope shows ambition
- [x] **B. Treat it as a red flag and guide them to one clear problem, like password resets or FAQs, to build trust and validate metrics first** ✅
- [ ] C. Refuse to proceed
- [ ] D. Start with the most complex use case

**Answer:** B

> [!TIP]
>
> **Why:** The unit says not every problem needs an agent right now. Wanting AI to do everything is a red flag. Start with a single clear problem and expand after validating metrics.

### Question 9

Which proof point matches Adecco?

- [x] **A. 100K+ prescreening conversations, 80% of candidates choosing voice over chat, live in 3 weeks** ✅
- [ ] B. Handling 75% of business-hours calls and 100% of after-hours cases
- [ ] C. 150K+ member calls per month across 33 Medicare Advantage plans
- [ ] D. 15% call deflection and 4.91-minute wait times

**Answer:** A

> [!TIP]
>
> **Why:** Adecco is the HR/Recruiting example. The second option is Florida Prepaid, the third is Zing Health, and the fourth is Canada Goose.

### Question 10

Which steps help you prepare for a Shared ADE industry demo? (Select all that apply.)

- [x] **A. Register at the ADE registration site** ✅
- [x] **B. Join #proj-service-channels-agentforce-shared-ade for scripts and updates** ✅
- [x] **C. Select the right conversation flow based on the customer's needs before the demo** ✅
- [x] **D. Review the Internal Agentforce Voice FAQs for tough technical questions** ✅
- [ ] E. Skip preparation and improvise

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists registering, joining the Slack channel, analyzing needs and selecting the flow before the demo, and using the internal FAQs. Improvising is not recommended.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A, B, C, D |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/analyze-industry-needs-to-determine-voice-use-cases-and-conversation-flows)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **2️⃣ Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio**](../02-preview-and-test-voice-agents-in-agentforce-builder-and-agen/README.md) · [↪️ Next **4️⃣ Unlock the Pro-Code Development Suite**](../04-unlock-the-pro-code-development-suite/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
