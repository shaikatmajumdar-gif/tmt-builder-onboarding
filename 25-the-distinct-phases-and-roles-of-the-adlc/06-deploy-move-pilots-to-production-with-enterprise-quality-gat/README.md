# Deploy: Move Pilots to Production with Enterprise Quality Gates

> [!NOTE]
>
> Section 6 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Deploy: Move Pilots to Production with Enterprise Quality Gates](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/deploy-move-pilots-to-production-with-enterprise-quality-gates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the deploy phase of the Agent Development Lifecycle (ADLC). Deploy is the formal move from a controlled sandbox or lab environment to live production, where the agent meets real customers. The unit explains three ideas. First, enterprise quality gates are the sign-off checks, led by the agent QA lead, that stop underperforming agents from reaching customers. Second, Agentforce is a unified platform, so the exact agent that was tested and evaluated is the one that goes live. Third, the Agentforce Experience Layer (AXL) UI service lets the agent builder define rich interactive components once and render them natively across Slack, Teams, WhatsApp, and mobile apps. The unit ends by pointing to the next phase, where the agent supervisor monitors the live system in real time.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **5️⃣ Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead**](../05-evaluate-diagnose-pre-production-quality-issues-with-the-age/README.md) · [↪️ Next **7️⃣ Experiment: Validate Outcomes with the A/B Testing API**](../07-experiment-validate-outcomes-with-the-a-b-testing-api/README.md)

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

### 1. Crossing from sandbox to production

- The deploy phase is where strategy meets the reality of customer interactions. It is the formal transition from a controlled lab environment to a live, global stage.
- Success needs more than technical readiness. It also needs a formal sign-off that the agent is ready to uphold the brand's reputation.
- Deployment turns a promising pilot into a permanent part of the digital workforce.

### 2. Enterprise quality gates

- Before the switch is flipped, the agent QA lead verifies that every quality threshold is fully met.
- The gates act as an enterprise-grade safety net that prevents underperforming agents from reaching customers.
- They remove the unpredictability common in simple prototypes. They help the organization avoid the risks of hallucinations or logic gaps in a live setting.
- This rigor lets leadership deploy with total confidence.
- The gates are a formal verification and sign-off step. They are not an automatic migration without human approval.

### 3. Unified platform for smooth transitions

- Agentforce handles deployment through a unified platform. This removes the need to stitch together fragmented tools.
- The architectural consistency makes deployment faster and more reliable than using point solutions.
- The exact agent that was tested and evaluated is the one that goes live. No context or logic is lost in the move to production.
- This helps customers who need to scale quickly without sacrificing stability.

### 4. Agentforce Experience Layer (AXL)

- The AXL UI service lets the agent builder define rich interactive components once, such as visual seat maps or rebooking tiles.
- Those components render natively across Slack, Teams, WhatsApp, or mobile apps.
- AXL decouples the agent's logic from the UI. This keeps the brand experience consistent on every surface.
- AXL does not do monitoring, versioning or backup of scripts, or translation. It solves the build-once, render-everywhere problem.

### 5. What comes next

- Deployment is not the end of the work. With thousands of customers interacting at once, someone has to watch performance.
- The next phase covers the agent supervisor, who monitors the system in real time to catch issues before they escalate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Deploy phase | The ADLC phase in which a tested agent formally moves from sandbox to production and goes live to customers. |
| Enterprise quality gates | Formal verification checkpoints. The agent QA lead confirms that every quality threshold is met before the agent reaches live customers. |
| Agent QA lead | The role that verifies all quality thresholds are met before deployment. |
| Agent builder | The role that defines the agent and its rich interactive components, using AXL to define them once. |
| Agent supervisor | The role that monitors the live agent system in real time. It is covered in the next phase. |
| Agentforce Experience Layer (AXL) | A UI service that decouples agent logic from the UI. Components are defined once and rendered natively across Slack, Teams, WhatsApp, and mobile apps. |
| Unified platform | The Agentforce approach of keeping build, test, and deploy on one platform. This avoids fragmented point solutions and keeps the tested agent identical to the live one. |
| Hallucination | An agent producing incorrect or fabricated output. Quality gates help keep this risk out of live settings. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the deploy phase as the formal move from sandbox to production.
- [ ] I can explain that quality gates are sign-off checks led by the agent QA lead, and that they guard against hallucinations and logic gaps.
- [ ] I can explain why a unified platform means the tested agent is the one that goes live.
- [ ] I can explain what AXL does: build components once, render natively on Slack, Teams, WhatsApp, and mobile, and decouple logic from UI.
- [ ] I can name examples of AXL components: seat maps and rebooking tiles.
- [ ] I know the agent supervisor's real-time monitoring comes after deployment.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the role of enterprise quality gates in the deploy phase of the ADLC?

