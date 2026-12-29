# The Distinct Phases and Roles of the ADLC

> [!NOTE]
>
> Study guide for the Trailhead module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · 9 sections · 81 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣4️⃣ The Strategic Value of the Agent Development Lifecycle**](../24-the-strategic-value-of-the-agent-development-lifecycle/README.md) · [↪️ Next **2️⃣6️⃣ Executing the ADLC with the Unified Agentforce Studio Toolchain**](../26-executing-the-adlc-with-the-unified-agentforce-studio-toolch/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Design: Map Metadata with the Salesforce Catalog](01-design-map-metadata-with-the-salesforce-catalog/README.md) · 9 questions
   - This unit covers the design phase of the agent development lifecycle (ADLC). In design, the Agent builder uses the Salesforce catalog to map the available metadata and authoritative data sources before any goals or success criteria are set. Setup with Agentforce speeds this up. It uses natural language to suggest the metadata and actions needed, based on business intent. The aim is an agent that is grounded in authoritative context and built on proven business logic from day one. The unit takes about 5 minutes.
2. [2️⃣ Plan: Define Measurable Success Criteria with the Chief AI Officer](02-plan-define-measurable-success-criteria-with-the-chief-ai-of/README.md) · 9 questions
   - This unit covers the plan phase of the Agent Development Lifecycle (ADLC). In this phase a business defines what the agent is for and which measurable business outcomes it must drive. The chief AI officer translates executive strategy into measurable agent outcomes. The team then uses scenario mapping to set the agent's boundaries and produce clear requirements for the build phase. Finally, the team uses the Salesforce catalog to identify the data, metadata, prebuilt subagents and actions the agent needs. The aim is to avoid building an agent that is impressive in a vacuum but useless in a real workflow.
3. [3️⃣ Build: Translate Business Objectives into Reality with the Agent Builder](03-build-translate-business-objectives-into-reality-with-the-ag/README.md) · 9 questions
   - This unit covers the build phase of the Agent Development Lifecycle (ADLC). The agent builder turns the strategic blueprint into a working agent. Instead of coaxing a large language model (LLM) with clever wording, the builder uses deterministic logic written in Agent Script. This produces the deterministic sandwich architecture. The builder also uses context engineering: subagents, actions and instructions, grounded in Salesforce metadata and RAG. These give the agent precise boundaries. The unit ends by pointing to the next phase, where the agent tester looks for failures before customers use the agent.
4. [4️⃣ Test: Validate Edge Cases and Scenario Reliability with the Agent Tester](04-test-validate-edge-cases-and-scenario-reliability-with-the-a/README.md) · 9 questions
   - This unit covers the test phase of the Agent Development Lifecycle (ADLC) and the role of the agent tester. The tester acts like a simulator instructor: they go beyond simple happy-path conversations to create the edge cases and messy scenarios where a subagent might lose its way. Doing this before real-world contact confirms the agent follows its instructions and actions, avoids hallucinations, and keeps the deterministic logic the builder implemented intact under pressure. Because Agentforce runs on a unified platform, the tester can check how different subagents interact without stitching together fragmented tools. The unit takes about 5 minutes and ends by pointing to the next step, where the agent QA lead diagnoses subtle quality flaws that automated tests might miss.
5. [5️⃣ Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead](05-evaluate-diagnose-pre-production-quality-issues-with-the-age/README.md) · 9 questions
   - This unit covers the evaluate phase of the Agent Development Lifecycle (ADLC) and the role of the agent QA lead. The QA lead diagnoses quality issues while the agent is still in preproduction. These are issues where an answer is technically correct but misses the intended tone, context or business standard. You will learn how accuracy differs from effectiveness, how custom scoring evals turn a subjective vibe check into a verifiable score, and how the QA lead hunts for hallucinations and logic gaps and works with the agent builder to fix instructions. The unit takes about 5 minutes.
