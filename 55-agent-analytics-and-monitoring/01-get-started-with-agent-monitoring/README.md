# Get Started with Agent Monitoring

> [!NOTE]
>
> Section 1 of 5 · Module [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring) · original page: [Get Started with Agent Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/get-started-with-agent-monitoring)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Monitoring, the set of tools that gives you visibility into how AI agents behave in production. It explains where monitoring fits in the Agent Development Lifecycle (ADLC), how observability differs between the Test and Monitor phases, which categories of metrics are measured, and how agent data is collected and stored in Data 360. It also introduces the Coral Cloud Resorts Excursion Booking agent, which is the running scenario for the rest of the badge. The next unit covers the Agent Analytics dashboards in detail.

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [↪️ Next **2️⃣ Monitor Agent Metrics and Scores**](../02-monitor-agent-metrics-and-scores/README.md)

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

### 1. Agentforce Monitoring tools

- Agentforce Monitoring is the suite of tools that gives deep visibility into AI agent interactions.
- Agent Analytics gives a broad view of agent sessions and shows how the agent behaves in production. It reveals interaction latency, usage patterns, and performance metrics such as overall quality scores and success rates. It helps answer 'Is my agent working as expected?' and 'Where and how can I improve it?'
- Sessions & Intents gives intent-level detail. An LLM groups similar user goals across sessions into intents. You can go beyond whole-session summaries to find cases where the agent was inaccurate, misleading, or off-topic, or where configured actions did not run as expected.
- With the collected data you can spot trends and patterns, and filter and drill into sessions, including those with underperforming outcomes. You can also audit and debug agent behavior, uncover and classify reasons for underperformance, and identify action items for the underlying causes.
- After you implement and test improvements, you deploy and monitor the improved agent, aiming for better outcomes and higher user satisfaction.

### 2. Monitoring in the ADLC

- The ADLC is an iterative cycle of Ideate, Build, Test, Deploy, and Monitor phases that drives continuous agent improvement.
- In the Ideate phase you set measurable, outcome-based goals (KPIs). Example for a service agent: case deflections above 80%, escalations to humans below 25%, abandonment (users giving up on the agent) below 5%.
- Business goals inform every phase: how you design and build, what and how you test, and how you monitor after launch.

### 3. Observability: Test vs. Monitor

- Observability is the practice of measuring and understanding your agent's behavior in action. It applies particularly in the Test and Monitor phases.
- In both phases you observe the agent in action, measure outcomes as defined by your goals, compare results with your goals, and take action to improve the agent as needed.
- Testing observes the agent in the lab, with well-designed test cases and test data. You preview and bulk test at scale to detect, diagnose, and fix issues before release to production.
- Monitoring exposes the agent to real-world conditions that exercise it in diverse and unexpected ways. You observe it over time to detect trends and meaningful patterns, which show where to make it more resilient, reliable, and effective.
- Observability does not replace testing. Both phases are needed.

### 4. Measurement categories in the Monitor phase

- Effectiveness: for example, rates (%) of case deflections (also escalation and abandonment rates).
- Usage: for example, the number of unique sessions.
- Quality: for example, knowledge retrieval scores.
- Health: for example, error rates.
- Trust: for example, instruction adherence rates.
- User satisfaction: for example, thumbs up/down (Employee Agent only).
- Voice: for example, interruption rates.

### 5. How agent data is collected and stored

- Data collection begins when you turn on Agentforce Session Tracing, Audit and Feedback, and Knowledge/RAG Quality Data and Metrics in your org. You also need to install analytics apps for individual agent types. See Set Up Agent Analytics for prerequisites.
- Activity logs are captured for every turn and event across all agent sessions. Measurements and scoring data are collected, calculated, and aggregated in a unified Data 360 data model.
- Session tracing captures a step-by-step view of a conversation: inputs, decisions, actions taken, and outputs. It shows why the agent behaved a certain way.
- Audit and feedback data includes items such as knowledge retrieval scores.
- Trust Layer scores include toxicity and instruction adherence.

