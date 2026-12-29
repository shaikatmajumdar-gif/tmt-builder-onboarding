# Agent Analytics and Monitoring

> [!NOTE]
>
> Study guide for the Trailhead module [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring) · 5 sections · 51 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣4️⃣ Agentforce Testing Center**](../54-agentforce-testing-center/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Agent Monitoring](01-get-started-with-agent-monitoring/README.md) · 11 questions
   - This unit introduces Agentforce Monitoring, the set of tools that gives you visibility into how AI agents behave in production. It explains where monitoring fits in the Agent Development Lifecycle (ADLC), how observability differs between the Test and Monitor phases, which categories of metrics are measured, and how agent data is collected and stored in Data 360. It also introduces the Coral Cloud Resorts Excursion Booking agent, which is the running scenario for the rest of the badge. The next unit covers the Agent Analytics dashboards in detail.
2. [2️⃣ Monitor Agent Metrics and Scores](02-monitor-agent-metrics-and-scores/README.md) · 10 questions
   - This unit introduces Agent Analytics in Agentforce Studio. Agent Analytics gives you visualization and drill-down tools to spot trends and patterns across all agent sessions, from granular data to aggregated trends over time. You learn how to open it (Agentforce Studio > Agents > Observe & Optimize > Analytics), how to use the filter bar and dimension tabs (Effectiveness, Usage, Quality Scores, Health, Trust, Voice), and how to use the Performance Insights tab to break results down by subagent, intent or action. The unit closes with a worked example: Alex Wu at Coral Cloud Resorts finds an underperforming Water Activities Booking subagent. Note that the steps are for a production org, not a Trailhead Playground, because Agentforce isn't available there.
3. [3️⃣ Investigate Agent Sessions and Intents](03-investigate-agent-sessions-and-intents/README.md) · 10 questions
   - This unit shows how to use the Sessions & Intents page in Agentforce Studio to drill from aggregate Agent Analytics metrics down to individual agent-user sessions and intents. You learn how to open the page and filter it, how processed and unprocessed sessions differ, how the intent and clustering pipelines work, what each column of the Sessions table means, and how to read a single conversation (chat log, Interaction Summary, and Trace). A Coral Cloud Resorts case study follows Alex as he finds and fixes a knowledge-base problem behind a poorly performing Cancellation & Rescheduling subagent.
4. [4️⃣ Monitor Agent Health](04-monitor-agent-health/README.md) · 10 questions
   - This unit covers proactive Agent Health Monitoring for Agentforce agents. Using the story of Alex Wu and the Excursion Booking agent at Coral Cloud Resorts, it shows how to set up alerts on standard and custom metrics, choose thresholds from historical baselines, investigate notifications by drilling into sessions and conversations, and turn findings into targeted fixes. It supports the monitor phase of the agent development lifecycle (ADLC): observe, investigate, improve, then monitor again.
5. [5️⃣ Customize Scores and Measures](05-customize-scores-and-measures/README.md) · 10 questions
   - This unit covers how to go beyond standard Agent Analytics metrics in Agentforce by customizing scores and measures. Following Alex Wu at Coral Cloud Resorts, you learn the difference between a score (an LLM-produced evaluation of one session or intent, made by a scorer) and a measure (a calculation across many sessions, built in the analytics semantic data model and mapped to a metric on a dashboard). You then walk through planning, creating and activating a custom Guest Sentiment scorer in Agentforce Studio, using the results in Sessions & Intents, and the high-level idea of building a Guest Satisfaction custom measure on top of the scorer. These steps can't be followed in a Trailhead Playground.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Agent Monitoring

- [ ] I can describe Agent Analytics and Sessions & Intents and how they differ.
- [ ] I can list the five ADLC phases and say what happens in Ideate.
- [ ] I can explain how observability differs in Test and Monitor phases.
- [ ] I can name the seven measurement categories with an example of each.
- [ ] I can list what must be enabled to collect agent data and where data is stored.
- [ ] I can distinguish session tracing, audit and feedback data, and Trust Layer scores.
- [ ] I can state the goals for the Coral Cloud Excursion Booking agent.

### Monitor Agent Metrics and Scores

- [ ] I can navigate to Analytics under Observe & Optimize in Agentforce Studio.
- [ ] I can say what Sessions & Intents is for.
- [ ] I can name the filter bar options: agent, time window, channel and modality.
- [ ] I can define the six Effectiveness metrics and the four session outcomes.
- [ ] I can describe the Usage metrics, including session versus interaction.
- [ ] I can give the scales and meaning of the Quality Scores.
- [ ] I know which Setup features Quality and Trust metrics require.
- [ ] I can list the Health, Trust and Voice metrics.
- [ ] I can use Performance Insights to compare subagents, intents or actions.
- [ ] I can explain how User Satisfaction appears in the Employee Agent dashboard.
- [ ] I can retell Alex's investigation and its conclusions.

### Investigate Agent Sessions and Intents

- [ ] I can navigate to Sessions & Intents (Agentforce Studio > Agents > Observe & Optimize).
- [ ] I can explain the difference between Processed and Unprocessed Sessions.
- [ ] I can describe the Intent Pipeline (4-5 hours after close) and Clustering Pipeline (weekly, needs at least 10 similar intents).
- [ ] I can list the Sessions table columns and what each means.
- [ ] I know email sessions in real time are not reflected in the table.
- [ ] I can describe the chat log left panel and voice transcript with audio player.
- [ ] I can list Interaction Summary fields and say why Quality Score Reasoning matters.
- [ ] I can explain what the Trace tab shows and how to use it to debug.
- [ ] I can retell Alex's case: diagnosis, root cause, fixes, and results.

### Monitor Agent Health

- [ ] Explain why proactive monitoring beats point-in-time analysis.
- [ ] Name where alerts are configured (Agentforce Studio, Observe & Optimize).
- [ ] List the four parts of an alert: metric, agent, threshold condition, threshold value.
- [ ] Give examples of standard and custom metrics.
- [ ] Recall the baseline process, including at least 30 days of history.
- [ ] Describe the three investigation steps: notification, sessions, conversations.
- [ ] Say what a notification contains.
- [ ] Describe how the Water Activities Booking issue was diagnosed and fixed.
- [ ] List the best practices for health monitoring.

### Customize Scores and Measures

- [ ] Define score, scorer and measure, and explain how they differ in level, creation method and where they appear.
- [ ] Name the three standard scorers and explain that you can edit or clone them.
- [ ] List predefined vs. free-form scorer output types.
- [ ] Recall the planning choices for a scorer: output type, rating meaning, pass threshold, explanation.
- [ ] Describe the path: Agentforce Studio > Sessions & Intents > agent > Actions > Create an AI Scorer.
- [ ] Remember the Number settings (Min 1, Max 5, Step 1) and why not to use 0-1.
- [ ] Know the required Input Data merge field for the transcript.
- [ ] Know that activation involves a draft save, a session sampling percentage (1-100), and only affects future sessions.
- [ ] Recall limits: runs after session end, Salesforce absorbs LLM cost, 50,000 scoring requests per day per org.
- [ ] Explain how to use scores in Sessions & Intents (filter, spot patterns, open details, refine instructions).
- [ ] Describe the high-level custom measure flow: semantic data model measure, mapped to a metric, added to a dashboard, with alerts possible.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣4️⃣ Agentforce Testing Center**](../54-agentforce-testing-center/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
