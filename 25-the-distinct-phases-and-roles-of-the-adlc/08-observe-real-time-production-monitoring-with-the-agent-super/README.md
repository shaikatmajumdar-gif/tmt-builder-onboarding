# Observe: Real-Time Production Monitoring with the Agent Supervisor

> [!NOTE]
>
> Section 8 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Observe: Real-Time Production Monitoring with the Agent Supervisor](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/observe-real-time-production-monitoring-with-the-agent-supervisor)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the observe phase of the Agent Development Lifecycle (ADLC) and the role of the agent supervisor. After an agent goes live, the work shifts from building to constant oversight. The supervisor acts like a digital floor manager who monitors live performance, catches operational drift, uses session tracing to see how a subagent reached a conclusion, exports reasoning logs through the session trace OTel API to tools such as Datadog or Splunk, and keeps humans in the loop when the agent meets situations it wasn't trained for. The unit takes about 5 minutes and leads into the control and orchestrate phase.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **7️⃣ Experiment: Validate Outcomes with the A/B Testing API**](../07-experiment-validate-outcomes-with-the-a-b-testing-api/README.md) · [↪️ Next **9️⃣ Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati**](../09-control-and-orchestrate-use-the-continuous-improvement-flywh/README.md)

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

- Explain the agent supervisor's role in the observe phase.
- Describe how the session trace OTel API exports agent reasoning logs into existing monitoring stacks, giving enterprise-grade transparency and auditability.

### 2. The agent supervisor as a digital floor manager

- Once an agent is live, the work shifts from construction to constant oversight.
- The supervisor monitors ongoing performance to catch issues before they escalate.
- Analogy: a floor manager in a busy retail store. They don't build the shelves, but they make sure every customer interaction is smooth and professional.
- This oversight keeps the agent a predictable business asset instead of a black box.

### 3. Operational drift and continuous monitoring

- Drift means an agent's performance shifts as customer behaviors or data patterns change.
- The observe phase lets the team track efficacy and engagement across thousands of live sessions simultaneously.
- With real-time session tracing, the supervisor can see exactly how a subagent arrives at a specific conclusion.
- This transparency separates agents that thrive in production from those that fall apart under real-world complexity.

### 4. Session trace OTel API

- It lets supervisors export agent reasoning logs directly into existing monitoring stacks such as Datadog or Splunk.
- It uses a standardized OpenTelemetry connection.
- The result: every agent decision is transparent, auditable, and visible in the organization's established technical dashboards.
- It extends observability into the tools the enterprise already uses, rather than creating a separate system.

### 5. Human-in-the-loop accountability

- The supervisor is the safety valve for the whole system.
- If an agent meets a situation it isn't trained for, the supervisor can intervene or route the case to a human expert.
- This builds trust with executive leadership because it shows a structured plan for complex interactions.
- It keeps the agent a dependable member of the workforce.

### 6. What comes next

- Watching the system is vital, but the value comes from turning observations into permanent improvements.
- The next phase, control and orchestrate, creates a continuous loop of growth for the agentic workforce.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Observe phase | The ADLC phase after an agent is live, focused on constant oversight and monitoring of production performance. |
| Agent supervisor | The role that acts as a digital floor manager. It monitors live performance, traces reasoning, and intervenes or routes to humans when needed. |
| Operational drift | A shift in agent performance as customer behaviors or data patterns change. |
| Session tracing | Real-time visibility into a session that shows exactly how a subagent reaches a specific conclusion. |
| Session trace OTel API | An API that exports agent reasoning logs into existing monitoring stacks such as Datadog or Splunk through a standardized OpenTelemetry connection. |
| OpenTelemetry (OTel) | The standardized telemetry connection used to export agent reasoning logs to external monitoring tools. |
| Human-in-the-loop | Oversight in which the supervisor can intervene or route a case to a human expert when the agent faces an untrained situation. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the agent supervisor's role as a digital floor manager in the observe phase.
- [ ] I can define operational drift and say why continuous monitoring is needed.
- [ ] I can explain what session tracing shows about subagent reasoning.
- [ ] I can describe how the session trace OTel API exports reasoning logs to Datadog or Splunk over OpenTelemetry.
- [ ] I can explain how human-in-the-loop intervention builds accountability and trust.
- [ ] I know that control and orchestrate is the next phase.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s operational drift in the context of the observe phase, and why does it require continuous monitoring?

- [ ] A. It’s the gradual increase in API call costs as the agent handles more simultaneous user sessions over time.
- [ ] B. It refers to a misconfiguration in Agent Script that causes the agent to skip deterministic logic rails during peak load.
- [x] **C. It’s a shift in agent performance that occurs as customer behaviors or data patterns change, which can cause the agent to drift away from its intended outcomes if left unmonitored.** ✅
- [ ] D. It’s the process by which the agent QA lead gradually loosens quality thresholds as the agent gains production experience.

