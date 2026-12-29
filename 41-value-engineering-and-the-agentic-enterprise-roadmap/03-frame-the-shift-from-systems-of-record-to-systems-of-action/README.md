# Frame the Shift from Systems of Record to Systems of Action

> [!NOTE]
>
> Section 3 of 3 · Module [Value Engineering and the Agentic Enterprise Roadmap](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap) · original page: [Frame the Shift from Systems of Record to Systems of Action](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/frame-the-shift-from-systems-of-record-to-systems-of-action)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the shift from systems of record (SoR), which passively store data and wait for humans to act, to systems of action (SoA), where Agentforce 360 reasons over unified Data 360 data and executes workflows autonomously. It covers a global insurer example, the three-stage AI maturity curve (Assisted, Augmented, Autonomous), a six-step narrative for presenting the shift to a CEO or board, and responses to five common executive objections. It takes about 10 minutes and sets up the next unit, where you build an agent in a sandbox, calculate customer consumed revenue (CCR) and hand off to implementation teams.

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [⬅️ Previous **2️⃣ Use Complex Solution Blueprints for Global Industries**](../02-use-complex-solution-blueprints-for-global-industries/README.md)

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

- Distinguish the architectural requirements of a system of record (SoR) from those of a system of action (SoA).
- Explain how the Agentforce Reasoning Engine turns passive metadata into autonomous execution.
- Identify the technical triggers that move an enterprise toward an agentic model.

### 2. Systems of record vs. systems of action

- System of record (the old world): stores, organizes and occasionally retrieves data. It is passive. A human must log in, find the data, interpret it and act, so humans are the bottleneck.
- SoR example: a warehouse manager checks stock levels in an ERP, sees a shortage and manually creates a purchase order.
- System of action (the new world): proactively monitors data, makes decisions and executes workflows. Software works for you.
- SoA example: an Agentforce 360 agent monitors inventory in Data 360 in real time. When stock drops below a threshold, it creates a purchase order and notifies the manager automatically.
- The Agentic Enterprise combines a unified data foundation in Data 360 with an autonomous reasoning engine (Agentforce 360).

### 3. Real-world pattern: global insurer claims

- Before: 2 million claims a year, each taking 14 days and eight human touchpoints (fraud checks to payout approvals). This meant high labor costs and low customer satisfaction.
- After: an Agentforce 360 agent handles straightforward claims autonomously.
- The agent queries Data 360 for policy details and coverage limits, then runs a fraud detection check using a custom action.
- If the claim is clear, the agent pays out in seconds. If fraud risk is high, it escalates to a human investigator with a full reasoning trace.
- Result: processing time fell from 14 days to 24 hours, saving $30 million per year.

### 4. AI maturity curve

- Stage 1, Assisted: AI helps humans find data faster. Strategy: ground agents in Knowledge and CRM records for Q&A support.
- Stage 2, Augmented: AI suggests the next best action for human approval. Strategy: use Prompt Builder to generate summaries and draft responses.
- Stage 3, Autonomous: AI reasons through goals and executes workflows. Strategy: combine Agentforce 360, Data 360 and MuleSoft for end-to-end processing.

### 5. Six-step Systems of Action narrative

- Step 1, Audit current systems of record: describe the current reality. Data is plentiful but passive, and humans bottleneck every decision. Get stakeholder agreement on the problem.
- Step 2, Identify manual handoff points: ask where work waits for a person (for example, how long a high-priority case waits to be seen, or how long before a manager notices low inventory). Quantify the cost in wasted hours and lost opportunities.
- Step 3, Paint a vision of autonomous action: the CRM schedules meetings and drafts outreach, and the ERP negotiates with suppliers and optimizes stock. Frame agents as digital teammates who work 24/7 and scale infinitely.
- Step 4, Quantify the impact: efficiency (for example, agents handle 80% of routine interactions so humans focus on complex escalations), speed (a 10-minute human wait versus a 2-second agent response) and cost (lower labor costs plus revenue uplift from better customer satisfaction).
- Step 5, Show the roadmap: a phased plan with ROI in year 1 from a single-department pilot, then full multi-cloud orchestration across the enterprise in years 2 and 3.
- Step 6, Position the CEO as a visionary: present the shift as a competitive necessity. Competitors still manage passive records while you lead in autonomous execution.

### 6. Handling CEO and board objections

- Will this eliminate jobs? Reply that people are redeployed to higher-value work. Human agents move from basic questions to complex escalations that need empathy, and early workforce augmentation brings a cost advantage.
- We tried automation before and it failed. Reply that traditional automation is brittle and breaks when things change. Agentforce 360 uses reasoning-based logic, reasons through a goal and adapts to new phrasing.
- Our competitors aren't doing this yet. Reply that first movers gain a significant operational advantage. By the time followers catch up, early adopters have optimized workflows and captured market share.
- Is this just another IT initiative? Reply that this is why you invested in Data 360. Data 360 is the nervous system (unified data) and Agentforce 360 is the brain. Together they turn data into autonomous action.
- We need to see a financial model first. Present the three-year Flex Credits ROI model. The real risk is the cost of not deploying. If a competitor gets a 5x productivity gain from agents, you face a long-term strategic disadvantage.

