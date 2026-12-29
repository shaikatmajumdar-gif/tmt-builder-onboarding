# Sandbox Project Implementation and Handoff

> [!NOTE]
>
> Study guide for the Trailhead module [Sandbox Project Implementation and Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff) · 3 sections · 30 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣1️⃣ Value Engineering and the Agentic Enterprise Roadmap**](../41-value-engineering-and-the-agentic-enterprise-roadmap/README.md) · [↪️ Next **4️⃣3️⃣ Data 360 Advanced Architecture, Governance and Packaging**](../43-data-360-advanced-architecture-governance-and-packaging/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Build an Agent in a Sandbox](01-build-an-agent-in-a-sandbox/README.md) · 10 questions
   - This unit teaches a solutions engineer (SE) how to build, test, and hand off a proof-of-concept (POC) agent in a Salesforce sandbox. It covers SE scope (validate, scope, and hand off, not deliver end to end). It explains why sandbox projects close deals and how to pick a use case with high business impact, low technical complexity, and fast time to value. It then walks through provisioning a sandbox, building the agent, and running a testing checklist against success metrics. It also covers the handoff documentation (architecture diagram, agent instructions, test results, known limitations, 10-slide handoff deck), a worked SaaS onboarding example, and fixes for common problems. One learning objective concerns the limits of testing Data 360-grounded agents in a sandbox. The unit only says that Data 360 is part of the final production deployment and that complex cases belong in production.
2. [2️⃣ Calculate Your Project’s CCR](02-calculate-your-projects-ccr/README.md) · 9 questions
   - This unit introduces Customer Consumed Revenue (CCR), the metric Salesforce uses to measure customer success in a consumption-based AI model such as Agentforce. You learn to define CCR, estimate the CCR impact of an agentic workflow with a simple formula (total annual interactions multiplied by average credits per interaction), and design agents for credit efficiency by pruning grounding context, using atomic actions, and monitoring latency. The goal is for technical leads to build sticky, valuable agents that drive sustainable, consistent credit consumption.
3. [3️⃣ Execute Change Management and Project Handoff](03-execute-change-management-and-project-handoff/README.md) · 11 questions
   - This unit explains how to turn a technical Agentforce 360 deployment into lasting business value through change management and a clean project handoff. A live agent only delivers ROI if people trust and use it, so you work through six steps: identify stakeholders and champions, address fears, build a training plan, run a phased rollout, communicate early wins, and transfer ownership to the customer team. You also learn the handoff checklist, the KPIs to track over the first year, common adoption pitfalls, when a Solutions Engineer (SE) hands off to a Forward Deployed Engineer (FDE), a Partner, or a Customer Success Manager (CSM), and how the SE role changes across the lifecycle. Learning objectives: develop a technical runbook for Agentforce ownership transfer, identify KPIs to track during a phased rollout, and implement a governance model for continuous agent optimization.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Build an Agent in a Sandbox

- [ ] I can explain what SEs do and do not do, and when to engage FDE, partner, or CSM.
- [ ] I can explain why sandbox POCs help close deals (hours to provision, 1-2 week build, value before signing).
- [ ] I can describe the three traits of a good POC use case and name the sweet-spot examples.
- [ ] I can list the steps to provision a sandbox (Setup > Sandboxes > New Sandbox; Developer Pro or Partial Copy; 1-2 hours).
- [ ] I can describe the five test categories and the target success metrics.
- [ ] I can list the handoff documentation items and the 10-slide deck structure.
- [ ] I can describe the troubleshooting fixes for accuracy, latency, PII exposure, expectations, and handoff failures.
- [ ] I know that Data 360, MuleSoft, and full-scale testing are positioned as production deployment items, so the sandbox POC proves only core value.

### Calculate Your Project’s CCR

- [ ] Define CCR as the value of credits used by the customer in a consumption-based model.
- [ ] Recall the formula: Total Annual Interactions x Average Credits Per Interaction = Estimated CCR.
- [ ] Explain how reasoning depth affects credits per interaction.
- [ ] Explain why to model CCR in design: ensure enough flex credits are allocated.
- [ ] List the three efficiency practices: prune grounding context, use atomic actions, monitor latency.
- [ ] Explain what a sticky agent is and why it matters.

### Execute Change Management and Project Handoff

- [ ] Name the four pillars of adoption: stakeholder alignment, training and enablement, communication, governance.
- [ ] List the six steps from identifying champions to transferring ownership.
- [ ] Describe the three rollout phases and their user counts and traffic.
- [ ] Respond to the three common fears (job loss, loss of control, complex tool).
- [ ] List the four parts of a training plan.
- [ ] Recall the five handoff checklist categories and their contents.
- [ ] State the three customer roles: agent owner, knowledge curator, operations monitor.
- [ ] Match KPIs to timeframes: weeks 1-4, months 2-3, months 4-12.
- [ ] Know the four adoption pitfalls and their fixes.
- [ ] Apply the SE handoff scenarios (FDE, Partner, CSM) and SE exit points.
- [ ] Describe the SE role in each of the four lifecycle phases and the key principle.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Sandbox Project Implementation and Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣1️⃣ Value Engineering and the Agentic Enterprise Roadmap**](../41-value-engineering-and-the-agentic-enterprise-roadmap/README.md) · [↪️ Next **4️⃣3️⃣ Data 360 Advanced Architecture, Governance and Packaging**](../43-data-360-advanced-architecture-governance-and-packaging/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
