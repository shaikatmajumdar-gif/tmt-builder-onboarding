# Strategic Performance and Operational Excellence

> [!NOTE]
>
> Study guide for the Trailhead module [Strategic Performance and Operational Excellence](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence) · 4 sections · 42 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣9️⃣ Advanced Integration, Security, and Trust**](../39-advanced-integration-security-and-trust/README.md) · [↪️ Next **4️⃣1️⃣ Value Engineering and the Agentic Enterprise Roadmap**](../41-value-engineering-and-the-agentic-enterprise-roadmap/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Monitor Agentforce Observability and Analytics](01-monitor-agentforce-observability-and-analytics/README.md) · 11 questions
   - This unit explains how to monitor Agentforce agents after deployment. Agentforce Observability is the command center that lets you move from reactive troubleshooting to proactive management. You learn the key business metrics (containment rate, average handle time, task success rate, CSAT), the three pillars of observability (Agent Analytics, Agent Optimization, Agent Health Monitoring), and why native observability beats DIY monitoring built from third-party tools. You also see how to enable Agent Analytics in a demo org, a real-world order-tracking pattern, how to quantify ROI with RAG quality, cost metrics, versioning and batch testing, and how to troubleshoot common observability pitfalls.
2. [2️⃣ Implement Proactive Health Monitoring and Performance Tuning](02-implement-proactive-health-monitoring-and-performance-tuning/README.md) · 11 questions
   - This unit explains how to keep Agentforce agents technically healthy and fast. It contrasts reactive troubleshooting with proactive health monitoring. It covers the three health categories (latency, error rate, grounding quality), the core metrics that Session Tracing Data Model (STDM) logs surface in Agentforce Studio, and early-detection alerts. It also covers native resilience features (failover, circuit breaker, delayed parallel retries), tuning practices (Testing Center, Digital Wallet, Agent Script), common pitfalls with their fixes, and tuning levers for grounding, instructions and latency. A financial services example shows how the layers work together to prevent cascade failures.
3. [3️⃣ Validate at Scale with Agentforce Grid](03-validate-at-scale-with-agentforce-grid/README.md) · 10 questions
   - This unit explains why manual testing of Agentforce agents does not scale and how Agentforce Grid fixes that. Agentforce Grid is an AI-native, spreadsheet-like interface. Each row is a test case, and each column is a variable, action, or reasoning step. You can use it to simulate thousands of interactions, test diverse personas, catch regressions early, and compare meaning with LLM-based evaluation. The unit covers the four phases of a Validation Sprint (Prototyping, Refinement, Stress Testing, Optimization) and a healthcare HIPAA example that used 5,000 synthetic interactions. It ends with four troubleshooting fixes: use real customer data, account for latency and load, compare results side by side, and align scores with Expected Behavior.
4. [4️⃣ Understand the Enterprise Scale Agent Development Lifecycle](04-understand-the-enterprise-scale-agent-development-lifecycle/README.md) · 10 questions
   - This unit explains why AI agents need their own lifecycle, the Agent Development Lifecycle (ADLC), instead of the traditional Software Development Lifecycle (SDLC). Traditional code is deterministic, so the same input always gives the same output. AI agents are probabilistic, so their responses can vary with context, retrieved data or model updates. The ADLC replaces one-time deployment with a continuous loop of observability, validation and refinement. It treats every agent as a living product that moves through five stages: Prototype and Review, Build and Ground, Validate and Harden, Deploy and Orchestrate, and Monitor and Refine. Monitoring feeds back into prototyping, which is why the lifecycle is iterative. The unit's learning objective says "four phases", but the body describes five stages. Revise the five stages, because they are what the content teaches.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Monitor Agentforce Observability and Analytics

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

### Implement Proactive Health Monitoring and Performance Tuning

- [ ] I can name the three health categories: latency, error rate, grounding quality.
- [ ] I can explain reactive vs. proactive monitoring, including the 5-minute intervals and the Scale Center link.
- [ ] I can list the three STDM-based metrics in Agentforce Studio.
- [ ] I can explain failover, circuit breaker (60-second window) and delayed parallel retries.
- [ ] I can describe how Testing Center, Digital Wallet and Agent Script help long-term tuning.
- [ ] I can give a fix for each pitfall: alert fatigue, failover flapping, misdiagnosis, compliance risk, and the technical-business gap.
- [ ] I can match low accuracy, wordy behavior and slow responses to the right tuning lever.

### Validate at Scale with Agentforce Grid

- [ ] Name the four limits of manual testing: volume, variety, personas, frequency.
- [ ] Describe Grid's structure: rows are test cases, columns are variables, actions, or reasoning steps.
- [ ] List the four things Grid lets you do: simulate thousands of interactions, test personas, detect regressions, compare semantics.
- [ ] Match each Validation Sprint phase to its activity and goal.
- [ ] Recall the HIPAA example: 5,000 interactions, 3 personas, 47 edge cases, zero exposure after Trust Layer updates.
- [ ] Explain the four troubleshooting fixes: real data, latency assertion plus load tools, side-by-side agent columns, precise Expected Behavior plus human review.

### Understand the Enterprise Scale Agent Development Lifecycle

- [ ] I can contrast deterministic code with probabilistic AI agent behavior.
- [ ] I can explain non-deterministic behavior, gradual quality drift and continuous iteration.
- [ ] I can name the five ADLC stages in order.
- [ ] I know which tools belong to each stage: Agentforce Studio, Data 360, Agentforce Grid, Agent Script, sandboxes and change sets, and observability tools and session logs.
- [ ] I can explain when to replace natural language prompts with Agent Script.
- [ ] I can explain why the lifecycle loops from Monitor and Refine back to Prototype and Review.
- [ ] I know the unit's objective says four phases but the content describes five stages.
- [ ] I remember the August 2026 change to default Agentforce enablement.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Strategic Performance and Operational Excellence](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **3️⃣9️⃣ Advanced Integration, Security, and Trust**](../39-advanced-integration-security-and-trust/README.md) · [↪️ Next **4️⃣1️⃣ Value Engineering and the Agentic Enterprise Roadmap**](../41-value-engineering-and-the-agentic-enterprise-roadmap/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