6. [6️⃣ Deploy: Move Pilots to Production with Enterprise Quality Gates](06-deploy-move-pilots-to-production-with-enterprise-quality-gat/README.md) · 9 questions
   - This unit covers the deploy phase of the Agent Development Lifecycle (ADLC). Deploy is the formal move from a controlled sandbox or lab environment to live production, where the agent meets real customers. The unit explains three ideas. First, enterprise quality gates are the sign-off checks, led by the agent QA lead, that stop underperforming agents from reaching customers. Second, Agentforce is a unified platform, so the exact agent that was tested and evaluated is the one that goes live. Third, the Agentforce Experience Layer (AXL) UI service lets the agent builder define rich interactive components once and render them natively across Slack, Teams, WhatsApp, and mobile apps. The unit ends by pointing to the next phase, where the agent supervisor monitors the live system in real time.
7. [7️⃣ Experiment: Validate Outcomes with the A/B Testing API](07-experiment-validate-outcomes-with-the-a-b-testing-api/README.md) · 9 questions
   - This unit covers the experiment phase of the agent development lifecycle (ADLC). After an agent is deployed, the A/B testing API runs different agent versions against each other in real-world scenarios. This produces empirical evidence about which logic performs best. The agent QA lead uses that evidence to choose configurations that maximize resolution rates and customer satisfaction. Verifiable metrics replace subjective opinion. The organization can refine its agents without putting the whole user experience at risk. The unit ends by pointing to the next phase, where the agent supervisor monitors performance in real time.
8. [8️⃣ Observe: Real-Time Production Monitoring with the Agent Supervisor](08-observe-real-time-production-monitoring-with-the-agent-super/README.md) · 9 questions
   - This unit covers the observe phase of the Agent Development Lifecycle (ADLC) and the role of the agent supervisor. After an agent goes live, the work shifts from building to constant oversight. The supervisor acts like a digital floor manager who monitors live performance, catches operational drift, uses session tracing to see how a subagent reached a conclusion, exports reasoning logs through the session trace OTel API to tools such as Datadog or Splunk, and keeps humans in the loop when the agent meets situations it wasn't trained for. The unit takes about 5 minutes and leads into the control and orchestrate phase.
9. [9️⃣ Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati](09-control-and-orchestrate-use-the-continuous-improvement-flywh/README.md) · 9 questions
   - This unit covers the final phase of the agent development lifecycle (ADLC): control and orchestrate. It is the long-term destination that wraps around the whole cycle, with governance running throughout to keep agents secure, trusted, compliant, and high quality. You'll learn how real-world data from the observe phase feeds back into plan and build to form a continuous improvement flywheel. You'll also learn how the experiment phase validates changes with the A/B Testing API, how AI operations leaders (such as the chief AI officer) redefine success criteria and prioritize the next subagents or actions, and how Agent Fabric and the Agent2Agent (A2A) protocol let specialized agents work as one governed team. The unit ends with a table of phases, core tools, and responsible roles.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Design: Map Metadata with the Salesforce Catalog

- [ ] State that design comes before goals and uses the Salesforce catalog to map metadata and authoritative data sources.
- [ ] Recall the architect-surveying-the-land analogy.
- [ ] Explain why reusing existing subagents and actions in the catalog beats starting from a blank slate.
- [ ] Describe how Setup with Agentforce uses natural language, business intent and industry to suggest metadata, actions and data connections.
- [ ] Remember that manual mapping used to take weeks or months.
- [ ] Explain why design leads into planning and goal definition.

### Plan: Define Measurable Success Criteria with the Chief AI Officer

- [ ] I can explain why the plan phase prevents building a science project instead of a business asset.
- [ ] I can describe the chief AI officer's role in translating business objectives into measurable agent outcomes.
- [ ] I can explain why an executive mandate matters for data and system access.
- [ ] I can describe how scenario mapping defines boundaries and requirements for the build phase.
- [ ] I can explain how scenario mapping moves a team from reactive patching to intentional engineering.
- [ ] I can explain how the Salesforce catalog supports technical design and avoids technical debt.

### Build: Translate Business Objectives into Reality with the Agent Builder

