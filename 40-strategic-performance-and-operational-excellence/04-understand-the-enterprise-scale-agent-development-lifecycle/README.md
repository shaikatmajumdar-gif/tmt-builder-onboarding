# Understand the Enterprise Scale Agent Development Lifecycle

> [!NOTE]
>
> Section 4 of 4 · Module [Strategic Performance and Operational Excellence](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence) · original page: [Understand the Enterprise Scale Agent Development Lifecycle](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/understand-the-enterprise-scale-agent-development-lifecycle-adlc)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why AI agents need their own lifecycle, the Agent Development Lifecycle (ADLC), instead of the traditional Software Development Lifecycle (SDLC). Traditional code is deterministic, so the same input always gives the same output. AI agents are probabilistic, so their responses can vary with context, retrieved data or model updates. The ADLC replaces one-time deployment with a continuous loop of observability, validation and refinement. It treats every agent as a living product that moves through five stages: Prototype and Review, Build and Ground, Validate and Harden, Deploy and Orchestrate, and Monitor and Refine. Monitoring feeds back into prototyping, which is why the lifecycle is iterative. The unit's learning objective says "four phases", but the body describes five stages. Revise the five stages, because they are what the content teaches.

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [⬅️ Previous **3️⃣ Validate at Scale with Agentforce Grid**](../03-validate-at-scale-with-agentforce-grid/README.md)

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

### 1. Shift from SDLC to ADLC

- Traditional software uses deterministic code: a specific input always gives the same output.
- AI agents are probabilistic: responses can vary based on context, retrieved data or model updates.
- Because agents behave differently from traditional software, you need a new framework, the Agent Development Lifecycle (ADLC).
- The ADLC moves you from a one-time deployment to a continuous loop of observability, validation and refinement.

### 2. Why ADLC is different

- In a traditional lifecycle you often ship and forget once a feature passes binary (pass/fail) testing. Agents break this assumption.
- Non-deterministic behavior: the same question can produce different responses because of variations in knowledge retrieval or model temperature.
- Gradual quality drift: agents rarely fail all at once. They slowly lose accuracy as business logic changes or knowledge articles become outdated.
- Continuous iteration: you never finish an agent. You keep refining prompts and updating data based on real-world performance.

### 3. The five stages of the agent lifecycle

- Treat every agent as a living product to scale your digital workforce. The stages take an agent from prototype to production-ready tool.
- Prototype and Review: use Agentforce Studio to define initial topics and instructions. Test in the preview console to check that the agent understands the basic intent and tone of the use case.
- Build and Ground: connect the agent to enterprise data. Use Data 360 for grounding so the agent has the right context. Establish a semantic layer so the agent understands the business meaning behind data fields.
- Validate and Harden: stress-test before customers see the agent. Use Agentforce Grid to run hundreds of simulations. Replace fragile natural language prompts with structured Agent Script for more predictable results.
- Deploy and Orchestrate: move the agent to production using sandboxes and change sets. If a workflow needs several agents working together, use multi-agent orchestration to coordinate their tasks.
- Monitor and Refine: use Agentforce observability tools and session logs to track escalation rates. Use the insights to find knowledge gaps and return to the prototype stage to improve the agent.

### 4. Why the lifecycle is iterative

- Monitor and Refine loops back to Prototype and Review, so the lifecycle is a cycle and not a straight line.
- Quality drift, changing business logic and outdated knowledge mean an agent that was good at launch can degrade. Ongoing observability and refinement catch this.
- Escalation rates and session logs show where the agent lacks knowledge, which drives the next round of improvements.

### 5. Note on Agentforce enablement

- Starting August 2026, the Agentforce Platform is enabled by default for all orgs with Agentforce access, and the toggle is being removed from Setup.
- New orgs are enabled automatically at no additional cost.
- When guiding customers through the Deploy stage, this enablement step is no longer required for most orgs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent Development Lifecycle (ADLC) | A continuous framework for building, validating, deploying and refining AI agents, based on observability, validation and refinement. |
| SDLC | The traditional Software Development Lifecycle, built around deterministic code and often a ship-and-forget approach after binary testing. |
| Deterministic code | Code where a specific input always gives the same output. |
| Probabilistic | Describes AI agents whose responses can vary based on context, retrieved data or model updates. |
| Quality drift | The gradual loss of agent accuracy as business logic changes or knowledge articles become outdated. |
| Agentforce Studio | Where you define an agent's initial topics and instructions during Prototype and Review. |
| Data 360 | Used in Build and Ground to give the agent the right context from enterprise data. |
| Semantic layer | A layer that helps the agent understand the business meaning behind data fields. |
| Agentforce Grid | A tool for running hundreds of simulations to stress-test an agent in Validate and Harden. |
| Agent Script | Structured instructions that replace fragile natural language prompts to give more predictable results. |
| Multi-agent orchestration | Coordinating the tasks of multiple agents that work together in one workflow. |
| Escalation rate | A metric tracked in Monitor and Refine, using observability tools and session logs, that helps reveal knowledge gaps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which characteristic of AI agents primarily necessitates the shift from a traditional Software Development Lifecycle (SDLC) to the Agent Development Lifecycle (ADLC)?

- [ ] A. Agents are built using deterministic code where a specific input always guarantees the same output.
- [x] **B. Agents can experience gradual quality drift as business logic evolves or knowledge articles become outdated.** ✅
- [ ] C. Agents require a one-time deployment process that eliminates the need for continuous observability.
- [ ] D. Agents rely on binary testing to ensure that responses remain identical regardless of context or model updates.

**Answer:** B

