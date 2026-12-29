# Execute Change Management and Project Handoff

> [!NOTE]
>
> Section 3 of 3 · Module [Sandbox Project Implementation and Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff) · original page: [Execute Change Management and Project Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/execute-change-management-and-project-handoff)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to turn a technical Agentforce 360 deployment into lasting business value through change management and a clean project handoff. A live agent only delivers ROI if people trust and use it, so you work through six steps: identify stakeholders and champions, address fears, build a training plan, run a phased rollout, communicate early wins, and transfer ownership to the customer team. You also learn the handoff checklist, the KPIs to track over the first year, common adoption pitfalls, when a Solutions Engineer (SE) hands off to a Forward Deployed Engineer (FDE), a Partner, or a Customer Success Manager (CSM), and how the SE role changes across the lifecycle. Learning objectives: develop a technical runbook for Agentforce ownership transfer, identify KPIs to track during a phased rollout, and implement a governance model for continuous agent optimization.

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [⬅️ Previous **2️⃣ Calculate Your Project’s CCR**](../02-calculate-your-projects-ccr/README.md)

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

### 1. Why agents fail without change management

- Many projects stall after technical deployment. An agent can perform well in testing, but adoption fails if service reps don't trust its responses or use manual workarounds.
- Low containment rates erode leadership trust in the ROI model. The usual cause is deploying technology without preparing the people who use it.
- Four pillars of adoption: stakeholder alignment (champions, fears about job security or loss of control), training and enablement (working alongside the agent and when to escalate), communication (celebrate early wins, share testimonials), and governance (a dedicated owner who monitors performance and refines instructions).

### 2. Step 1: Identify stakeholders and champions

- Map who is impacted: end users (service reps, operations specialists), managers (need visibility into team performance), and executive sponsors (expect the ROI promised in the business case).
- Pick two or three influential early adopters as champions. Give them early access in a sandbox so they can give feedback and help peers during full rollout.

### 3. Step 2: Address resistance and fears

- Address concerns in stakeholder workshops before deploying.
- Fear of replacement: the agent handles repetitive tasks such as password resets so people can focus on complex escalations needing empathy and judgment. 'You're gaining a teammate.'
- Fear of losing control: every interaction is logged in Agentforce 360 analytics, and users can review conversations, give feedback and refine the agent's instructions.
- Fear of a complex tool: training focuses on collaborating with the agent, not coding. Most users are up to speed in less than an hour.

### 4. Step 3: Build a training plan

- Training is about the partnership between human and agent, delivered in brief, focused sessions.
- Agent overview: what the agent handles and doesn't, and what an escalation looks like.
- Hands-on practice: simulate realistic customer scenarios in a sandbox.
- Monitoring and feedback: teach users to flag failures or suggest knowledge base improvements.
- Ongoing support: a Slack channel or office hours for production questions.

### 5. Step 4: Execute a phased rollout

- Don't deploy to everyone on day one; prove value incrementally and fix minor issues before they affect the whole team.
- Phase 1, champions only: two to three champions, a small percentage of low-risk traffic, daily monitoring, refine instructions from feedback.
- Phase 2, early adopters: expand to 10-15 users, increase traffic, host a brief meeting on what's working and what isn't.
- Phase 3, full team: all users and 100% of intended traffic, backed by data and testimonials.

### 6. Step 5: Communicate early wins

- Share metrics, for example weekly Slack or email updates such as 'The agent resolved 500 cases this week with an 85% containment rate.'
- Share testimonials from champions about time saved.
- Be transparent: when the agent struggles with a topic, explain how you are fixing it to build trust in continuous improvement.

### 7. Step 6: Transfer ownership to the customer team

- The job isn't done until the customer can run the agent independently.
- Provide documentation: architecture diagrams, custom actions, and the knowledge base article list.
- Assign key roles: agent owner (oversees the project), knowledge curator (updates articles), and operations monitor (tracks credits and performance).
- Hold a handoff meeting: walk through the analytics dashboards, show how to update a knowledge article, and show how to diagnose the root cause when the agent fails a task.

### 8. The handoff checklist

- Technical: deploy the agent to production and configure Agentforce 360 analytics.
- Data and Trust: harmonize Data 360 and activate PII masking in the Trust Layer.
- Training: deliver recorded training videos and hands-on scenarios.
- Documentation: provide an architecture diagram and a troubleshooting runbook.
- Governance: officially assign internal roles (owner, curator, monitor).

### 9. Measure success post-deployment

- Short term (weeks 1-4): Containment Rate and CSAT. Are you hitting the projected 70% threshold? Why are interactions failing?
- Mid term (months 2-3): ROI Realization. Are you on track for first-year savings? Is the team trusting the agent or bypassing it?
- Long term (months 4-12): Expansion Readiness. Is the customer ready for new use cases and willing to be a reference?

### 10. Real-world example: insurance company

