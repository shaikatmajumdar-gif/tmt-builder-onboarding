# Monitor Agent Health

> [!NOTE]
>
> Section 4 of 5 · Module [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring) · original page: [Monitor Agent Health](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/monitor-agent-health)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers proactive Agent Health Monitoring for Agentforce agents. Using the story of Alex Wu and the Excursion Booking agent at Coral Cloud Resorts, it shows how to set up alerts on standard and custom metrics, choose thresholds from historical baselines, investigate notifications by drilling into sessions and conversations, and turn findings into targeted fixes. It supports the monitor phase of the agent development lifecycle (ADLC): observe, investigate, improve, then monitor again.

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **3️⃣ Investigate Agent Sessions and Intents**](../03-investigate-agent-sessions-and-intents/README.md) · [↪️ Next **5️⃣ Customize Scores and Measures**](../05-customize-scores-and-measures/README.md)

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

### 1. Why monitor agent health proactively

- Point-in-time analysis is not enough as usage grows. Proactive monitoring moves teams from reactive troubleshooting to an early-warning system.
- Failures can spread quickly. A latency spike at peak booking hours can raise abandonment within minutes, and a jump in errors can affect several subagents before anyone opens a dashboard.
- Agent Health Monitoring detects silent failures in near real time.
- Benefits: catch issues before they become guest-facing incidents, reduce mean time to detection with automated notifications, focus investigations on the exact sessions that triggered concern, prioritize fixes with measurable signals, and build confidence that the agent stays within acceptable service levels.
- It supports the monitor phase of the ADLC: observe, investigate, improve, then monitor again.

### 2. Setting up alerts

- Configure alerts in Agentforce Studio under Observe & Optimize.
- You can monitor standard metrics, such as error rate and interaction duration (latency).
- You can also monitor custom metrics, such as a guest satisfaction rate based on a custom user sentiment score.
- Each alert is tied to a selected standard or custom metric, a specific AI agent, a threshold condition (for example at or above, or at or below), and a threshold value that marks the boundary of acceptable performance.
- When monitored data breaches the threshold, the system sends a notification.

### 3. Baselines, then thresholds

- Review at least 30 days of historical data for the metric.
- Identify the normal operating range.
- Define what is acceptable for guest experience together with business stakeholders.
- Set the threshold where normal variation ends and action should begin.
- Revisit and tune the threshold as agent behavior changes.
- Example: interaction duration normally ranges from 1.8 to 4.6 seconds, and guest services says delays above 5 seconds feel disruptive. Alex sets the threshold at 5 seconds, at or above.
- Alex's two starter alerts are Agent Interaction Duration (speed) and Elevated Error Rate (reliability). Together they cover speed and reliability while reducing noise.

### 4. Investigating a notification

- Step 1, open the notification: in Observe & Optimize | Alerts, open the notification list (it arrives by email or in-app notification) and filter by Metric, for example Agent Interaction Duration. Each notification shows the alert name, the metric or score involved, the agent, and the trigger timestamp. Selecting a triggered alert narrows the scope to the interactions linked to the alert condition.
- Step 2, drill into associated sessions: look for repeated subagent involvement, similar user intents, shared session outcomes (such as abandonment or escalation), and time clustering that suggests incident windows.
- Step 3, open individual conversations: on each session page, check the turn-by-turn exchange, agent response timing, trace details showing where processing slowed or failed, and subagent routing and Agent action execution patterns. This separates symptoms from causes.

### 5. From alert to action

- In the example, the latency alert was concentrated in sessions with the Water Activities Booking subagent, especially during weekend spikes.
- Conversations and traces showed a repeatable pattern. Guests asked for availability and pricing in one request, the subagent invoked several Agent actions in sequence, one retrieval step often timed out, and the delay led to drop-offs.
- Fixes: simplify the subagent's decision path for combined availability-plus-pricing requests, update instructions so the subagent asks one clarifying question before triggering multiple actions, and add fallback behavior when retrieval latency crosses an internal limit.
- Then retest in Agentforce Testing Center, deploy, and keep monitoring the same alerts.
- Result: fewer notifications, stabilized response times, and better weekend booking completion.

### 6. Best practices

- Start with a small, high-value alert set and expand gradually.
- Use historical data plus business thresholds, not guesses.
- Review alert signal quality often and tune thresholds to reduce noisy notifications.
- Pair each alert with a clear owner and a response playbook.
- Investigate sessions and conversations before changing Prompt templates, subagents, or Agent actions.
- Track post-fix metrics to validate that changes improved outcomes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent Health Monitoring | Proactive, automated detection of agent performance problems (such as latency and error spikes) in near real time through alerts and notifications. |
| Alert | A rule tied to a standard or custom metric, a specific agent, a threshold condition, and a threshold value. It sends a notification when the threshold is breached. |
| Threshold | The boundary of acceptable performance, where normal variation ends and action should begin. |
| Standard metric | A built-in measure such as error rate or interaction duration (latency). |
| Custom metric | A measure based on a custom score, such as a guest satisfaction rate derived from a custom user sentiment score. |
| Observe & Optimize | The area of Agentforce Studio where alerts are configured and notifications are reviewed. |
| Baseline | The normal operating range of a metric, found by reviewing at least 30 days of historical data. |
| Mean time to detection | How long it takes to notice an issue. Automated notifications reduce it. |
| ADLC | Agent development lifecycle. Monitoring is its phase of observe, investigate, improve, and monitor again. |
| Agentforce Testing Center | The tool used to retest updated agent behavior before deployment. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why proactive monitoring beats point-in-time analysis.
- [ ] Name where alerts are configured (Agentforce Studio, Observe & Optimize).
- [ ] List the four parts of an alert: metric, agent, threshold condition, threshold value.
- [ ] Give examples of standard and custom metrics.
- [ ] Recall the baseline process, including at least 30 days of history.
- [ ] Describe the three investigation steps: notification, sessions, conversations.
- [ ] Say what a notification contains.
- [ ] Describe how the Water Activities Booking issue was diagnosed and fixed.
- [ ] List the best practices for health monitoring.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What can proactive Agent Health Monitoring enable you to do?