**Answer:** C

> [!TIP]
>
> **Why:** Drift is a performance shift caused by changing customer behaviors or data patterns, so it needs continuous monitoring. The other options describe cost growth, a misconfiguration, or threshold loosening, none of which the unit calls drift.

### Question 2

How does the session trace OTel API extend Agentforce observability for enterprise-grade deployments?

- [ ] A. It generates plain-text summaries of agent sessions and emails them to the chief AI officer at the end of each business day.
- [x] **B. It exports agent reasoning logs into existing monitoring stacks like Datadog or Splunk via a standardized OpenTelemetry connection, making every agent decision transparent and auditable.** ✅
- [ ] C. It creates a separate observability dashboard inside Agentforce Builder so the agent builder can monitor their own subagents without the agent supervisor’s involvement.
- [ ] D. It compresses all session data into a weekly report that the agent QA lead uses to update custom scoring evals.

**Answer:** B

> [!TIP]
>
> **Why:** The API exports reasoning logs to existing tools such as Datadog or Splunk over OpenTelemetry. This makes decisions transparent and auditable. The other options describe emails, a separate dashboard, or weekly reports, and the unit says none of these.

### Question 3

Which analogy does the unit use to describe the agent supervisor?

- [x] **A. A digital floor manager in a busy retail store** ✅
- [ ] B. A construction foreman building shelves
- [ ] C. A security guard locking the store
- [ ] D. A cashier processing payments

**Answer:** A

> [!TIP]
>
> **Why:** The supervisor is a digital floor manager. They don't build the shelves, which is the construction work, but they make sure every customer interaction goes smoothly.

### Question 4

Which tools does the unit name as examples of existing monitoring stacks that can receive agent reasoning logs?

- [x] **A. Datadog** ✅
- [x] **B. Splunk** ✅
- [ ] C. Tableau
- [ ] D. Slack

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit names Datadog and Splunk. Tableau and Slack are not mentioned as monitoring stacks for the OTel export.

### Question 5

What can the supervisor do if an agent meets a situation it isn’t trained for?

- [ ] A. Wait for the next build phase to fix it
- [x] **B. Intervene or route the case to a human expert** ✅
- [ ] C. Delete the session logs
- [ ] D. Let the agent keep guessing

**Answer:** B

> [!TIP]
>
> **Why:** The supervisor is the safety valve and can intervene or route the case to a human expert. This is human-in-the-loop accountability.

### Question 6

What does real-time session tracing let the supervisor see?

- [ ] A. Only the total number of sessions per day
- [x] **B. Exactly how a subagent arrives at a specific conclusion** ✅
- [ ] C. Only customer satisfaction scores
- [ ] D. The billing cost of each prompt

**Answer:** B

> [!TIP]
>
> **Why:** Session tracing gives transparency into how a subagent reached a conclusion. That is what keeps the agent from being a black box.

### Question 7

Which statements about the observe phase are true?

- [x] **A. It happens once an agent is live and shifts work from construction to oversight.** ✅
- [x] **B. It tracks efficacy and engagement across many live sessions at the same time.** ✅
- [ ] C. It replaces the need for any human involvement.
- [ ] D. It is where the agent is first built.

**Answer:** A, B

> [!TIP]
>
> **Why:** Observe is about oversight of live agents across thousands of sessions. It does not remove humans, since human-in-the-loop is a core part of it, and it does not cover building.

### Question 8

Why does human-in-the-loop oversight build trust with executive leadership?

- [x] **A. It proves the organization has a structured plan for when interactions become complex.** ✅
- [ ] B. It guarantees the agent never makes mistakes.
- [ ] C. It removes the need for monitoring tools.
- [ ] D. It lowers the number of live sessions.

**Answer:** A

> [!TIP]
>
> **Why:** Executives gain confidence because a structured plan exists for complex interactions. That keeps the agent a dependable member of the workforce. It doesn't guarantee zero mistakes.

### Question 9

What phase follows observe in the ADLC, according to this unit?

- [x] **A. Control and orchestrate** ✅
- [ ] B. Build
- [ ] C. Design
- [ ] D. Retire

**Answer:** A

> [!TIP]
>
> **Why:** The unit ends by pointing to the control and orchestrate phase. It turns observations into permanent improvements in a continuous growth loop.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | A, B |
| 5 | B |
| 6 | B |
| 7 | A, B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Observe: Real-Time Production Monitoring with the Agent Supervisor](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/observe-real-time-production-monitoring-with-the-agent-supervisor)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **7️⃣ Experiment: Validate Outcomes with the A/B Testing API**](../07-experiment-validate-outcomes-with-the-a-b-testing-api/README.md) · [↪️ Next **9️⃣ Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati**](../09-control-and-orchestrate-use-the-continuous-improvement-flywh/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