> [!TIP]
>
> **Why:** Agents are probabilistic and can slowly lose accuracy as business logic changes or knowledge becomes outdated, so they need continuous observability and refinement. The other options describe traditional software (deterministic code, one-time deployment, binary testing), which is exactly what does not hold for agents.

### Question 2

During the Validate and Harden stage of the ADLC, what is the recommended architectural action if an architect identifies that natural language prompts are producing inconsistent or fragile results for a critical business task?

- [ ] A. Increase the model temperature in Agentforce Studio to allow for more creative and varied intent interpretation.
- [ ] B. Deploy the agent immediately to a production environment to gather real-world data on prompt failures.
- [ ] C. Revert to the Prototype and Review stage and add more natural language instructions to the existing prompt..
- [x] **D. Replace the natural language instructions with structured Agent Script to achieve more predictable and deterministic results.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit says to replace fragile natural language prompts with structured Agent Script for more predictable results. A higher temperature adds variability. Deploying before hardening exposes customers to the fragility. Adding more natural language does not fix the underlying fragility.

### Question 3

Which stage uses Data 360 to give the agent the right context and a semantic layer to convey the business meaning of data fields?

- [ ] A. Prototype and Review
- [x] **B. Build and Ground** ✅
- [ ] C. Deploy and Orchestrate
- [ ] D. Monitor and Refine

**Answer:** B

> [!TIP]
>
> **Why:** Build and Ground connects the agent to enterprise data, using Data 360 for grounding and a semantic layer for business meaning.

### Question 4

Which tool is used in the Validate and Harden stage to run hundreds of simulations?

- [x] **A. Agentforce Grid** ✅
- [ ] B. The preview console
- [ ] C. Change sets
- [ ] D. Session logs

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Grid stress-tests agents with hundreds of simulations. The preview console is for early testing in Prototype and Review, change sets are for deployment, and session logs are for monitoring.

### Question 5

Why is the ADLC described as an iterative process?

- [ ] A. Because agents are deterministic and need repeated retesting of identical outputs.
- [x] **B. Because insights from monitoring, such as knowledge gaps, feed back into the prototype stage for improvement.** ✅
- [ ] C. Because Agentforce must be re-enabled in Setup for every deployment.
- [ ] D. Because sandboxes and change sets can only be used once per agent.

**Answer:** B

> [!TIP]
>
> **Why:** Monitor and Refine uses observability data to find gaps and sends the team back to prototyping. Agents are probabilistic, not deterministic, and the other options are not part of the content.

### Question 6

Which of the following are ways AI agents differ from traditional software, according to the unit? (Select all that apply.)

- [x] **A. Non-deterministic behavior** ✅
- [x] **B. Gradual quality drift** ✅
- [x] **C. Continuous iteration instead of ship-and-forget** ✅
- [ ] D. Identical output for every input

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit names non-deterministic behavior, gradual quality drift and continuous iteration as the differences. Identical output for every input describes deterministic code, not agents.

### Question 7

In which stage do you move an agent to production using sandboxes and change sets, and coordinate multiple agents if needed?

- [ ] A. Build and Ground
- [ ] B. Validate and Harden
- [x] **C. Deploy and Orchestrate** ✅
- [ ] D. Monitor and Refine

**Answer:** C

> [!TIP]
>
> **Why:** Deploy and Orchestrate covers moving to production with sandboxes and change sets, and using multi-agent orchestration for workflows that need several agents.

### Question 8

Which activities belong to the Monitor and Refine stage? (Select all that apply.)

- [x] **A. Using observability tools and session logs** ✅
- [x] **B. Tracking escalation rates** ✅
- [x] **C. Identifying knowledge gaps** ✅
- [ ] D. Defining initial topics in Agentforce Studio for the first time

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Monitor and Refine uses observability tools and session logs to track escalation rates and find knowledge gaps. Defining initial topics happens in Prototype and Review.

### Question 9

What is the main purpose of the Prototype and Review stage?

- [ ] A. To run hundreds of simulations against the agent
- [x] **B. To define initial topics and instructions and test in the preview console that the agent understands the basic intent and tone** ✅
- [ ] C. To coordinate several agents in production
- [ ] D. To track escalation rates in production

**Answer:** B

> [!TIP]
>
> **Why:** Prototype and Review uses Agentforce Studio and the preview console for initial topics, instructions, intent and tone. Simulations belong to Validate and Harden, orchestration to Deploy and Orchestrate, and escalation tracking to Monitor and Refine.

### Question 10

Starting August 2026, what changes for the Deploy stage regarding the Agentforce Platform?

- [ ] A. Admins must manually enable the platform in Setup for every org.
- [x] **B. The platform is enabled by default for orgs with Agentforce access and the Setup toggle is being removed, so the enablement step is no longer required for most orgs.** ✅
- [ ] C. Agentforce is disabled in sandboxes.
- [ ] D. New orgs must pay an additional enablement fee.

**Answer:** B

> [!TIP]
>
> **Why:** The note says the platform is enabled by default for orgs with Agentforce access, the toggle is removed from Setup, and new orgs are enabled automatically at no additional cost.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, C |
| 7 | C |
| 8 | A, B, C |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Enterprise Scale Agent Development Lifecycle](https://trailhead.salesforce.com/content/employee/modules/strategic-performance-and-operational-excellence/understand-the-enterprise-scale-agent-development-lifecycle-adlc)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Strategic Performance and Operational Excellence**](../README.md) · [⬅️ Previous **3️⃣ Validate at Scale with Agentforce Grid**](../03-validate-at-scale-with-agentforce-grid/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
