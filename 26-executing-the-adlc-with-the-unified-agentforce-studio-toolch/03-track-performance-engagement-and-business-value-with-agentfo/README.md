# Track Performance, Engagement, and Business Value with Agentforce Observability

> [!NOTE]
>
> Section 3 of 3 · Module [Executing the ADLC with the Unified Agentforce Studio Toolchain](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain) · original page: [Track Performance, Engagement, and Business Value with Agentforce Observability](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain/track-efficacy-performance-engagement-and-business-value-with-agentforce-obse)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the Observe phase and the hand-off to the Control and orchestrate phase of the Agent Development Lifecycle (ADLC) in the Agentforce Studio toolchain. It explains how Agentforce Observability gives real-time session tracing so the agent supervisor can see the exact reasoning path of a live interaction. It also covers how correlating agent actions with CRM data lets the chief AI officer show business value, such as case resolution and revenue growth. Finally, it shows how production data from the observe phase feeds the continuous improvement flywheel in the control and orchestrate phase, which manages operational drift. The unit ends with a table of ADLC phases, tools and roles.

---
---

[↩️ Back to **Executing the ADLC with the Unified Agentforce Studio Toolchain**](../README.md) · [⬅️ Previous **2️⃣ Use Testing Center for AI-Assisted Test Generation and Systematic Diagnosis**](../02-use-testing-center-for-ai-assisted-test-generation-and-syste/README.md)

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

### 1. Visualize the Reasoning Path for Absolute Transparency

- Deploying an agent without observability is like flying a plane without a dashboard. You can't tell whether you're heading toward your goal or a mountain.
- Agentforce Observability provides real-time instrumentation so that every agent interaction drives a specific business outcome.
- Real-time session tracing lets the agent supervisor view the exact logic and reasoning path used during a live session.
- This turns the agent from an unpredictable black box into a governed, auditable business asset.
- It directly answers skepticism about how an AI reached a conclusion, such as a seller's customer questioning a recommendation.

### 2. Translate Operational Metrics into Strategic Value

- High-performing organizations go beyond simple metrics like token counts or response times. They track engagement, efficacy and the business value the digital workforce creates.
- The aim is to prove the agent is solving problems, not just generating text.
- Correlating agent actions with CRM data shows the direct impact on case resolution and revenue growth.
- This data lets the chief AI officer justify the investment and decide where to expand the agentic workforce next.
- It moves the conversation from technical performance to strategic ROI.

### 3. Manage Operational Drift with Real-Time Feedback

- Even well-built agents can drift as customer behaviors or market conditions change.
- Continuous monitoring identifies these shifts early. The data is fed back into the control and orchestrate phase.
- The control and orchestrate phase uses production data gathered during observe to fuel the continuous improvement flywheel. It refines agent goals and subagents for the next iteration.
- This loop keeps the agent aligned with the company's safety and performance standards.
- The supervisor acts as a safety valve. They step in when an interaction is too complex for the current subagents.
- This human-in-the-loop accountability builds trust with executive leadership. You manage success in real time instead of hoping the agent performs.

### 4. ADLC Phases, Tools, and Roles at a Glance