- [ ] I can define the deterministic sandwich: Agent Script rails are the bread and LLM reasoning is the filling.
- [ ] I can explain what Agent Script is and why it replaces vibe-coding.
- [ ] I can say how context engineering differs from prompt engineering.
- [ ] I know context is grounded in Salesforce metadata and RAG over unstructured data.
- [ ] I can explain the role of subagents, actions and instructions as guardrails.
- [ ] I know flows and APIs connect the agent to business systems.
- [ ] I know the agent tester comes next to find failures before customers use the agent.

### Test: Validate Edge Cases and Scenario Reliability with the Agent Tester

- [ ] I can explain the agent tester as a simulator instructor.
- [ ] I can say why edge cases and conflicting customer information matter.
- [ ] I can name the risk avoided: a hallucinating AI creating reputational risk in a live environment.
- [ ] I can explain how the unified platform helps validate subagent interactions.
- [ ] I know testing confirms the builder's deterministic logic holds up under pressure.
- [ ] I know the agent QA lead covers subtle quality flaws next.

### Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead

- [ ] I can explain the difference between accuracy (tester) and effectiveness (QA lead).
- [ ] I can describe the QA lead's role as the final curator of the agent's digital personality.
- [ ] I can give examples of subtle flaws: robotic tone and unnecessary detail.
- [ ] I can explain how custom scoring evals replace a vibe check with a verifiable score.
- [ ] I can name example criteria: empathy in support and precision in sales quotes.
- [ ] I can describe how the QA lead and agent builder work together to fix hallucinations and logic gaps.
- [ ] I know that this phase happens in preproduction, before quality gates for production.

### Deploy: Move Pilots to Production with Enterprise Quality Gates

- [ ] I can describe the deploy phase as the formal move from sandbox to production.
- [ ] I can explain that quality gates are sign-off checks led by the agent QA lead, and that they guard against hallucinations and logic gaps.
- [ ] I can explain why a unified platform means the tested agent is the one that goes live.
- [ ] I can explain what AXL does: build components once, render natively on Slack, Teams, WhatsApp, and mobile, and decouple logic from UI.
- [ ] I can name examples of AXL components: seat maps and rebooking tiles.
- [ ] I know the agent supervisor's real-time monitoring comes after deployment.

### Experiment: Validate Outcomes with the A/B Testing API

- [ ] I can describe what the A/B testing API does in the experiment phase.
- [ ] I can explain the clinical trial analogy.
- [ ] I can name the role that uses experiment results (agent QA lead).
- [ ] I can list the metrics used to compare versions (resolution rates, customer satisfaction).
- [ ] I can explain how experiments limit risk to the user experience.
- [ ] I know the agent supervisor's real-time monitoring comes next.

### Observe: Real-Time Production Monitoring with the Agent Supervisor

- [ ] I can explain the agent supervisor's role as a digital floor manager in the observe phase.
- [ ] I can define operational drift and say why continuous monitoring is needed.
- [ ] I can explain what session tracing shows about subagent reasoning.
- [ ] I can describe how the session trace OTel API exports reasoning logs to Datadog or Splunk over OpenTelemetry.
- [ ] I can explain how human-in-the-loop intervention builds accountability and trust.
- [ ] I know that control and orchestrate is the next phase.

### Control and Orchestrate: Use the Continuous Improvement Flywheel with AI Operati

- [ ] Explain why control and orchestrate is the long-term destination that wraps around the whole cycle, with governance throughout.
- [ ] Describe how observe data feeds back into plan and build to form the flywheel.
- [ ] State what the experiment phase does and which API it uses (A/B Testing API).
- [ ] Name the role that runs experiments (agent QA lead).
- [ ] Explain how AI operations leaders use production insights to redefine success criteria and prioritize subagents or actions.
- [ ] Explain what Agent Fabric and A2A enable (unified, governed multi-agent collaboration).
- [ ] Recall the ADLC table: phase, core tool or action, and responsible role for all nine phases.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣4️⃣ The Strategic Value of the Agent Development Lifecycle**](../24-the-strategic-value-of-the-agent-development-lifecycle/README.md) · [↪️ Next **2️⃣6️⃣ Executing the ADLC with the Unified Agentforce Studio Toolchain**](../26-executing-the-adlc-with-the-unified-agentforce-studio-toolch/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