### 6. Scenario: Coral Cloud Resorts Excursion Booking agent

- Alex Wu, Director of Business Intelligence at Coral Cloud Resorts, used the ADLC to plan, design, build, test, and deploy an Excursion Booking agent. It handles information requests and manages reservations for excursions such as snorkeling, scuba diving, and cycle and culture tours.
- His goals: deflect information inquiries and booking requests by 50%, and reduce the escalation rate from 100% (no agent) to 50%.
- Now that the agent is in production, he monitors its performance with analytics and combines that with other tools to improve it.
- Recommended prerequisites: Introduction to Agentforce Builder and Agentforce Testing Tools and Strategies.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Monitoring | The suite of tools that gives deep visibility into AI agent interactions, including Agent Analytics and Sessions & Intents. |
| Agent Analytics | A broad view of agent sessions showing latency, usage patterns, quality scores, and success rates for agents in production. |
| Sessions & Intents | Intent-level detail where an LLM groups similar user goals across sessions, so you can find inaccurate, misleading, or off-topic responses and actions that did not run. |
| Agent Development Lifecycle (ADLC) | The iterative cycle of Ideate, Build, Test, Deploy, and Monitor phases for continuously improving an agent. |
| Observability | The practice of measuring and understanding an agent's behavior in action, mainly in the Test and Monitor phases. |
| KPI | A measurable, outcome-based goal set in the Ideate phase, such as deflection, escalation, or abandonment targets. |
| Case deflection | A case resolved by the agent without escalating to a human; an effectiveness metric. |
| Abandonment | Users giving up on the agent. |
| Session tracing | Captures a step-by-step view of a conversation (inputs, decisions, actions, outputs) to show why the agent behaved as it did. |
| Trust Layer scores | Scores such as toxicity and instruction adherence. |
| Data 360 | The platform where agent measurement and scoring data is aggregated in a unified data model. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe Agent Analytics and Sessions & Intents and how they differ.
- [ ] I can list the five ADLC phases and say what happens in Ideate.
- [ ] I can explain how observability differs in Test and Monitor phases.
- [ ] I can name the seven measurement categories with an example of each.
- [ ] I can list what must be enabled to collect agent data and where data is stored.
- [ ] I can distinguish session tracing, audit and feedback data, and Trust Layer scores.
- [ ] I can state the goals for the Coral Cloud Excursion Booking agent.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which capability does agent observability provide that directly supports continuous improvement?

- [x] **A. The ability to identify underperforming outcomes and implement targeted improvements based on real agent behavior.** ✅
- [ ] B. The ability to automatically fix all agent issues without direct intervention or analysis.
- [ ] C. The ability to eliminate the need for the Test phases of the Agent Development Lifecycle.
- [ ] D. The ability to monitor agents exclusively during business hours to reduce data collection costs.

**Answer:** A

> [!TIP]
>
> **Why:** Observability means observing, measuring, comparing against goals, and acting, so you can find underperformance and make targeted improvements. It does not fix issues automatically, replace testing, or limit monitoring to business hours.

### Question 2

When you measure an agent’s rate of deflections, escalations, and abandonment, what kind of metric are you using?

- [ ] A. Agent health
- [ ] B. Agent quality
- [x] **C. Agent effectiveness** ✅
- [ ] D. Agent usage

**Answer:** C

> [!TIP]
>
> **Why:** Deflection, escalation, and abandonment rates show whether the agent achieves business outcomes, which is effectiveness. Health is about errors, quality about things like knowledge retrieval scores, and usage about things like session counts.

### Question 3

Which tool uses an LLM to group similar user goals across sessions?

- [ ] A. Agent Analytics
- [x] **B. Sessions & Intents** ✅
- [ ] C. Session tracing
- [ ] D. Trust Layer

**Answer:** B