### 7. Agentforce Coworker note and what comes next

- Per the August 2026 note in the unit, Agentforce Coworker is auto-enabled for all customers with Agentforce for Sales/Service/Industries (A4X) or Agentforce 1 Edition. It delivers an AI coworker to every employee as a standard capability.
- Coworker is unmetered for AI usage, while Data 360 remains metered. The unit presents this as the most concrete example of the shift: agents are default capabilities in the employee workflow, not opt-in experiences.
- Next unit: build a functional agent in a sandbox, calculate customer consumed revenue (CCR) and hand off to implementation teams.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| System of record (SoR) | Enterprise software that stores, organizes and retrieves data passively. A human must find, interpret and act on the data. |
| System of action (SoA) | A system that proactively monitors data, makes decisions and executes workflows autonomously. |
| Agentic Enterprise | An organization that has moved from passive systems of record to systems of action, combining a unified data foundation with an autonomous reasoning engine. |
| Data 360 | The unified data foundation that Agentforce 360 reasons over. The unit calls it the nervous system. |
| Agentforce 360 | The autonomous reasoning layer that uses data to solve problems and execute workflows. The unit calls it the brain. |
| AI maturity curve | Three stages: Assisted, Augmented and Autonomous. |
| Prompt Builder | The tool used at the Augmented stage to generate summaries and draft responses. |
| MuleSoft | Combined with Agentforce 360 and Data 360 for end-to-end processing at the Autonomous stage. |
| Custom action | An action an agent runs, such as the insurer's fraud detection check. |
| Reasoning trace | The full explanation of an agent's reasoning, given to a human investigator when a case is escalated. |
| Flex Credits ROI model | The three-year financial model presented to executives who want to see numbers first. |
| Customer consumed revenue (CCR) | A metric the next unit teaches you to calculate. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can contrast an SoR (passive, human bottleneck) with an SoA (proactive, autonomous) using the inventory example.
- [ ] I can recount the insurer example: 14 days to 24 hours, $30M saved, fraud escalation with a reasoning trace.
- [ ] I can name the three maturity stages and the architectural strategy for each.
- [ ] I can list the six steps of the Systems of Action narrative.
- [ ] I can answer the five CEO and board objections.
- [ ] I know Data 360 is the nervous system and Agentforce 360 is the brain.
- [ ] I know the Agentforce Coworker note: auto-enabled for A4X and Agentforce 1 Edition customers, with AI usage unmetered while Data 360 stays metered.
- [ ] I know the next unit covers building a sandbox agent, calculating CCR and handoff.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the primary difference between a system of record and a system of action?

- [ ] A. A system of record is designed only for compliance and reporting, making it inherently more secure and much faster at data retrieval than a system of action.
- [x] **B. A system of record is passive and requires human intervention, while a system of action uses data to autonomously reason and execute tasks.** ✅
- [ ] C. A system of action is limited to generating summaries and drafting responses, while a system of record is responsible for all end-to-end processing and execution of complex workflows.
- [ ] D. Only systems of record are able to connect to legacy systems like SAP or MuleSoft because a system of action relies exclusively on the public training data of the LLM.

**Answer:** B

> [!TIP]
>
> **Why:** An SoR stores data and waits for humans to query and act on it. An SoA monitors data, reasons and executes workflows. The other options invert the roles or make unsupported claims about security, speed and connectivity.

### Question 2

A leadership team is skeptical about the ROI of Agentforce 360, noting that their current system of record already organizes their data effectively. Which narrative best explains the strategic value of moving to a system of action?

- [ ] A. It eliminates the black box nature of AI by allowing the CEO to manually approve every individual reasoning step the agent takes in real-time.
- [x] **B. It transforms passive data into proactive outcomes by using an autonomous reasoning engine to monitor data and execute workflows without being limited by human bottlenecks.** ✅
- [ ] C. It reduces total cost of ownership by replacing the unified metadata framework with a series of siloed, department-specific large language models (LLMs).
- [ ] D. It ensures 100% accuracy by relying solely on the LLM's public training data rather than the organization's internal Data 360 foundation.

**Answer:** B

> [!TIP]
>
> **Why:** The value is turning passive data into autonomous action and removing the human bottleneck. The other options contradict the approach: manual approval of every step defeats autonomy, siloed LLMs replace the unified foundation, and relying on public training data ignores Data 360.

### Question 3

In the insurer example, what does the agent do when it detects a high fraud risk?