- [ ] A. They automatically migrate the agent’s test configuration into the production environment without human sign-off.
- [ ] B. They allow the agent builder to add new subagents middeployment to handle unexpected customer requests.
- [x] **C. They’re the formal verification step where the agent QA lead confirms every quality threshold is met before the agent reaches live customers.** ✅
- [ ] D. They restrict the agent to a limited set of preapproved responses until the agent supervisor grants full production access.

**Answer:** C

> [!TIP]
>
> **Why:** Quality gates are the formal verification step in which the agent QA lead confirms that every quality threshold is met before go-live. They involve sign-off, so the first option is wrong. They don't add subagents mid-deployment. They also aren't a restricted-response mode controlled by the supervisor.

### Question 2

What problem does the Agentforce Experience Layer (AXL) specifically solve during the deploy phase?

- [ ] A. It creates a backup copy of all Agent Scripts so the team can roll back to a previous version if deployment fails.
- [ ] B. It monitors agent response times across all deployment surfaces and alerts the agent supervisor to performance drops
- [x] **C. It decouples agent logic from the UI, allowing rich interactive components to be built once and rendered natively across Slack, Teams, WhatsApp, and mobile apps.** ✅
- [ ] D. It automatically translates the agent’s responses into multiple languages at deployment time to support global rollouts.

**Answer:** C

> [!TIP]
>
> **Why:** AXL decouples agent logic from the UI, so components are defined once and rendered natively on many surfaces. Backups, monitoring, and translation are not what AXL is described as doing. Monitoring is the agent supervisor's job in the next phase.

### Question 3

Who verifies that every quality threshold is met before an agent is deployed?

- [x] **A. The agent QA lead** ✅
- [ ] B. The agent supervisor
- [ ] C. Customers
- [ ] D. The AXL UI service

**Answer:** A

> [!TIP]
>
> **Why:** The agent QA lead verifies the thresholds before go-live. The agent supervisor monitors the live system afterward.

### Question 4

Which risks do enterprise quality gates help the organization avoid in a live setting?

- [x] **A. Hallucinations** ✅
- [x] **B. Logic gaps** ✅
- [ ] C. Having the same agent go live that was tested
- [x] **D. Underperforming agents reaching customers** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Gates guard against hallucinations, logic gaps, and underperforming agents reaching customers. Having the tested agent go live is the desired outcome, not a risk.

### Question 5

What does the unified platform guarantee about the move to production?

- [x] **A. The exact agent that was tested and evaluated is the one that goes live, with no loss of context or logic.** ✅
- [ ] B. The agent is rebuilt from scratch in production using point solutions.
- [ ] C. Quality gates are skipped to speed up deployment.
- [ ] D. Only Slack is supported as a surface.

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce's unified platform avoids fragmented tools, so the tested and evaluated agent is the one deployed. The other options contradict the unit.

### Question 6

Which surfaces does the unit name for native rendering by AXL?

- [x] **A. Slack** ✅
- [x] **B. Teams** ✅
- [x] **C. WhatsApp** ✅
- [x] **D. Mobile apps** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit says AXL components render natively across Slack, Teams, WhatsApp, and mobile apps.

### Question 7

Which is an example of a rich interactive component the agent builder might define once with AXL?

- [x] **A. A visual seat map** ✅
- [x] **B. A rebooking tile** ✅
- [ ] C. A sandbox refresh schedule
- [ ] D. A cookie banner

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit gives visual seat maps and rebooking tiles as examples. Sandbox refresh schedules and cookie banners are unrelated.

### Question 8

What does the deploy phase represent?

- [x] **A. The formal transition from a controlled lab environment to a live stage** ✅
- [ ] B. The phase where the agent's initial strategy is drafted
- [ ] C. The phase of real-time monitoring by the agent supervisor
- [ ] D. The retirement of the agent

**Answer:** A

> [!TIP]
>
> **Why:** Deploy is the formal transition from sandbox or lab to production. Real-time monitoring is the next phase, handled by the agent supervisor.

### Question 9

Why does decoupling agent logic from the UI benefit an organization?

- [x] **A. It ensures a consistent brand experience on every surface without rebuilding components for each channel.** ✅
- [ ] B. It makes the agent stop using logic in production.
- [ ] C. It removes the need for quality gates.
- [ ] D. It lets customers edit the agent's logic.

**Answer:** A

> [!TIP]
>
> **Why:** Because logic and UI are separate, components are defined once and rendered natively everywhere, so the brand stays consistent. It doesn't remove logic or quality gates.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | A, B, D |
| 5 | A |
| 6 | A, B, C, D |
| 7 | A, B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Deploy: Move Pilots to Production with Enterprise Quality Gates](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/deploy-move-pilots-to-production-with-enterprise-quality-gates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **5️⃣ Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead**](../05-evaluate-diagnose-pre-production-quality-issues-with-the-age/README.md) · [↪️ Next **7️⃣ Experiment: Validate Outcomes with the A/B Testing API**](../07-experiment-validate-outcomes-with-the-a-b-testing-api/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