> [!TIP]
>
> **Why:** Sessions & Intents groups similar user goals into intents for closer inspection. Agent Analytics gives the broader session view.

### Question 4

Which are differences between testing and monitoring? Select all that apply.

- [x] **A. Testing observes the agent in the lab with designed test cases and data.** ✅
- [x] **B. Monitoring exposes the agent to diverse, unexpected real-world conditions.** ✅
- [x] **C. Monitoring observes the agent over time to detect trends and patterns.** ✅
- [ ] D. Testing happens only after deployment to production.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Testing is pre-release in a controlled setting; monitoring is production observation over time. Testing happens before release, so the last option is wrong.

### Question 5

Which is an example of a Trust measurement?

- [ ] A. Number of unique sessions
- [x] **B. Instruction adherence rate** ✅
- [ ] C. Error rate
- [ ] D. Interruption rate

**Answer:** B

> [!TIP]
>
> **Why:** Instruction adherence is a Trust metric. Unique sessions is usage, error rate is health, and interruption rate is voice.

### Question 6

Which measurement category is thumbs up/down feedback part of, and where does it apply?

- [ ] A. Health, for all agent types
- [x] **B. User satisfaction, Employee Agent only** ✅
- [ ] C. Quality, Service Agent only
- [ ] D. Voice, all agent types

**Answer:** B

> [!TIP]
>
> **Why:** Thumbs up/down is a user satisfaction metric and applies to Employee Agent only.

### Question 7

What must you turn on in your org to begin collecting agent data? Select all that apply.

- [x] **A. Agentforce Session Tracing** ✅
- [x] **B. Audit and Feedback** ✅
- [x] **C. Knowledge/RAG Quality Data and Metrics** ✅
- [ ] D. Marketing Cloud Journey Builder

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Session Tracing, Audit and Feedback, and Knowledge/RAG Quality Data and Metrics enable data collection. You also install analytics apps for individual agent types. Journey Builder is unrelated.

### Question 8

In which phase of the ADLC do you establish measurable, outcome-based goals (KPIs)?

- [x] **A. Ideate** ✅
- [ ] B. Build
- [ ] C. Deploy
- [ ] D. Monitor

**Answer:** A

> [!TIP]
>
> **Why:** A successful AI solution starts in the Ideate phase with measurable goals, which then inform design, testing, and monitoring.

### Question 9

Where are agent measurements and scoring data aggregated?

- [x] **A. In a unified Data 360 data model** ✅
- [ ] B. In Setup audit trail only
- [ ] C. In the Apex debug log
- [ ] D. In a Marketing Cloud data extension

**Answer:** A

> [!TIP]
>
> **Why:** Measurements and scoring data are collected, calculated, and aggregated in a unified Data 360 data model.

### Question 10

What does session tracing capture?

- [ ] A. Only the final agent response
- [x] **B. A step-by-step view of a conversation: inputs, decisions, actions taken, and outputs** ✅
- [ ] C. Only toxicity scores
- [ ] D. Only the number of sessions per day

**Answer:** B

> [!TIP]
>
> **Why:** Session tracing shows what happened in each conversation step, revealing why the agent behaved a certain way. Toxicity scores come from the Trust Layer.

### Question 11

What were Alex Wu's goals for the Excursion Booking agent?

- [x] **A. Deflect 50% of inquiries and booking requests, and reduce escalation rate from 100% to 50%** ✅
- [ ] B. Deflect 80% of cases and keep abandonment below 5%
- [ ] C. Eliminate all human staff
- [ ] D. Raise error rates below 25%

**Answer:** A

> [!TIP]
>
> **Why:** Alex set a 50% deflection goal and a reduction in escalation from 100% (no agent) to 50%. The 80%, 25%, and 5% figures were generic service agent examples.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | A |
| 9 | A |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Agent Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/get-started-with-agent-monitoring)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [↪️ Next **2️⃣ Monitor Agent Metrics and Scores**](../02-monitor-agent-metrics-and-scores/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
