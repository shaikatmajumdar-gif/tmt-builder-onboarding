# Implement Proactive Health Monitoring and Performance Tuning

> [!NOTE]
>
> Section 2 of 4 · Module [Strategic Performance and Operational Excellence](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence) · original page: [Implement Proactive Health Monitoring and Performance Tuning](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/implement-proactive-health-monitoring-and-performance-tuning)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to keep Agentforce agents technically healthy and fast. It contrasts reactive troubleshooting with proactive health monitoring. It covers the three health categories (latency, error rate, grounding quality), the core metrics that Session Tracing Data Model (STDM) logs surface in Agentforce Studio, and early-detection alerts. It also covers native resilience features (failover, circuit breaker, delayed parallel retries), tuning practices (Testing Center, Digital Wallet, Agent Script), common pitfalls with their fixes, and tuning levers for grounding, instructions and latency. A financial services example shows how the layers work together to prevent cascade failures.

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [⬅️ Previous **1️⃣ Monitor Agentforce Observability and Analytics**](../01-monitor-agentforce-observability-and-analytics/README.md) · [↪️ Next **3️⃣ Validate at Scale with Agentforce Grid**](../03-validate-at-scale-with-agentforce-grid/README.md)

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

### 1. Maintain Agent Health

- A healthy agent is reliable, fast and accurate. Proactive health monitoring focuses on the technical stability of the agentic system, the 'under the hood' performance. Analytics tracks business outcomes.
- Latency is the time the agent takes to respond. Long waits lead to poor user satisfaction.
- Error rate is the frequency of technical failures, such as timed-out API calls or LLM connection issues.
- Grounding quality is how often the agent successfully finds the correct information in your data sources.

### 2. Reactive vs. proactive monitoring

- Reactive: you rely on lagging indicators, such as a spike in support tickets or a daily analytics report that arrives hours after a failure. The result is degraded service and frustrated users.
- Proactive: you use Agentforce 360 and Data 360 to track agent health in real time.
- Granular tracking: metrics are monitored in 5-minute intervals.
- Instant alerts: if an API fails, the anomaly is detected and an alert fires within minutes.
- Direct investigation: the operations team gets a link to investigate the exact failure in Salesforce Scale Center, so they can fix it before a widespread outage.

### 3. Core operational metrics and STDM

- The Session Tracing Data Model (STDM) in Data 360 captures turn-by-turn logs. These logs surface three key metrics in Agentforce Studio.
- Agent Error Rate: the percentage of agent responses that fail, including both action errors and model errors. It detects technical breakdowns.
- Average Interaction Latency: the time from a user's request to the agent's response. It pinpoints bottlenecks in complex workflows or external API calls.
- Escalation Rate: how often the agent hands a session off to a human. It identifies knowledge gaps and helps measure ROI.

### 4. Real-world pattern: financial services firm

- Challenge: a wealth management firm's agent relied on a single LLM. During high market volatility the primary model slowed and returned intermittent errors, and with no fallback, hundreds of client interactions could have stalled.
- Model gateway failover automatically switches to a backup LLM (for example OpenAI to Azure OpenAI) if the primary fails or returns errors.
- Parallel retries trigger a second callout if the first stalls. The two race and the agent uses whichever returns first.
- Intelligent thresholds: alerts configured at 5-minute intervals notify operations if latency or error rates exceed normal limits.
- Result: no client outages. Operations detected model-level anomalies within minutes and used STDM logs to investigate and tune without a fire drill.

### 5. Alerts for early detection

- Do not wait for users to report issues. Set automated alerts that fire when performance drops below a threshold.
- Example: alert if average response time exceeds 5 seconds for more than 10 consecutive turns. This lets the technical team investigate integration issues or slow database queries immediately.

### 6. Tuning for long-term performance

- Native failover: Agentforce automatically reroutes traffic to an equivalent backup model, such as Azure OpenAI, if your primary provider has an outage. You don't need custom routing.
- Circuit breaker: if a large portion of traffic fails within a 60-second window, the built-in circuit breaker shifts all traffic to the backup model automatically.
- Delayed parallel retries: if an LLM request stalls, a second parallel request is triggered and the first response wins. This combats latency.
- Prevent agent drift: use Agentforce Testing Center to run batch tests before and after major configuration changes. This catches subtle behavioral changes.
- Manage costs: the Digital Wallet is a free tool to monitor Data 360 and credit consumption, keeping ingestion, storage and reasoning costs aligned with business value.

### 7. Resolve technical debt with Agent Script

- If an agent produces unpredictable outcomes because its natural language instructions are too complex, move that logic into Agent Script.
- Predictable control: conditional logic in a script gives a clear execution path.
- Efficiency: it reduces the computational load on the LLM and improves response accuracy.

### 8. Troubleshooting tuning pitfalls

