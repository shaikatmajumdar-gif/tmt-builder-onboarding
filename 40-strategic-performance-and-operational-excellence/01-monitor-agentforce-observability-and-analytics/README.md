# Monitor Agentforce Observability and Analytics

> [!NOTE]
>
> Section 1 of 4 · Module [Strategic Performance and Operational Excellence](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence) · original page: [Monitor Agentforce Observability and Analytics](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/monitor-agentforce-observability-and-analytics)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to monitor Agentforce agents after deployment. Agentforce Observability is the command center that lets you move from reactive troubleshooting to proactive management. You learn the key business metrics (containment rate, average handle time, task success rate, CSAT), the three pillars of observability (Agent Analytics, Agent Optimization, Agent Health Monitoring), and why native observability beats DIY monitoring built from third-party tools. You also see how to enable Agent Analytics in a demo org, a real-world order-tracking pattern, how to quantify ROI with RAG quality, cost metrics, versioning and batch testing, and how to troubleshoot common observability pitfalls.

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [↪️ Next **2️⃣ Implement Proactive Health Monitoring and Performance Tuning**](../02-implement-proactive-health-monitoring-and-performance-tuning/README.md)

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

### 1. Role of Agentforce Observability

- Deploying an agent is only the first step. You must keep monitoring its performance, accuracy and efficiency.
- Agentforce Observability is the central command center for your agents. It gives a real-time view of how agents interact with users and external systems.
- It moves you from reactive troubleshooting to proactive management. You find bottlenecks in reasoning or integration latencies before users are affected.

### 2. Key metrics in Agentforce Analytics

- Agentforce Analytics provides pre-built dashboards that track the metrics most important to the business and help prove the ROI of AI.
- Containment Rate: the percentage of sessions where the agent resolved the request without a human stepping in.
- Average Handle Time (AHT): the duration of an interaction from the first prompt to final resolution.
- Task Success Rate: how often the agent successfully executes a specific action, such as booking a meeting or updating a record.
- Customer Satisfaction (CSAT): direct user feedback on their experience with the agent.
- Reviewing these KPIs shows which agents perform well and which need better grounding or instructions.

### 3. Setting up Agent Analytics in a demo org

- This applies if you followed the Advanced Agentic Workflow Architecture demo org and enabled Data Cloud.
- In Setup, find your user (for example User, Trail) and turn on Audit and Feedback, Agentforce Session Tracing and Agent Analytics. Agent Optimization is enabled automatically when you turn on Session Tracing.
- Permissions mentioned: Tableau Next Limited Consumer or Tableau Next Consumer, Data Cloud User, and Agentforce Service Agent Configuration.
- You can also go to Setup > Einstein Audit, Analytics, and Monitoring Setup and enable Agentforce Session Tracing, making sure Agentforce Optimization is also enabled.
- Search Agent Analytics in Setup Quick Find. After about 45 minutes to an hour you can install Agent Analytics. Install Service Agent Analytics and Employee Agent Analytics, choosing the default Data Space for each.
- Use your agent so data is generated. After a few hours, see Insights in the Agentforce Studio app under Optimization > Insights, not in the older Setup page.
- Important: the Agentforce Insights page in Setup is being retired with the Summer '26 release (noted for July 2026). Observability data is migrating to Agent Analytics dashboards (Tableau Next). Use App Launcher > Agentforce Studio > Optimization as the primary interface.

### 4. Why native observability beats DIY

- DIY monitoring stitches together tools like Datadog or Splunk with custom logging pipelines. It often fails at scale because you must extract logs manually, build custom dashboards and maintain integrations across vendors.
- Native observability is built into the platform, giving end-to-end visibility without the 'integration tax' of moving data to external systems.
- It shows how agents interact with your Data 360 foundation in real time.
- It can be extended with Tableau Next for insight against unique business requirements. Through semantic models, agents with Data Analysis Subagents let users access this information conversationally.

### 5. The three core pillars