- Design: Salesforce catalog and setup with Agentforce maps metadata and suggests data sources. Role: agent builder.
- Plan: define the agent's core mission and measurable success criteria. Role: chief AI officer.
- Build: use Agent Script to create a deterministic sandwich of control and trust. Role: agent builder.
- Test: scenario mapping and stress-testing in the Testing Center for edge cases. Role: agent tester.
- Evaluate: diagnose preproduction quality and measure judgment accuracy with Custom Scoring Evals. Role: agent QA lead.
- Deploy: Quality Gates and the Experience Layer (AXL) render the agent natively on any surface, such as Slack or Teams. Role: agent QA lead.
- Experiment: validate agent logic and compare performance with the A/B Testing API. Role: agent QA lead.
- Observe: real-time monitoring and session tracing via the session trace OTel API (Beta Now), powered by Agentforce for Scale. Role: agent supervisor.
- Control and orchestrate: use production data to fuel the improvement flywheel and scale via Agent Fabric. Role: AI operations leaders.
- Scale (IDE-based): ADLC Skills in the develop, test and observe phases. Coding agents build, test and optimize agents from an IDE like Claude Code or Cursor.
- Following the ADLC helps organizations break out of pilot purgatory and build a reliable, revenue-generating digital workforce.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Observability | Real-time instrumentation and monitoring of agent interactions, covering session tracing and performance, engagement and business value. |
| Session tracing | Viewing the exact reasoning path and logic an agent used during a live interaction. |
| Session trace OTel API | The API (Beta Now) used in the observe phase for session tracing and transparency. |
| Agent supervisor | The role responsible for the observe phase. It views reasoning paths and intervenes when interactions are too complex for the subagents. |
| Chief AI officer | The role that defines the agent's mission and success criteria in the plan phase. It uses CRM-correlated data to justify investment. |
| Operational drift | Gradual misalignment of an agent's performance as customer behaviors or market conditions change. |
| Improvement flywheel | The continuous loop in which production data from observe is used in control and orchestrate to refine goals and subagents. |
| Agent Fabric | The capability used to scale toward control and orchestrate, operated by AI operations leaders. |
| Pilot purgatory | The state of agents stuck in experiments and never reaching reliable production value. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how session tracing lets the agent supervisor see the exact reasoning path of a live interaction.
- [ ] I can explain why correlating agent actions with CRM data demonstrates ROI to the chief AI officer.
- [ ] I can describe how production data from observe fuels the improvement flywheel in control and orchestrate.
- [ ] I can define operational drift and explain the supervisor's safety-valve role.
- [ ] I can match each ADLC phase to its core tool or action and responsible role.
- [ ] I can name the metrics beyond token counts and response times: engagement, efficacy and business value.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A seller’s customer is skeptical about how the AI arrived at a specific product recommendation. Which Agentforce Observability capability most directly addresses this concern?

- [ ] A. Custom scoring evals that show the customer a numerical quality score for every agent interaction.
- [ ] B. The A/B testing API results that prove the recommended configuration outperformed the previous version.
- [x] **C. Real-time session tracing that allows the agent supervisor to pull back the curtain and view the exact logic path used during the live interaction.** ✅
- [ ] D. The session trace OTel API export that sends reasoning logs to an external audit platform like Datadog or Splunk.

**Answer:** C

> [!TIP]
>
> **Why:** Real-time session tracing lets the agent supervisor see the exact reasoning path of a live interaction, which addresses the skepticism directly. Custom scoring evals are preproduction quality measures. A/B testing compares configurations. The external audit platform export is not what the unit describes.

### Question 2

How does correlating agent actions with CRM data in the Observe phase move the conversation from technical performance to strategic ROI?

- [ ] A. It allows the agent builder to auto-generate new subagents based on which CRM fields the agent accessed most frequently.
- [ ] B. It gives the agent tester a baseline of live customer data to use when generating new edge case scenarios in the Testing Center.
- [ ] C. It enables the agent supervisor to automatically reassign unresolved cases to human agents based on CRM priority scores.
- [x] **D. It allows leadership to see the direct impact of agent activity on case resolution and revenue growth, giving the chief AI officer the evidence needed to justify investment and expand the agentic workforce.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Correlating agent actions with CRM data shows the impact on case resolution and revenue growth. That lets the chief AI officer justify investment and decide where to expand. The other options describe capabilities the unit doesn't attribute to this correlation.

### Question 3

Which role is responsible for the Observe phase of the ADLC?

- [ ] A. Agent tester
- [x] **B. Agent supervisor** ✅
- [ ] C. Agent QA lead
- [ ] D. Agent builder

**Answer:** B