- [ ] A. Review one dashboard at the end of each month.
- [x] **B. Detect error and latency spikes quickly before impact spreads.** ✅
- [ ] C. Replace all testing activities in the ADLC.
- [ ] D. Eliminate the need for session-level analysis.

**Answer:** B

> [!TIP]
>
> **Why:** Automated alerts detect error and latency spikes in near real time, so you can act before the impact spreads. Monthly review is the opposite of proactive. Monitoring doesn't replace testing, and session-level analysis is still needed to find root cause.

### Question 2

What’s the most effective reason to drill into associated sessions from a notification?

- [ ] A. To compare all historical traffic equally
- [x] **B. To isolate interactions tied to the alert breach window** ✅
- [ ] C. To skip trace analysis and save time
- [ ] D. To prioritize only sessions with high volume

**Answer:** B

> [!TIP]
>
> **Why:** Drilling into associated sessions narrows the investigation to the interactions linked to the alert condition. Trace analysis is still used afterward, and the goal is not to compare all traffic or to pick sessions by volume.

### Question 3

Which items does each alert include? Select all that apply.

- [x] **A. A selected standard or custom metric** ✅
- [x] **B. A specific AI agent** ✅
- [x] **C. A threshold condition and threshold value** ✅
- [ ] D. A required Apex trigger

**Answer:** A, B, C

> [!TIP]
>
> **Why:** An alert is tied to a metric, an agent, a threshold condition (such as at or above) and a threshold value. No Apex trigger is required.

### Question 4

How much historical data should you review at minimum before setting a threshold?

- [ ] A. 24 hours
- [ ] B. 7 days
- [x] **C. At least 30 days** ✅
- [ ] D. At least 1 year

**Answer:** C

> [!TIP]
>
> **Why:** The recommended process is to review at least 30 days of historical data to find the normal operating range.

### Question 5

Interaction duration normally ranges from 1.8 to 4.6 seconds, and stakeholders say delays above 5 seconds are disruptive. What threshold fits best?

- [x] **A. 5 seconds, at or above** ✅
- [ ] B. 1.8 seconds, at or below
- [ ] C. 4.6 seconds, at or below
- [ ] D. 0 seconds, at or above

**Answer:** A

> [!TIP]
>
> **Why:** The threshold goes where normal variation ends and the business says action is needed. That is 5 seconds, using at or above. The other options would either fire constantly or not match the problem.

### Question 6

Which are examples of standard metrics you can monitor? Select all that apply.

- [x] **A. Error rate** ✅
- [x] **B. Interaction duration (latency)** ✅
- [ ] C. Guest satisfaction rate based on a custom sentiment score
- [ ] D. Number of Apex classes

**Answer:** A, B

> [!TIP]
>
> **Why:** Error rate and interaction duration are standard metrics. A satisfaction rate based on a custom sentiment score is a custom metric. Apex class count is not an agent health metric.

### Question 7

Which details does an alert notification provide?

- [x] **A. Alert name, metric or score, agent, and trigger timestamp** ✅
- [ ] B. Only the agent's name
- [ ] C. The full fix for the issue
- [ ] D. Billing details for the agent

**Answer:** A

> [!TIP]
>
> **Why:** Notifications give the alert name, the metric or score involved, the agent, and the trigger timestamp.

### Question 8

While reviewing sessions from a latency alert, what patterns should you look for? Select all that apply.

- [x] **A. Repeated subagent involvement** ✅
- [x] **B. Similar user intents** ✅
- [x] **C. Shared outcomes such as abandonment or escalation** ✅
- [x] **D. Time clustering that suggests incident windows** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four help reveal the common cause across the sessions that triggered the alert.

### Question 9

What should you do before changing Prompt templates, subagents, or Agent actions in response to an alert?

- [x] **A. Investigate sessions and conversations first** ✅
- [ ] B. Delete the alert
- [ ] C. Raise the threshold
- [ ] D. Redeploy immediately

**Answer:** A

> [!TIP]
>
> **Why:** Best practice is to investigate sessions and conversations first so changes target the real cause, rather than guessing.

### Question 10

After fixing the Water Activities Booking subagent, what should Alex do next?

- [x] **A. Retest in Agentforce Testing Center, deploy, and keep monitoring the same alerts** ✅
- [ ] B. Remove all alerts
- [ ] C. Stop monitoring because the problem is fixed
- [ ] D. Skip testing and deploy to production

**Answer:** A

> [!TIP]
>
> **Why:** The lifecycle is a loop: retest, deploy, then keep monitoring to confirm the fix improved outcomes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, C |
| 4 | C |
| 5 | A |
| 6 | A, B |
| 7 | A |
| 8 | A, B, C, D |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Monitor Agent Health](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/monitor-agent-health)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **3️⃣ Investigate Agent Sessions and Intents**](../03-investigate-agent-sessions-and-intents/README.md) · [↪️ Next **5️⃣ Customize Scores and Measures**](../05-customize-scores-and-measures/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
