# Experiment: Validate Outcomes with the A/B Testing API

> [!NOTE]
>
> Section 7 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Experiment: Validate Outcomes with the A/B Testing API](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/experiment-validate-outcomes-with-the-ab-testing-api)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the experiment phase of the agent development lifecycle (ADLC). After an agent is deployed, the A/B testing API runs different agent versions against each other in real-world scenarios. This produces empirical evidence about which logic performs best. The agent QA lead uses that evidence to choose configurations that maximize resolution rates and customer satisfaction. Verifiable metrics replace subjective opinion. The organization can refine its agents without putting the whole user experience at risk. The unit ends by pointing to the next phase, where the agent supervisor monitors performance in real time.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **6️⃣ Deploy: Move Pilots to Production with Enterprise Quality Gates**](../06-deploy-move-pilots-to-production-with-enterprise-quality-gat/README.md) · [↪️ Next **8️⃣ Observe: Real-Time Production Monitoring with the Agent Supervisor**](../08-observe-real-time-production-monitoring-with-the-agent-super/README.md)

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

- Explain how the A/B testing API is used in the experiment phase to compare different agent versions in real-world scenarios and generate empirical evidence for which logic performs best.
- Articulate why empirical validation replaces subjectivity in AI performance management. It lets the agent QA lead identify configurations that maximize resolution rates and customer satisfaction.

### 2. Prove performance through empirical evidence

- Deployment is not the finish line. It is the beginning of a competition between agent versions.
- The experiment phase uses the A/B testing API to run different versions of an agent against each other in real-world scenarios.
- The unit compares this to a clinical trial for your digital workforce. You gather data to prove which instruction or action works better instead of guessing.
- The goal is that only the most effective logic reaches your customers.

### 3. Maximize ROI with data-driven choices

- By comparing version performance, the agent QA lead can identify which agent configuration maximizes resolution rates or customer satisfaction.
- This removes subjectivity from AI performance and replaces it with verifiable metrics.
- Experiments let the organization refine its strategy without risking the entire user experience.
- The result is a series of small, validated wins that lead to a high-performing agentic enterprise.

### 4. What comes next

- Once the best logic is selected, the work continues. The agent supervisor maintains performance through real-time monitoring when thousands of customers interact with the agent at once.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Experiment phase | The ADLC phase in which different agent versions are compared in real-world scenarios to gather evidence about which performs best. |
| A/B testing API | The API used in the experiment phase to run different agent versions against each other and generate empirical performance data. |
| Empirical evidence | Measured data from real-world use, used instead of assumptions or subjective judgment to decide which logic is best. |
| Agent QA lead | The role that uses experiment results to identify which agent configuration maximizes resolution rates or customer satisfaction. |
| Agent supervisor | The role that maintains agent performance through real-time monitoring. It is covered after the experiment phase. |
| Resolution rate | A metric showing how often the agent resolves customer issues. It is one of the metrics used to compare versions. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what the A/B testing API does in the experiment phase.
- [ ] I can explain the clinical trial analogy.
- [ ] I can name the role that uses experiment results (agent QA lead).
- [ ] I can list the metrics used to compare versions (resolution rates, customer satisfaction).
- [ ] I can explain how experiments limit risk to the user experience.
- [ ] I know the agent supervisor's real-time monitoring comes next.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why does the content compare the experiment phase to a clinical trial for your digital workforce?

- [ ] A. Because the agent supervisor monitors live sessions the way a doctor monitors a patient’s vitals during surgery.
- [ ] B. Because the chief AI officer must obtain regulatory approval before deploying any updated agent version to production.
- [x] **C. Because the A/B resting API generates empirical data to prove which agent version performs better, rather than relying on assumptions or subjective judgment.** ✅
- [ ] D. Because the agent QA lead diagnoses agent failures the way a clinician diagnoses symptoms using lab results.

**Answer:** C

> [!TIP]
>
> **Why:** A clinical trial gathers data to prove what works. The A/B testing API likewise generates empirical data on which agent version performs better instead of relying on guesses. Live monitoring belongs to the agent supervisor in a later phase. Regulatory approval and diagnosing failures are not what the analogy is about.

### Question 2