> [!TIP]
>
> **Why:** The agent supervisor uses real-time monitoring and session tracing in the Observe phase. The tester handles Test, the QA lead handles Evaluate, Deploy and Experiment, and the builder handles Design and Build.

### Question 4

What does the control and orchestrate phase do with production data gathered during the observe phase?

- [ ] A. Archives it for compliance only
- [x] **B. Uses it to fuel the continuous improvement flywheel and refine agent goals and subagents for the next iteration** ✅
- [ ] C. Replaces the need for the Testing Center
- [ ] D. Uses it only to calculate token counts

**Answer:** B

> [!TIP]
>
> **Why:** Production data from observe feeds the improvement flywheel, which refines goals and subagents. The other options are not described in the unit.

### Question 5

Which metrics do high-performing organizations focus on, beyond simple token counts or response times?

- [x] **A. Engagement** ✅
- [x] **B. Efficacy** ✅
- [x] **C. Business value created by the digital workforce** ✅
- [ ] D. Only latency

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit says high-performing organizations track engagement, efficacy and actual business value. Latency and response times are the simple metrics they move past.

### Question 6

What is operational drift?

- [x] **A. An agent's performance moving out of alignment as customer behaviors or market conditions change** ✅
- [ ] B. A deployment failure on Slack
- [ ] C. A syntax error in Agent Script
- [ ] D. A licensing change

**Answer:** A

> [!TIP]
>
> **Why:** Drift happens when conditions change, even for well-built agents. Continuous monitoring catches it early so the data can flow back to control and orchestrate.

### Question 7

In what way does the supervisor act as a safety valve?

- [ ] A. By deleting subagents automatically
- [x] **B. By intervening when an interaction becomes too complex for the current subagents to handle** ✅
- [ ] C. By writing Agent Script for each session
- [ ] D. By disabling session tracing

**Answer:** B

> [!TIP]
>
> **Why:** The supervisor provides human-in-the-loop accountability by stepping in when interactions exceed what the subagents can handle. This builds trust with executive leadership.

### Question 8

Which tool or action is associated with the Experiment phase?

- [ ] A. Custom Scoring Evals
- [ ] B. Agent Fabric
- [x] **C. The A/B Testing API** ✅
- [ ] D. The session trace OTel API

**Answer:** C

> [!TIP]
>
> **Why:** Experiment uses the A/B Testing API to validate logic and compare performance. Custom Scoring Evals belong to Evaluate, the session trace OTel API to Observe, and Agent Fabric to control and orchestrate.

### Question 9

Which role defines the agent's core mission and measurable success criteria in the Plan phase?

- [x] **A. Chief AI officer** ✅
- [ ] B. Agent supervisor
- [ ] C. Agent tester
- [ ] D. AI operations leaders

**Answer:** A

> [!TIP]
>
> **Why:** The chief AI officer owns the Plan phase. The same role also uses CRM-correlated observability data to justify investment.

### Question 10

What does the unit say session tracing turns the agent from and into?

- [ ] A. From a governed asset into a black box
- [x] **B. From an unpredictable black box into a governed and auditable business asset** ✅
- [ ] C. From a pilot into a prototype
- [ ] D. From a coworker into a tool

**Answer:** B

> [!TIP]
>
> **Why:** Visibility into the exact reasoning path makes the agent transparent, governed and auditable instead of an opaque black box.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Track Performance, Engagement, and Business Value with Agentforce Observability](https://trailhead.salesforce.com/content/employee/modules/executing-the-adlc-with-the-unified-agentforce-studio-toolchain/track-efficacy-performance-engagement-and-business-value-with-agentforce-obse)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Executing the ADLC with the Unified Agentforce Studio Toolchain**](../README.md) · [⬅️ Previous **2️⃣ Use Testing Center for AI-Assisted Test Generation and Systematic Diagnosis**](../02-use-testing-center-for-ai-assisted-test-generation-and-syste/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