- [ ] A. It denies the claim automatically.
- [x] **B. It escalates the case to a human investigator and provides a full reasoning trace.** ✅
- [ ] C. It processes the payout and flags it later.
- [ ] D. It waits 14 days for a manual review queue.

**Answer:** B

> [!TIP]
>
> **Why:** Clear claims are paid in seconds. High-risk claims are escalated to a human investigator with a full reasoning trace.

### Question 4

Which result did the global insurer achieve with Agentforce 360?

- [x] **A. Processing time fell from 14 days to 24 hours, saving $30 million per year.** ✅
- [ ] B. Processing time fell from 24 hours to 14 days, saving $2 million per year.
- [ ] C. Eight touchpoints rose to 14, saving $30 million.
- [ ] D. Claims fell from 2 million to 24 per year.

**Answer:** A

> [!TIP]
>
> **Why:** The unit states that processing dropped from 14 days to 24 hours and saved $30 million per year.

### Question 5

Match the maturity stage to its architectural strategy. Which pairing is correct?

- [ ] A. Assisted: combine Agentforce 360, Data 360 and MuleSoft for end-to-end processing.
- [x] **B. Augmented: use Prompt Builder to generate summaries and draft responses.** ✅
- [ ] C. Autonomous: ground agents in Knowledge and CRM records for Q&A.
- [ ] D. Augmented: AI executes workflows with no human approval.

**Answer:** B

> [!TIP]
>
> **Why:** Augmented AI suggests next best actions for human approval, using Prompt Builder. Assisted grounds agents in Knowledge and CRM records. Autonomous combines Agentforce 360, Data 360 and MuleSoft.

### Question 6

Which are steps in the six-step Systems of Action narrative? Select all that apply.

- [x] **A. Identify manual handoff points** ✅
- [x] **B. Show the roadmap** ✅
- [x] **C. Position the CEO as a visionary** ✅
- [ ] D. Replace the CRM with a new ERP

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The six steps are: audit current systems of record, identify manual handoff points, paint a vision of autonomous action, quantify the impact, show the roadmap and position the CEO as a visionary. Replacing the CRM with an ERP is not a step.

### Question 7

A CEO says, "We tried automation before and it failed." What is the best response?

- [x] **A. Traditional automation is brittle and follows rigid scripts. Agentforce 360 reasons through a goal and adapts when things change.** ✅
- [ ] B. Agentforce 360 is simply faster automation of the same scripts.
- [ ] C. The earlier failure was caused by insufficient staff training.
- [ ] D. Automation always fails without a dedicated IT team.

**Answer:** A

> [!TIP]
>
> **Why:** The point is to contrast brittle, rule-based automation with reasoning-based logic that adapts, for example to a question phrased in a new way.

### Question 8

How should you answer the objection "Is this just another IT initiative?"

- [ ] A. Yes, but it is cheap.
- [x] **B. Say that Data 360 is the nervous system (unified data) and Agentforce 360 is the brain, so together they turn the data investment into autonomous action.** ✅
- [ ] C. Say that Agentforce 360 replaces Data 360.
- [ ] D. Say that only IT benefits.

**Answer:** B

> [!TIP]
>
> **Why:** The recommended response ties the agent layer to the existing Data 360 investment: Data 360 provides unified data and Agentforce 360 provides reasoning and action.

### Question 9

What roadmap does the unit recommend presenting in Step 5?

- [ ] A. Enterprise-wide rollout in month 1 and ROI in year 5.
- [x] **B. A pilot in a single department with ROI in year 1, then full multi-cloud orchestration across the enterprise in years 2 and 3.** ✅
- [ ] C. Only a chatbot pilot, with no expansion.
- [ ] D. A rip-and-replace of all systems of record in year 1.

**Answer:** B

> [!TIP]
>
> **Why:** The roadmap is phased: a single-department pilot delivers year-1 ROI, then the rollout expands to multi-cloud orchestration in years 2 and 3.

### Question 10

A CEO asks to see a financial model first. What should you present and emphasize?

- [ ] A. A one-year license quote only.
- [x] **B. The three-year Flex Credits ROI model, stressing that the real risk is the cost of not deploying.** ✅
- [ ] C. A list of competitor weaknesses.
- [ ] D. A guarantee of 100% accuracy.

**Answer:** B

> [!TIP]
>
> **Why:** The unit recommends the three-year Flex Credits ROI model and framing the cost of inaction, for example a competitor gaining a 5x productivity gain.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Frame the Shift from Systems of Record to Systems of Action](https://trailhead.salesforce.com/content/employee/modules/value-engineering-and-the-agentic-enterprise-roadmap/frame-the-shift-from-systems-of-record-to-systems-of-action)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Value Engineering and the Agentic Enterprise Roadmap**](../README.md) · [⬅️ Previous **2️⃣ Use Complex Solution Blueprints for Global Industries**](../02-use-complex-solution-blueprints-for-global-industries/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