What specific benefit does the experiment phase provide to an agent QA lead evaluating two competing agent configurations?

- [ ] A. It allows the QA lead to bypass the deploy phase and push the winning version directly to all users simultaneously.
- [ ] B. It generates a complete audit log of all customer conversations so the QA lead can review them for compliance issues.
- [x] **C. It provides verifiable metrics—such as resolution rates and customer satisfaction scores—to identify which configuration performs best without relying on subjectivity.** ✅
- [ ] D. It automatically merges the best elements of both agent versions into a single optimized configuration without human review.

**Answer:** C

> [!TIP]
>
> **Why:** The benefit is verifiable metrics, such as resolution rates and customer satisfaction, that replace subjectivity. The other options describe things the unit does not claim: bypassing deployment, audit logs, or automatic merging.

### Question 3

Which tool does the experiment phase use to compare agent versions?

- [x] **A. The A/B testing API** ✅
- [ ] B. A change set
- [ ] C. The Data Loader
- [ ] D. A flow trigger

**Answer:** A

> [!TIP]
>
> **Why:** The experiment phase uses the A/B testing API to run different agent versions against each other. The other options are not mentioned.

### Question 4

Where are agent versions compared in the experiment phase?

- [ ] A. Only in a developer's head during design
- [x] **B. In real-world scenarios** ✅
- [ ] C. Only in unit tests with mock data
- [ ] D. Only after the agent is retired

**Answer:** B

> [!TIP]
>
> **Why:** The A/B testing API runs versions against each other in real-world scenarios, which is why the evidence is empirical.

### Question 5

Which metrics can the agent QA lead use to pick the best agent configuration?

- [x] **A. Resolution rates** ✅
- [x] **B. Customer satisfaction** ✅
- [ ] C. Number of cookies accepted
- [ ] D. Opinions of the most senior stakeholder

**Answer:** A, B

> [!TIP]
>
> **Why:** Resolution rates and customer satisfaction are the verifiable metrics named in the unit. Cookies are unrelated, and stakeholder opinion is the subjectivity the experiment phase is meant to replace.

### Question 6

What does empirical validation replace in AI performance management?

- [ ] A. Real-time monitoring
- [x] **B. Subjectivity** ✅
- [ ] C. Customer interactions
- [ ] D. Agent versions

**Answer:** B

> [!TIP]
>
> **Why:** Empirical validation removes subjectivity and replaces it with verifiable metrics. Monitoring comes later and is still needed.

### Question 7

How do experiments help the organization refine its strategy?

- [ ] A. By releasing every change to all users at once
- [x] **B. By refining without risking the entire user experience** ✅
- [ ] C. By removing the need for QA roles
- [ ] D. By stopping deployment altogether

**Answer:** B

> [!TIP]
>
> **Why:** Experiments let the organization improve in small validated steps without risking the whole user experience.

### Question 8

According to the unit, what is deployment?

- [ ] A. The finish line
- [x] **B. The beginning of a competition between versions** ✅
- [ ] C. A step that is skipped when testing
- [ ] D. The point where the agent supervisor is no longer needed

**Answer:** B

> [!TIP]
>
> **Why:** The unit says deployment is not the finish line. It is the beginning of a competition, which the A/B testing API runs.

### Question 9

What question does the unit raise at the end, and which role answers it?

- [ ] A. How to write agent instructions, answered by the QA lead
- [x] **B. How to keep watch over the digital workforce with thousands of simultaneous customers, answered by the agent supervisor through real-time monitoring** ✅
- [ ] C. How to price the agent, answered by sales
- [ ] D. How to retire old agents, answered by the admin

**Answer:** B

> [!TIP]
>
> **Why:** The unit leads into the agent supervisor, who maintains performance through real-time monitoring.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A, B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Experiment: Validate Outcomes with the A/B Testing API](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/experiment-validate-outcomes-with-the-ab-testing-api)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **6️⃣ Deploy: Move Pilots to Production with Enterprise Quality Gates**](../06-deploy-move-pilots-to-production-with-enterprise-quality-gat/README.md) · [↪️ Next **8️⃣ Observe: Real-Time Production Monitoring with the Agent Supervisor**](../08-observe-real-time-production-monitoring-with-the-agent-super/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
