# Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati

> [!NOTE]
>
> Section 9 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/control-and-orchestrate-use-the-continuous-improvement-flywheel-with-ai-operati)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the final phase of the agent development lifecycle (ADLC): control and orchestrate. It is the long-term destination that wraps around the whole cycle, with governance running throughout to keep agents secure, trusted, compliant, and high quality. You'll learn how real-world data from the observe phase feeds back into plan and build to form a continuous improvement flywheel. You'll also learn how the experiment phase validates changes with the A/B Testing API, how AI operations leaders (such as the chief AI officer) redefine success criteria and prioritize the next subagents or actions, and how Agent Fabric and the Agent2Agent (A2A) protocol let specialized agents work as one governed team. The unit ends with a table of phases, core tools, and responsible roles.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **8️⃣ Observe: Real-Time Production Monitoring with the Agent Supervisor**](../08-observe-real-time-production-monitoring-with-the-agent-super/README.md)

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

### 1. Turn production data into future performance

- Control and orchestrate is where the lifecycle comes full circle to drive long-term value. It is not a one-time launch.
- The team uses real-world data from the observe phase to fuel the next generation of the agent.
- This creates a continuous improvement flywheel: every customer interaction makes the system smarter.
- The agent evolves alongside business needs and customer expectations instead of sitting still.
- Governance runs throughout the cycle. It ensures agents are secure, trusted, compliant, and high quality.

### 2. Validate improvements with the experiment phase

- Before committing to a full iteration, the experiment phase proves that changes actually improve results.
- It uses the A/B Testing API to compare a new agent version against the current production version.
- The unit compares this to a clinical trial for your digital workforce. You gather empirical evidence instead of guessing that a new instruction works.
- The agent QA lead runs these controlled experiments and identifies the version that maximizes resolution rates or customer satisfaction.
- Only the most effective updates reach customers. This builds a culture of continuous optimization.

### 3. Lead the evolution with AI operations leaders

- The chief AI officer and other operations leaders use production insights to redefine success criteria and identify new automation opportunities.
- They look at the delta between current performance and business goals to prioritize the next set of subagents or actions.
- This phase bridges technical maintenance and strategic growth. It turns the agent from a static tool into a living part of the enterprise that scales with every cycle.

### 4. Close the feedback loop for permanent gains

- Observations are fed back into the plan and build phases. This eliminates recurring friction points.
- The structured loop prevents the agent from making the same mistake twice.
- The organization moves from reactive fixes to proactive, constant optimization.
- This is how a single pilot grows into a sophisticated agentic workforce.

### 5. Orchestrate the workforce with Agent Fabric

- Agent Fabric and the Agent2Agent (A2A) protocol let multiple specialized agents collaborate on complex, cross-departmental tasks.
- The orchestration layer makes separate sales, service, and marketing agents work as a unified, governed team rather than isolated silos.
- The ADLC gives the structure to move from prototypes to production. Clear ownership across all phases produces reliable business assets.

### 6. Phases, tools, and roles

- Design: Salesforce catalog and setup with Agentforce. Role: agent builder.
- Plan: define measurable success criteria. Role: chief AI officer.
- Build: Agent Script and the deterministic sandwich. Role: agent builder.
- Test: scenario mapping and edge case validation. Role: agent tester.
- Evaluate: custom scoring evals for judgment accuracy. Role: agent QA lead.
- Deploy: experience layer (AXL) multi-surface rendering. Role: agent QA lead.
- Experiment: A/B testing API empirical validation. Role: agent QA lead.
- Observe: session trace OTel API transparency. Role: agent supervisor.
- Control and orchestrate: Agent Fabric multi-agent orchestration. Role: AI operations leaders.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Control and orchestrate | The final ADLC phase. It wraps around the whole cycle, feeds observe data back into plan and build, and coordinates multiple agents under governance. |
| Continuous improvement flywheel | The loop in which real-world production data improves each new generation of the agent, so every interaction makes the system smarter. |
| Experiment phase | The phase that uses the A/B Testing API to compare a new agent version with the current production version and gather empirical evidence. |
| A/B Testing API | The tool used in the experiment phase to compare agent versions, for example on resolution rates or customer satisfaction. |
| AI operations leaders | Leaders such as the chief AI officer who use production insights to redefine success criteria and prioritize the next subagents or actions. |
| Agent Fabric | The orchestration layer used with the A2A protocol so that specialized agents work as a unified, governed team. |
| Agent2Agent (A2A) protocol | The protocol that lets multiple specialized agents collaborate on cross-departmental tasks. |
| Agent QA lead | The role responsible for evaluate, deploy, and experiment, including running A/B experiments. |
| Agent supervisor | The role responsible for the observe phase, using session trace OTel API transparency. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why control and orchestrate is the long-term destination that wraps around the whole cycle, with governance throughout.
- [ ] Describe how observe data feeds back into plan and build to form the flywheel.
- [ ] State what the experiment phase does and which API it uses (A/B Testing API).
- [ ] Name the role that runs experiments (agent QA lead).
- [ ] Explain how AI operations leaders use production insights to redefine success criteria and prioritize subagents or actions.
- [ ] Explain what Agent Fabric and A2A enable (unified, governed multi-agent collaboration).
- [ ] Recall the ADLC table: phase, core tool or action, and responsible role for all nine phases.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does the control and orchestrate phase use data from the observe phase to create a continuous improvement flywheel?