- Agent Analytics: translates agent behavior into business data. Dashboards track macro trends such as engagement, deflection and abandonment rates across all sessions.
- Agent Optimization: gives granular visibility into specific sessions. AI-driven clustering groups interactions into intents, and response quality is scored from 1 to 5. It pinpoints where an agent is missing knowledge.
- Agent Health Monitoring: gives near real-time alerts for technical issues. It tracks error rates and turns latency against thresholds you define, to catch silent failures before they affect users.

### 6. Real-world pattern: order tracking

- A retailer saw too many order-status requests escalated to humans, but high-level dashboards did not explain why.
- Agent Optimization showed three intents. Status check was successful (high quality score). Delivery estimate returned raw JSON instead of a conversational summary (low score). Delay reasons escalated immediately because no grounded knowledge article existed (very low score).
- The team updated the agent's instructions and added a knowledge article, which improved the containment rate.

### 7. Quantifying strategic transformation

- RAG quality metrics: with Audit and Feedback on, you get exact 0-1 scores for Average Answer Faithfulness, Average Context Relevance and Average Answer Relevance. These show whether agents are grounded and following company knowledge.
- Cost metrics and ROI: track Data Cloud and Universal credit consumption against performance metrics such as deflection rate to quantify TCO and business value.
- Agent versioning and batch testing: create up to 20 agent versions. Use the Agentforce Testing Center to run automated batch tests with up to 100 AI-generated scenarios, and compare configurations before deployment.

### 8. Setup steps summarized

- Enable Einstein in Setup.
- Turn on Agent Analytics by searching Agent Analytics in Setup and toggling it on.
- Launch the app from the App Launcher. The system then collects data on every interaction, and you can use the pre-built dashboards to see trends.

### 9. Troubleshooting the observability strategy

- Missing details (you can't see the Knowledge article retrieved or an action's returned data): the tracing settings are incomplete. In Setup > Einstein Audit, Analytics, and Monitoring Setup, turn on both Agentforce Session Tracing and Data Model and Audit and Feedback. The Session Tracing Data Model (STDM) then captures every Flow execution, Apex call and retrieval step.
- High Quality Scores but customers still ask for a human: Quality Scores often measure relevance or politeness, not whether the problem was solved. Add the Task Resolution metric and Escalation Rate. A polite agent with Unresolved tasks needs more specialized actions or Knowledge articles.
- Changes not showing in tags or clusters: basic metrics refresh hourly, but the AI pipeline that generates intents and clusters runs on a daily or weekly batch schedule. For real-time debugging use the Trace tab on the Session Page in Agent Optimization to see unprocessed logs. Rely on clusters for long-term trends.
- Credit consumption rises without better deflection: the agent may make redundant calls or process too much data, for example from verbose topic instructions or custom actions returning massive raw data. Use STDM logs via Data 360 queries to find the steps that use the most tokens. Move complex data-parsing logic out of the LLM prompt into a standard Flow or Apex action.
- Agent drift (an update improves one area but worsens niche scenarios): use Agent Versioning and the Agentforce Testing Center. Run a batch test of up to 100 scenarios and compare coherence and completeness against the previous baseline before deploying.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Observability | The central command center for monitoring agent performance, accuracy and efficiency in real time. |
| Agent Analytics | Observability pillar that translates agent behavior into business data, with dashboards for engagement, deflection and abandonment rates. |
| Agent Optimization | Pillar giving session-level visibility, with AI-driven clustering into intents and 1-5 quality scores. |
| Agent Health Monitoring | Pillar giving near real-time alerts on error rates and turns latency against thresholds you define. |
| Containment Rate | Percentage of sessions where the agent resolved the request without human intervention. |
| Average Handle Time (AHT) | Duration of an interaction from the first prompt to final resolution. |
| Task Success Rate | How often the agent successfully executes a specific action. |
| CSAT | Customer Satisfaction: direct user feedback about the experience with the agent. |
| Session Tracing Data Model (STDM) | Data foundation capturing turn-by-turn logs of every agent interaction, including Flow executions, Apex calls and retrieval steps. It powers Agent Analytics and Agent Optimization. |
| Trace tab | Tab on the Session Page in Agent Optimization showing unprocessed logs immediately for real-time debugging. |
| Agentforce Testing Center | Tool for automated batch tests with up to 100 AI-generated scenarios, used to compare agent versions. |
| Agent drift | When an agent improves in one area but worsens at niche scenarios, often after untested changes. |
| Integration tax | The cost of moving data to and integrating external monitoring systems, avoided by native observability. |
| RAG quality metrics | 0-1 scores for Average Answer Faithfulness, Average Context Relevance and Average Answer Relevance. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Agentforce Observability supports proactive rather than reactive management.
- [ ] Define containment rate, AHT, task success rate and CSAT.
- [ ] Name and describe the three pillars: Agent Analytics, Agent Optimization, Agent Health Monitoring.
- [ ] List the Setup settings to enable: Audit and Feedback, Agentforce Session Tracing, Agent Analytics.
- [ ] Know where to find Insights: Agentforce Studio > Optimization > Insights, since the Setup Agentforce Insights page is being retired.
- [ ] Explain why native observability beats DIY tools like Datadog or Splunk.
- [ ] Describe what STDM captures and which features it powers.
- [ ] Explain why high Quality Scores can coexist with high escalation, and which metrics to add.
- [ ] Remember the refresh timing: basic metrics hourly, clusters and intents daily or weekly, Trace tab immediate.
- [ ] Recall the limits: up to 20 agent versions and batch tests of up to 100 scenarios.
- [ ] Know the three RAG quality metrics and their 0-1 scale.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which unified data foundation captures detailed, turn-by-turn logs of every agent interaction and serves as the underlying architecture powering both Agent Analytics and Agent Optimization?