- A national insurance company with 150 call center reps used the agent for claims status ('Where's my claim?') inquiries, following a 12-week change management plan with workshops.
- Rollout: 5 champions over 1 week, 30 early adopters over 2 weeks, then full-team deployment.
- Results: 89% containment rate and $2.6 million saved in the first year, exceeding the ROI projection. Reps became the agent's biggest advocates.

### 11. Troubleshoot common adoption pitfalls

- Low containment is often an adoption issue, not a technical failure.
- Users escalate everything: review escalation data in analytics, identify who escalates most, and give 1:1 coaching.
- Managers micromanage: set guardrails, have them review a random sample of 10 conversations per week, and show reasoning traces proving the agent follows policy.
- Stale knowledge base: the knowledge curator runs quarterly audits to update or deprecate articles.
- No clear owner after handoff: assign owner, curator and monitor roles explicitly in the handoff meeting and schedule monthly check-ins for the first 90 days.

### 12. SE handoff protocols: FDE, Partner, or CSM

- Momentum Program purchased (Agentforce 360 Momentum Program SKU): hand off to FDE; SE exits after the sandbox is complete.
- Custom integrations or multicloud (5+ legacy systems, multicloud, custom Apex/Flow): hand off to Partner; SE exits after feasibility is validated.
- Standard license, no Momentum or Partner (in-house tech team, straightforward use case): hand off to CSM; SE exits after the pilot is complete.
- Decision tree: if there is no Momentum program, recommend Momentum or a Partner.

### 13. SE roles and responsibilities across the lifecycle

- Phase 1 Presale: SE leads. Discovery, validate integration and compliance, build sandbox, estimate credits. Deliverables: sandbox, consumption estimate, architecture diagram.
- Phase 2 Proof of Concept/Pilot: SE leads (hand off if complexity increases). Build pilot sandbox and validate with 10-50 users. Deliverables: working pilot, success metrics, production readiness assessment.
- Phase 3 Production Deployment: SE supports while FDE, partner or CSM leads. Technical Q&A and validating production config. SE exits after production is deployed and stable.
- Phase 4 Optimization and Expansion: SE is strategic and re-engages for expansion. Reviews performance and identifies opportunities. Deliverables: expansion assessment and technical scoping.
- Key principle: SEs validate and scope. Delivery teams execute.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Change management | The process of preparing people and the organization to adopt a new agent and new ways of working, bridging technical readiness and organizational success. |
| Champion | An influential early adopter (two or three) given early sandbox access to give feedback and help peers during full rollout. |
| Containment rate | The share of interactions the agent resolves without escalation to a human; a key short-term KPI (the unit's example threshold is 70%). |
| CSAT | Customer satisfaction score, tracked alongside containment rate in weeks 1-4. |
| Phased rollout | Deploying in stages: champions, then early adopters (10-15 users), then the full team at 100% of intended traffic. |
| Agent owner | The customer role that oversees the agent project and is accountable for performance and refinement. |
| Knowledge curator | The customer role that updates knowledge articles and runs quarterly audits. |
| Operations monitor | The customer role that tracks credits and agent performance. |
| Runbook | Documentation for troubleshooting and operating the agent, handed over at project close. |
| FDE | Forward Deployed Engineer; takes over delivery when the Agentforce 360 Momentum Program is purchased. |
| CSM | Customer Success Manager; takes over for standard-license deals with an in-house tech team and a straightforward use case. |
| Expansion readiness | A long-term (months 4-12) measure of whether the customer can deploy agents to new use cases and act as a reference. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

To ensure long-term continuous optimization after the technical handoff, which action is a requirement of the Agentforce governance model?

- [ ] A. Develop a 3-year financial ROI projection for the executive leadership team.
- [x] **B. Assign specific internal roles such as an agent owner, knowledge curator, and operations monitor.** ✅
- [ ] C. Replace all manual service rep workflows with fully automated, nonescalating reasoning loops.
- [ ] D. Creating a Slack channel for the solutions engineer to provide 24/7 post-deployment support.

**Answer:** B

> [!TIP]
>
> **Why:** Governance means the customer officially assigns an agent owner, knowledge curator and operations monitor so someone is responsible for maintenance and refinement. A 3-year ROI projection isn't part of governance, agents should still escalate to humans, and the goal is customer independence, not 24/7 SE support.

### Question 2

During the first 4 weeks of a phased rollout, which set of KPIs is most critical to determine if the agent meets its initial success threshold?

- [ ] A. The total number of custom Apex classes created during the technical discovery phase.
- [x] **B. The containment rate and CSAT scores collected during the first four weeks of deployment.** ✅
- [ ] C. The volume of PII data masked by the Einstein Trust Layer during sandbox testing.
- [ ] D. The total number of hours spent by the field delivery engineer on custom integrations.

**Answer:** B

> [!TIP]
>
> **Why:** Short-term (weeks 1-4) focus is Containment Rate and CSAT, compared with the projected threshold (e.g., 70%). The other options are build or effort metrics, not adoption and performance KPIs.

### Question 3

Which is the correct order of a phased rollout?

- [ ] A. Full team, early adopters, champions
- [x] **B. Champions only, early adopters (10-15 users), full team at 100% of traffic** ✅
- [ ] C. Early adopters, champions, full team
- [ ] D. Champions, full team, early adopters

**Answer:** B

> [!TIP]
>
> **Why:** The rollout starts with two to three champions on low-risk traffic, expands to 10-15 early adopters, then deploys to all users at 100% of intended traffic.

### Question 4

A manager reviews every agent conversation, slowing the workflow. What does the unit recommend?

- [ ] A. Remove the manager's access to analytics
- [x] **B. Have them review a random sample of 10 conversations per week and show them reasoning traces** ✅
- [ ] C. Increase the number of escalations
- [ ] D. Stop logging interactions

**Answer:** B

> [!TIP]
>
> **Why:** Guardrails such as a weekly random sample of 10 conversations, plus reasoning traces proving the agent follows policy, build trust without micromanagement. The other options reduce visibility or hurt performance.

### Question 5

A deal includes the Agentforce 360 Momentum Program SKU. Who does the SE hand off to, and when does the SE exit?

- [ ] A. Partner, after feasibility is validated
- [ ] B. CSM, after the pilot is complete
- [x] **C. FDE, after the sandbox is complete** ✅
- [ ] D. No handoff is needed

**Answer:** C

> [!TIP]
>
> **Why:** Momentum Program purchases go to an FDE, with the SE exiting after the sandbox is complete. Partner is for custom integrations/multicloud, and CSM is for standard licenses.

### Question 6

Which signals indicate a handoff to a Partner?

- [ ] A. In-house tech team and a straightforward use case
- [x] **B. 5+ legacy systems, multicloud, custom Apex/Flow** ✅
- [ ] C. The Momentum Program SKU is purchased
- [ ] D. The customer wants a slide deck

**Answer:** B

> [!TIP]
>
> **Why:** Complex custom integrations, multicloud environments and custom Apex/Flow signal a Partner handoff, with the SE exiting after feasibility is validated.

### Question 7

Which statements about the SE role across the lifecycle are correct? (Select all that apply.)

- [x] **A. In presale, the SE leads discovery, builds the sandbox and estimates credits.** ✅
- [ ] B. In production deployment, the SE leads and the FDE/partner/CSM supports.
- [x] **C. In optimization and expansion, the SE re-engages strategically to review performance and identify expansion opportunities.** ✅
- [x] **D. SEs validate and scope; delivery teams execute.** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** In Phase 3 the roles are reversed: the SE supports while the FDE, partner or CSM leads. The other statements match the lifecycle and the key principle.

### Question 8

Containment rate has dropped a few months after launch. Which pitfall and fix does the unit suggest?

- [ ] A. Users escalate everything; fire the users
- [x] **B. The knowledge base is stale; the knowledge curator conducts quarterly audits to update or deprecate articles** ✅
- [ ] C. There is no PII masking; disable the agent
- [ ] D. The sandbox is too small; add more users

**Answer:** B

> [!TIP]
>
> **Why:** A drop in containment after a few months often indicates outdated articles. Quarterly audits by the knowledge curator keep content current.

### Question 9

Which item belongs in the Data and Trust section of the handoff checklist?

- [ ] A. Recorded training videos
- [x] **B. Harmonize Data 360 and activate PII masking in the Trust Layer** ✅
- [ ] C. Assign owner, curator and monitor
- [ ] D. Provide an architecture diagram

**Answer:** B

> [!TIP]
>
> **Why:** Data and Trust covers harmonizing Data 360 and activating PII masking. Training videos belong to Training, role assignment to Governance, and the architecture diagram to Documentation.

### Question 10

Which KPI focus matches months 2-3 after deployment?

- [ ] A. Containment Rate and CSAT
- [x] **B. ROI Realization** ✅
- [ ] C. Expansion Readiness
- [ ] D. Number of Apex classes

**Answer:** B

> [!TIP]
>
> **Why:** Weeks 1-4 focus on containment and CSAT, months 2-3 on ROI realization (savings on track, user trust), and months 4-12 on expansion readiness.

### Question 11

After handoff, no one maintains the agent. What does the unit recommend to prevent this?

- [ ] A. Let the SE monitor the agent indefinitely
- [x] **B. Explicitly assign owner, curator and monitor roles at the handoff meeting and schedule monthly check-ins for the first 90 days** ✅
- [ ] C. Wait for users to volunteer
- [ ] D. Disable escalation

**Answer:** B

> [!TIP]
>
> **Why:** Clear role assignment plus monthly check-ins for 90 days ensures accountability after the SE exits.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A, C, D |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Execute Change Management and Project Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/execute-change-management-and-project-handoff)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [⬅️ Previous **2️⃣ Calculate Your Project’s CCR**](../02-calculate-your-projects-ccr/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