- [ ] A. It archives all observe phase session logs and uses them to train a new foundational model from scratch.
- [ ] B. It routes all flagged interactions to a human team for manual review before any agent updates are approved.
- [x] **C. It feeds real-world performance insights back into the plan and build phases, allowing AI operations leaders to redefine success criteria and prioritize the next set of subagents or actions.** ✅
- [ ] D. It automatically deploys the best-performing agent version from the experiment phase without requiring QA lead sign-off.

**Answer:** C

> [!TIP]
>
> **Why:** The flywheel works by feeding observe-phase insights back into plan and build, so leaders can redefine success criteria and prioritize the next subagents or actions. The unit doesn't describe training a new model from scratch, mandatory manual review of every flagged interaction, or auto-deploying without the QA lead.

### Question 2

How do Agent Fabric and the A2A protocol function within the control and orchestrate phase?

- [ ] A. They replace the agent builder’s role by autonomously writing new subagent instructions based on production performance data.
- [ ] B. They restrict the orchestration scope to agents built within the same Salesforce org to ensure governance and compliance.
- [x] **C. They enable multiple specialized agents—across sales, service, and marketing—to collaborate as a unified, governed team rather than operating as isolated silos.** ✅
- [ ] D. They generate a compliance report for the chief AI officer documenting every agent decision made during the observe phase.

**Answer:** C

> [!TIP]
>
> **Why:** Agent Fabric with A2A is an orchestration layer for multi-agent collaboration as a governed team. It doesn't replace the builder, limit scope to one org, or produce compliance reports.

### Question 3

Which tool does the experiment phase use to compare a new agent version with the current production version?

- [ ] A. Session trace OTel API
- [x] **B. A/B Testing API** ✅
- [ ] C. Experience layer (AXL)
- [ ] D. Agent Script

**Answer:** B

> [!TIP]
>
> **Why:** The experiment phase uses the A/B Testing API for empirical validation. The OTel API belongs to observe, AXL to deploy, and Agent Script to build.

### Question 4

Who is responsible for the control and orchestrate phase according to the lifecycle table?

- [ ] A. Agent tester
- [ ] B. Agent supervisor
- [x] **C. AI operations leaders** ✅
- [ ] D. Agent builder

**Answer:** C

> [!TIP]
>
> **Why:** The table assigns control and orchestrate, with Agent Fabric multi-agent orchestration, to AI operations leaders.

### Question 5

Which statements about the experiment phase are true? (Select all that apply.)

- [x] **A. It works like a clinical trial that gathers empirical evidence.** ✅
- [x] **B. It lets the agent QA lead identify the version that maximizes resolution rates or customer satisfaction.** ✅
- [ ] C. It replaces the need for production data from the observe phase.
- [x] **D. It ensures only the most effective updates reach customers.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The experiment phase gathers empirical evidence through controlled tests and picks the best version. It doesn't replace observe data, which is what drives the flywheel.

### Question 6

What do AI operations leaders look at when prioritizing the next subagents or actions?

- [x] **A. The delta between current performance and business goals** ✅
- [ ] B. Only the number of agents already deployed
- [ ] C. The syntax of Agent Script files
- [ ] D. The cookie preferences of end users

**Answer:** A

> [!TIP]
>
> **Why:** Leaders compare current performance with business goals to decide what to automate or build next.

### Question 7

What is the main benefit of closing the feedback loop into plan and build?

- [ ] A. It removes the need for governance.
- [x] **B. It prevents the agent from making the same mistake twice and shifts the team from reactive fixes to proactive optimization.** ✅
- [ ] C. It guarantees the agent never needs another iteration.
- [ ] D. It limits the agent to a single pilot use case.

**Answer:** B

> [!TIP]
>
> **Why:** Feeding observations back eliminates recurring friction points and supports constant optimization. Governance still runs throughout, and the cycle continues.

### Question 8

Which pairing of phase and responsible role is correct?

- [ ] A. Plan – Agent tester
- [x] **B. Observe – Agent supervisor** ✅
- [ ] C. Test – Chief AI officer
- [ ] D. Build – Agent QA lead

**Answer:** B

> [!TIP]
>
> **Why:** Observe belongs to the agent supervisor. Plan belongs to the chief AI officer, test to the agent tester, and build to the agent builder.

### Question 9

What does the orchestration layer prevent when sales, service, and marketing agents work together?

- [ ] A. Any cross-department collaboration
- [x] **B. Isolated silos, because the agents work as a unified, governed team** ✅
- [ ] C. The use of the A2A protocol
- [ ] D. The need for measurable success criteria

**Answer:** B

> [!TIP]
>
> **Why:** Agent Fabric and A2A let separate specialized agents collaborate on cross-departmental tasks as one governed team instead of silos.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, B, D |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/control-and-orchestrate-use-the-continuous-improvement-flywheel-with-ai-operati)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **8️⃣ Observe: Real-Time Production Monitoring with the Agent Supervisor**](../08-observe-real-time-production-monitoring-with-the-agent-super/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