- [ ] A. Legacy Agentforce Analytics
- [ ] B. The Agentforce Testing Center
- [x] **C. The Session Tracing Data Model (STDM)** ✅
- [ ] D. The Intent Clustering Pipeline

**Answer:** C

> [!TIP]
>
> **Why:** The Session Tracing Data Model (STDM) captures every turn, including Flow executions, Apex calls and retrieval steps, and underpins Agent Analytics and Agent Optimization. The Testing Center runs batch tests, and the clustering pipeline only groups interactions into intents.

### Question 2

A retail organization observes that while their service agent consistently receives high Quality Scores (4 or 5) for its interactions, the human escalation rate remains high. Which troubleshooting step should an architect take to identify why the agent is failing to contain these sessions?

- [x] **A. Supplement Quality Scores with the Task Resolution metric to determine if the agent is providing polite responses without actually solving the customer's problem.** ✅
- [ ] B. The Agentforce Testing Center
- [ ] C. The Session Tracing Data Model (STDM)
- [ ] D. The Intent Clustering Pipeline

**Answer:** A

> [!TIP]
>
> **Why:** Quality Scores often measure relevance or politeness, not whether the problem was solved. Adding Task Resolution and Escalation Rate shows whether tasks are Unresolved. The other options are not troubleshooting steps for this symptom.

### Question 3

Which pillar of observability provides near real-time alerts on error rates and turns latency against thresholds you define?

- [ ] A. Agent Analytics
- [ ] B. Agent Optimization
- [x] **C. Agent Health Monitoring** ✅
- [ ] D. Agentforce Testing Center

**Answer:** C

> [!TIP]
>
> **Why:** Agent Health Monitoring tracks operational metrics against thresholds and alerts you to silent failures. Analytics covers macro business trends and Optimization covers session-level quality and clustering.

### Question 4

Which metric is defined as the percentage of sessions where the agent resolved the request without a human intervening?

- [x] **A. Containment Rate** ✅
- [ ] B. Average Handle Time
- [ ] C. Task Success Rate
- [ ] D. CSAT

**Answer:** A

> [!TIP]
>
> **Why:** Containment Rate measures sessions resolved without human help. AHT is duration, Task Success Rate is about executing specific actions, and CSAT is user feedback.

### Question 5

In the order-tracking example, why did the 'delay reasons' intent get a very low quality score?

- [ ] A. The agent returned raw JSON
- [x] **B. The agent escalated immediately because no grounded knowledge article existed** ✅
- [ ] C. Session Tracing was disabled
- [ ] D. The agent exceeded its credit limit