- Alert fatigue: if the team gets dozens of alerts that resolve themselves in minutes, thresholds are too strict. Switch from static thresholds (such as latency over 2 seconds) to deviation-based thresholds (such as latency over 150% of baseline for 5 minutes).
- Unstable failover: rapid switching between primary and secondary models causes inconsistent behavior. Add a stabilization period, such as requiring the primary to stay stable for 10 minutes before rolling back.
- Misdiagnosed root cause: a report may blame knowledge retrieval when the real issue is a slow API call. Manually review STDM logs and compare timing data for each step.
- Compliance risk from automated fixes: for sensitive remediation actions, such as republishing a Knowledge article under legal review, add manual human approval gates.
- Technical vs. business gap: an agent can be fast and reliable yet give wrong answers. Supplement latency and uptime with business metrics such as CSAT and NPS.

### 9. Performance tuning techniques

- Optimize grounding: if accuracy is low, check Data Graphs. Make sure the agent has the right context and the data is structured correctly.
- Refine instructions: if the agent is too wordy or skips steps, update the Agent Script using clear, imperative language.
- Monitor latency: if responses are slow, identify which external MCP servers or APIs cause the delay. Optimize those systems or adjust timeout settings.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Proactive health monitoring | Real-time tracking of an agent's technical stability so that issues are caught and fixed before customers are affected. |
| Latency | The time the agent takes to respond to a request. |
| Error rate | The frequency or percentage of technical failures, including action and model errors. |
| Grounding quality | How often the agent finds the correct information in your data sources. |
| Session Tracing Data Model (STDM) | A Data 360 model that captures turn-by-turn logs of agent sessions and surfaces health metrics in Agentforce Studio. |
| Escalation Rate | How often an agent hands a session to a human. It signals knowledge gaps and helps measure ROI. |
| Model gateway failover | Automatic switching to a backup LLM, such as OpenAI to Azure OpenAI, when the primary model fails. |
| Circuit breaker | A built-in feature that shifts all traffic to the backup model if a large portion of traffic fails in a 60-second window. |
| Delayed parallel retries | Triggering a second parallel LLM request when the first stalls, and using whichever responds first. |
| Agent drift | Gradual degradation or subtle behavior change in an agent over time. Batch tests in Agentforce Testing Center help prevent it. |
| Digital Wallet | A free tool for monitoring Data 360 and credit consumption and costs. |
| Agent Script | A scripting approach that puts conditional logic in a clear execution path, reducing LLM load and unpredictability. |
| Deviation-based threshold | An alert threshold relative to a baseline (such as 150% of baseline for 5 minutes) rather than a fixed value. It reduces alert fatigue. |
| Stabilization period | A required time of primary-model stability (such as 10 minutes) before rolling back from the backup model. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three health categories: latency, error rate, grounding quality.
- [ ] I can explain reactive vs. proactive monitoring, including the 5-minute intervals and the Scale Center link.
- [ ] I can list the three STDM-based metrics in Agentforce Studio.
- [ ] I can explain failover, circuit breaker (60-second window) and delayed parallel retries.
- [ ] I can describe how Testing Center, Digital Wallet and Agent Script help long-term tuning.
- [ ] I can give a fix for each pitfall: alert fatigue, failover flapping, misdiagnosis, compliance risk, and the technical-business gap.
- [ ] I can match low accuracy, wordy behavior and slow responses to the right tuning lever.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which metric is most critical for identifying that an agent requires additional training or updated Knowledge articles?

- [ ] A. The font size of the response.
- [x] **B. The Escalation Rate to human agents combined with RAG Quality Analysis.** ✅
- [ ] C. The physical location of the server.
- [ ] D. The number of variables in the Agent Script.

**Answer:** B

> [!TIP]
>
> **Why:** A high escalation rate shows the agent is handing off sessions to humans, which signals knowledge gaps. Pairing it with RAG quality analysis shows whether retrieval and knowledge content are the cause. Font size, server location and variable count don't indicate knowledge gaps.

### Question 2

An architect is hardening an Agentforce implementation to handle potential LLM provider outages during peak hours. Which native feature should be utilized to automatically shift all traffic to a backup model if a high percentage of requests fail within a specific 60-second window?

- [ ] A. Parallel Retries
- [x] **B. Circuit Breaker** ✅
- [ ] C. Session Tracing Data Model (STDM)
- [ ] D. Digital Wallet Monitoring

**Answer:** B

> [!TIP]
>
> **Why:** The circuit breaker shifts all traffic to the backup model when a large portion fails within 60 seconds. Parallel retries address stalled requests (latency). STDM provides logs. Digital Wallet tracks costs and consumption.

### Question 3

Which three categories of health should you monitor for an agent?