**Answer:** B

> [!TIP]
>
> **Why:** With no grounded knowledge article about delays, the agent escalated at once. Raw JSON was the problem for the delivery estimate intent.

### Question 6

You updated an agent's configuration but your clusters and intents have not changed yet. What is the best way to validate the changes on live sessions immediately?

- [ ] A. Wait for the hourly refresh of clusters
- [x] **B. Use the Trace tab on the Session Page in Agent Optimization** ✅
- [ ] C. Reinstall Agent Analytics
- [ ] D. Run a batch test of 100 scenarios

**Answer:** B

> [!TIP]
>
> **Why:** Basic metrics refresh hourly, but the AI pipeline for intents and clusters runs on a daily or weekly batch schedule. The Trace tab shows unprocessed logs immediately.

### Question 7

Credit consumption is rising with no improvement in deflection rate. Which actions does the unit recommend? (Select all that apply.)

- [x] **A. Use STDM logs via Data 360 queries to find the steps that use the most tokens** ✅
- [x] **B. Move complex data-parsing logic from the LLM prompt into a Flow or Apex action** ✅
- [ ] C. Make topic instructions more verbose
- [ ] D. Return more raw data from custom actions

**Answer:** A, B

> [!TIP]
>
> **Why:** Querying STDM logs finds token-heavy steps, and moving parsing into Flow or Apex lowers cost. Verbose instructions and massive raw data are the causes of the problem.

### Question 8

What are the limits for Agent Versioning and the Agentforce Testing Center batch tests described in this unit?

- [ ] A. 5 versions and 25 scenarios
- [ ] B. 10 versions and 50 scenarios
- [x] **C. 20 versions and up to 100 AI-generated scenarios** ✅
- [ ] D. Unlimited versions and 1,000 scenarios

**Answer:** C

> [!TIP]
>
> **Why:** Teams can create up to 20 agent versions and run batch tests with up to 100 AI-generated scenarios to compare against a baseline.

### Question 9

You can see messages in Agent Optimization but not which Knowledge article was retrieved or what an action returned. What should you do?

- [ ] A. Enable Einstein only
- [x] **B. Turn on both Agentforce Session Tracing and Data Model and Audit and Feedback in Einstein Audit, Analytics, and Monitoring Setup** ✅
- [ ] C. Install Employee Agent Analytics
- [ ] D. Create a new agent version

**Answer:** B

> [!TIP]
>
> **Why:** Incomplete tracing settings cause missing detail. Turning on both settings lets STDM capture every Flow execution, Apex call and retrieval step.

### Question 10

Which are advantages of native Salesforce observability over DIY solutions with tools like Datadog or Splunk? (Select all that apply.)

- [x] **A. End-to-end visibility without an 'integration tax'** ✅
- [x] **B. Real-time view of how agents interact with the Data 360 foundation** ✅
- [x] **C. Can be extended with Tableau Next** ✅
- [ ] D. It requires custom logging pipelines across vendors

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Native observability is built in, avoids moving data to external systems and can be extended with Tableau Next. Custom pipelines across vendors are a drawback of the DIY approach.

### Question 11

Which set of scores measures RAG quality on a 0-1 scale?

- [ ] A. CSAT, AHT, Containment Rate
- [x] **B. Average Answer Faithfulness, Average Context Relevance, Average Answer Relevance** ✅
- [ ] C. Engagement, Deflection, Abandonment
- [ ] D. Coherence, Completeness, Latency

**Answer:** B

> [!TIP]
>
> **Why:** With Audit and Feedback on, leaders get 0-1 scores for answer faithfulness, context relevance and answer relevance to confirm grounding.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A, B |
| 8 | C |
| 9 | B |
| 10 | A, B, C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Monitor Agentforce Observability and Analytics](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/monitor-agentforce-observability-and-analytics)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [↪️ Next **2️⃣ Implement Proactive Health Monitoring and Performance Tuning**](../02-implement-proactive-health-monitoring-and-performance-tuning/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