- [x] **A. Latency, error rate and grounding quality** ✅
- [ ] B. CSAT, NPS and revenue
- [ ] C. Storage, licenses and user count
- [ ] D. Font, tone and length

**Answer:** A

> [!TIP]
>
> **Why:** The unit names latency, error rate and grounding quality as the technical health categories. CSAT and NPS are business metrics that supplement them.

### Question 4

Which are the three key metrics surfaced in Agentforce Studio from STDM logs?

- [x] **A. Agent Error Rate, Average Interaction Latency, Escalation Rate** ✅
- [ ] B. CSAT, NPS, Digital Wallet credits
- [ ] C. Token count, prompt length, model size
- [ ] D. Uptime, bandwidth, disk usage

**Answer:** A

> [!TIP]
>
> **Why:** STDM turn-by-turn logs surface Agent Error Rate, Average Interaction Latency and Escalation Rate.

### Question 5

How do delayed parallel retries reduce latency?

- [ ] A. They cache every answer permanently.
- [x] **B. They send a second parallel request if the first stalls and use whichever returns first.** ✅
- [ ] C. They reject slow requests and end the session.
- [ ] D. They switch permanently to a cheaper model.

**Answer:** B

> [!TIP]
>
> **Why:** If the LLM request stalls, a second request is sent in parallel. The two race and the first response is used.

### Question 6

Your team receives dozens of alerts that resolve themselves within minutes. What is the best fix?

- [ ] A. Disable all alerts.
- [x] **B. Use deviation-based thresholds, such as latency above 150% of baseline for 5 minutes.** ✅
- [ ] C. Use a lower static threshold, such as 1 second.
- [ ] D. Check metrics once a day.

**Answer:** B

> [!TIP]
>
> **Why:** Alert fatigue means thresholds are too strict. Deviation-based thresholds relative to a baseline reduce noisy alerts. Lower static thresholds would make it worse, and daily checks return to reactive monitoring.

### Question 7

The system rapidly flips between the primary and backup models, causing inconsistent user experiences. What should you implement?

- [x] **A. A stabilization period before rolling back to the primary model.** ✅
- [ ] B. A second backup model.
- [ ] C. A shorter alert interval.
- [ ] D. More Agent Script variables.

**Answer:** A

> [!TIP]
>
> **Why:** Requiring the primary model to stay stable for a set time (such as 10 minutes) before rollback prevents flapping.

### Question 8

A health report blames knowledge retrieval for slow responses. What should you do to find the true cause?

- [ ] A. Accept the report and rebuild the Data Graph.
- [x] **B. Manually review STDM logs and compare timing data for each step.** ✅
- [ ] C. Increase the circuit breaker window.
- [ ] D. Check Digital Wallet.

**Answer:** B

> [!TIP]
>
> **Why:** Reports can misdiagnose. Per-step timing in STDM logs may reveal that a slow API call is the real bottleneck.

### Question 9

Which are good practices for tuning and protecting agent performance over time? (Select all that apply.)

- [x] **A. Run batch tests in Agentforce Testing Center before and after major configuration changes.** ✅
- [x] **B. Add human approval gates for sensitive automated remediation actions.** ✅
- [ ] C. Rely only on technical metrics such as latency and uptime.
- [x] **D. Move overly complex natural language logic into Agent Script.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Batch testing prevents drift, approval gates avoid compliance issues, and Agent Script gives predictable control. Relying only on technical metrics misses incorrect answers, so you should add business metrics like CSAT and NPS.

### Question 10

An agent is fast and reliable, yet customers complain about incorrect answers. What does the unit recommend?

- [ ] A. Ignore complaints since health metrics are green.
- [x] **B. Supplement technical health metrics with business metrics such as CSAT and NPS.** ✅
- [ ] C. Raise the latency threshold.
- [ ] D. Remove all alerts.

**Answer:** B

> [!TIP]
>
> **Why:** A technically healthy agent can still give wrong answers. CSAT and NPS align technical and business views.

### Question 11

Which tool helps you keep Data 360 and reasoning credit consumption aligned with business value?

- [x] **A. Digital Wallet** ✅
- [ ] B. Circuit Breaker
- [ ] C. Scale Center
- [ ] D. Data Graphs

**Answer:** A

> [!TIP]
>
> **Why:** Digital Wallet is a free tool for monitoring Data 360 and credit consumption. The others handle failover, investigation and grounding.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A, B, D |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Implement Proactive Health Monitoring and Performance Tuning](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/implement-proactive-health-monitoring-and-performance-tuning)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [⬅️ Previous **1️⃣ Monitor Agentforce Observability and Analytics**](../01-monitor-agentforce-observability-and-analytics/README.md) · [↪️ Next **3️⃣ Validate at Scale with Agentforce Grid**](../03-validate-at-scale-with-agentforce-grid/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
