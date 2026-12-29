# Build an Agent in a Sandbox

> [!NOTE]
>
> Section 1 of 3 · Module [Sandbox Project Implementation and Handoff](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff) · original page: [Build an Agent in a Sandbox](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/build-an-agent-in-a-sandbox)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches a solutions engineer (SE) how to build, test, and hand off a proof-of-concept (POC) agent in a Salesforce sandbox. It covers SE scope (validate, scope, and hand off, not deliver end to end). It explains why sandbox projects close deals and how to pick a use case with high business impact, low technical complexity, and fast time to value. It then walks through provisioning a sandbox, building the agent, and running a testing checklist against success metrics. It also covers the handoff documentation (architecture diagram, agent instructions, test results, known limitations, 10-slide handoff deck), a worked SaaS onboarding example, and fixes for common problems. One learning objective concerns the limits of testing Data 360-grounded agents in a sandbox. The unit only says that Data 360 is part of the final production deployment and that complex cases belong in production.

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [↪️ Next **2️⃣ Calculate Your Project’s CCR**](../02-calculate-your-projects-ccr/README.md)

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

### 1. SE scope clarification

- SEs do technical validation and activation support, not full delivery. Their role is to validate, scope, and hand off.
- SEs build technical discovery sandboxes in presales to validate feasibility.
- SEs configure pilot/POC agents for limited-scope proofs of concept lasting 2-4 weeks.
- SEs estimate consumption credits for deal sizing and technical scoping, and validate integration patterns with customer systems.
- SEs hand off to FDEs, partners, or CSMs for production deployment.
- SEs do not execute 12-week production implementations (FDE/partner scope).
- SEs do not calculate full 3-year Customer Consumed Revenue (CCR) models for CFOs (AE/specialist AE scope).
- SEs do not own post-sale change management and rollout (CSM/FDE scope), and do not embed with customers for multimonth delivery.
- Engage an FDE (field delivery engineer) when the customer has purchased the Momentum Program or needs embedded delivery support.
- Engage a partner (Pro Serv/SI) for custom integrations, complex multicloud implementations, or long-term delivery.
- Engage a CSM for post-sale adoption, training, governance, and optimization.

### 2. Why sandbox projects close deals

- Enterprise deals often stall in technical validation because buyers want to see the agent work with their data.
- Production access approval through procurement can take months, and deals lose momentum.
- A sandbox can be spun up in hours, not months.
- You can import anonymized sample customer data and build a working agent in 1-2 weeks.
- Proving value before the contract is signed turns skeptics into champions and creates urgency.
- A sandbox POC is a functional prototype, not just a demo.

### 3. SE sandbox use cases and boundaries

- Technical Discovery Sandbox (presale): validates feasibility before the deal closes, takes 1-2 weeks, and goes to an FDE/partner for production if the deal closes.
- Pilot/POC Sandbox (limited scope): proves value for a single use case, takes 2-4 weeks with 10-50 users, and goes to an FDE/partner for scale if successful.
- SEs are not building production-scale agents (FDE/partner scope).
- SEs are not building multicloud integrations of five or more systems (partner scope).
- SEs are not doing custom LLM fine-tuning (FDE/partner scope).

### 4. Choosing the right POC use case

- High business impact: solves a painful problem executives care about, such as reducing escalation rate from 35% to 15%, automating lead qualification, or cutting manual invoice data entry by 80%.
- Low technical complexity: the agent delivers value without complex integrations. Good: querying existing Salesforce objects like Account, Case, and Opportunity. Bad: a MuleSoft integration with a 20-year-old SAP system.
- Fast time to value: can be built, tested, and validated in 1-2 weeks. Good: an FAQ agent using existing Knowledge articles. Bad: a multicloud orchestration agent needing Data 360, Agentforce Health, and Field Service.
- Sweet-spot use cases: Customer Service FAQ agent, lead qualification agent, order tracking agent, password reset agent, appointment scheduling agent.
- Pick one, prove it works, then expand. Save complex integrations for production.

### 5. Building the agent in a sandbox

- Provision via Setup > Sandboxes > New Sandbox.
- Choose a Developer Pro or Partial Copy sandbox (Partial Copy includes sample data).
- Provisioning takes about 1-2 hours; then log in to the sandbox.
- Plan and build the agent and related actions, flows, Prompt Templates, permission sets, objects, and data connections as needed.
- Including the Data Analysis Subagent lets the agent use Semantic Models for broad context data retrieval.
- To spin up a demo org or practice, use the instructions in the Advanced Agentic Workflow Architecture badge.
- Components such as actions, flows, Prompt Templates, and permission sets are the metadata the agent depends on, so they must be documented for deployment to production.
- Data 360-grounded agents have environment limitations when tested in a sandbox. The unit lists Data 360 as part of final production deployment, so set expectations that the sandbox POC proves core value only.

### 6. Testing and validating the agent

- Functional test: the agent retrieves correct data (order status, tracking), responds accurately, and escalates when it does not know the answer.
- Edge case test: ambiguous queries ("Where's my stuff?"), multiturn changes ("Actually, I meant a different order"), and unexpected inputs ("Can you order pizza for me?").
- Security test: no PII exposed, user permissions respected (cannot see orders from other accounts), logs encrypted and compliant.
- Performance test: under 3 seconds per turn, 10 concurrent users without degradation, no timeouts on complex queries.
- Usability test: clear, concise, conversational responses, tone matching brand voice, and users understanding when to escalate.
- Metrics: containment rate (% resolved without human escalation), average response time, CSAT (1-5), and failure rate (% where the agent said "I don't know").
- Targets: 70%+ containment, under 3 seconds response time, 4+ average CSAT, under 10% failure rate.

### 7. Documenting for handoff

- Architecture diagram: shows connections to data sources (Knowledge base, Salesforce objects, Custom Actions), Trust Layer components (PII masking, reasoning tracing), and the deployment channel (Slack, web, mobile).
- Agent instructions (source code): export the full agent instructions prompt and document custom actions (Flows) with input/output variables.
- Test results: summary of scenarios and outcomes, anonymized sample conversations, and success metrics.
- Known limitations: edge cases the agent struggles with, features that require production deployment (for example MuleSoft integration), and recommended next steps for scaling.
- Handoff Deck (10 slides): 1 executive summary with use case and metrics; 2-3 architecture and data flow; 4-5 test results and sample conversations; 6-7 limitations and recommendations; 8-9 production deployment roadmap; 10 next steps and stakeholder alignment.
- Then schedule a Handoff Meeting with the customer's implementation team and transfer sandbox access credentials.

### 8. Worked example: SaaS onboarding POC

- Challenge: repetitive onboarding questions took 40% of the customer success team's time, and the CTO wanted proof with the company's own data.
- Week 1: build in a Developer Pro sandbox, import 50 anonymized inquiries, create 15 Knowledge articles, connect the agent to Salesforce Knowledge, and deploy to a private Slack channel.
- Week 2: ten reps ran 200 test interactions, edge cases were found, and instructions were refined. Architecture and results were documented.
- Result: 85% containment, 1.8 second average response time, CTO approval, and production within 60 days.

### 9. Troubleshooting the sandbox build

- Vague or incorrect answers: instructions are too broad or the knowledge base is incomplete. Refine instructions with specific examples, add Knowledge articles, and test with real customer queries.
- Slow responses (over 5 seconds): add SOQL filters to custom actions, reduce record counts, and use Knowledge article summaries instead of full-text retrieval.
- Exposed sensitive data such as emails or phone numbers: PII masking is not configured correctly. In Setup, search for Einstein Trust Layer, define sensitive fields in the PII Masking menu, and test edge cases.
- Unrealistic stakeholder expectations: frame the POC as a prototype proving core value, and explain production will include Data 360, MuleSoft, and full-scale testing.
- Demo works for you but fails for the customer: usually missing permissions or undocumented settings. Provide detailed handoff documentation and make sure the customer's admin has the correct permissions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| POC (proof of concept) | A limited-scope functional prototype, here built in a sandbox in 1-4 weeks, that proves core value for a single use case. |
| SE (solutions engineer) | Role responsible for technical validation, scoping, and handoff, not full production delivery. |
| FDE (field delivery engineer) | Delivery resource engaged for Momentum Program customers or embedded delivery support, and for production implementation. |
| CSM (customer success manager) | Owns post-sale adoption support, training, governance, and optimization. |
| CCR (Customer Consumed Revenue) | Revenue model; full 3-year CCR models for CFOs are AE/specialist AE scope, not SE scope. |
| Developer Pro / Partial Copy sandbox | Sandbox types suggested for the build; Partial Copy includes sample data. Provisioning takes about 1-2 hours. |
| Containment rate | Percentage of interactions resolved without human escalation; target 70%+. |
| Failure rate | Percentage of interactions where the agent said "I don't know"; target under 10%. |
| Einstein Trust Layer | Setup area where PII masking is configured to keep sensitive fields such as emails and phone numbers from being exposed. |
| Data Analysis Subagent | Subagent that can be included in an agent build to use Semantic Models for broad context data retrieval. |
| Handoff Deck | A 10-slide deck covering summary, architecture, test results, limitations, roadmap, and next steps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what SEs do and do not do, and when to engage FDE, partner, or CSM.
- [ ] I can explain why sandbox POCs help close deals (hours to provision, 1-2 week build, value before signing).
- [ ] I can describe the three traits of a good POC use case and name the sweet-spot examples.
- [ ] I can list the steps to provision a sandbox (Setup > Sandboxes > New Sandbox; Developer Pro or Partial Copy; 1-2 hours).
- [ ] I can describe the five test categories and the target success metrics.
- [ ] I can list the handoff documentation items and the 10-slide deck structure.
- [ ] I can describe the troubleshooting fixes for accuracy, latency, PII exposure, expectations, and handoff failures.
- [ ] I know that Data 360, MuleSoft, and full-scale testing are positioned as production deployment items, so the sandbox POC proves only core value.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When you select a use case for a technical validation sandbox, which combination of factors identifies the sweet spot for a successful POC?

- [ ] A. High technical complexity, multicloud orchestration, and a 12-week implementation timeline.
- [x] **B. High business impact, low technical complexity, and a fast time to value of 1–2 weeks.** ✅
- [ ] C. Integration with legacy SAP systems, custom LLM fine-tuning, and long-term delivery goals.
- [ ] D. Low business risk, high data volume, and a requirement for embedded Field Delivery support.

**Answer:** B

> [!TIP]
>
> **Why:** The sweet spot is high business impact, low technical complexity, and fast time to value (build and validate in 1-2 weeks). The other options describe complex, long, or FDE/partner-scope work.

### Question 2

To ensure a seamless transition from a sandbox environment to production, which metadata and supporting materials should you include in the handoff documentation?

- [ ] A. The 3-year CCR model and the customer's procurement approval forms.
- [ ] B. A list of all 1,000+ concurrent test users and the original unmasked PII data logs.
- [x] **C. Architecture diagrams, agent instruction prompts, and documented custom actions with variables.** ✅
- [ ] D. The MuleSoft integration code for 20-year-old legacy systems and the CSM training schedule.

**Answer:** C

> [!TIP]
>
> **Why:** Handoff documentation includes the architecture diagram, exported agent instructions, and custom actions (Flows) with input/output variables. CCR models are not SE scope, unmasked PII should never be shared, and legacy MuleSoft integrations are outside the POC.

### Question 3

Which activities are within SE scope for Agentforce 360 implementations? (Select all that apply.)

- [x] **A. Configuring a 2-4 week pilot/POC agent** ✅
- [ ] B. Executing a 12-week production implementation
- [x] **C. Estimating consumption credits for deal sizing** ✅
- [x] **D. Validating integration patterns with customer systems** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** SEs build POCs, estimate consumption credits, and validate integration patterns. 12-week production implementations are FDE/partner scope.

### Question 4

Which use case is the best fit for a sandbox POC?

- [x] **A. An FAQ agent answering questions from existing Knowledge articles** ✅
- [ ] B. A multicloud agent needing Data 360, Agentforce Health, and Field Service
- [ ] C. An agent requiring MuleSoft integration with a 20-year-old SAP system
- [ ] D. An agent built with custom LLM fine-tuning

**Answer:** A

> [!TIP]
>
> **Why:** An FAQ agent using existing Knowledge articles is low in complexity and fast to build. The others are complex, partner/FDE-scope work.

### Question 5

Which set of targets does the unit recommend aiming for?

- [x] **A. 70%+ containment, under 3 seconds response, 4+ CSAT, under 10% failure rate** ✅
- [ ] B. 50% containment, under 10 seconds response, 3+ CSAT, under 25% failure rate
- [ ] C. 90% containment, under 1 second response, 5 CSAT, 0% failure rate
- [ ] D. 70%+ failure rate, 3 second response, 4+ CSAT, 10% containment

**Answer:** A

> [!TIP]
>
> **Why:** The recommended targets are 70%+ containment, under 3 seconds response time, 4+ average CSAT, and under 10% failure rate.

### Question 6

An agent exposes customers' emails and phone numbers in responses. What is the likely cause and fix?

- [ ] A. Instructions are too narrow; add more Knowledge articles
- [x] **B. PII masking isn't configured; define sensitive fields in the PII Masking menu of the Einstein Trust Layer in Setup** ✅
- [ ] C. The sandbox is Partial Copy; switch to Developer Pro
- [ ] D. Response time is too high; add SOQL filters

**Answer:** B

> [!TIP]
>
> **Why:** Exposed sensitive data indicates PII masking isn't configured correctly. Define the sensitive fields in Setup > Einstein Trust Layer > PII Masking, then test edge cases.

### Question 7

Your agent takes more than 5 seconds to respond. Which fixes does the unit suggest? (Select all that apply.)

- [x] **A. Add SOQL filters to custom actions** ✅
- [x] **B. Reduce record counts** ✅
- [x] **C. Use Knowledge article summaries instead of full-text retrieval** ✅
- [ ] D. Remove all security testing

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Slow responses usually come from inefficient custom actions or knowledge retrievals. Filtering, reducing records, and using summaries all help. Skipping security testing is not a fix.

### Question 8

The demo works for you but fails for the customer. What is the most common cause and remedy?

- [x] **A. Missing permissions or undocumented settings; create detailed handoff documentation and ensure the customer admin has the correct permissions** ✅
- [ ] B. The customer's Slack channel is private; make it public
- [ ] C. The CTO hasn't approved the budget; escalate to the AE
- [ ] D. The agent has too many Knowledge articles; delete some

**Answer:** A

> [!TIP]
>
> **Why:** The unit attributes this to missing permissions or undocumented settings, fixed with architecture diagrams, setup steps, and correct admin permissions.

### Question 9

Which of these is part of the 10-slide Handoff Deck?

- [x] **A. Slides 8-9: production deployment roadmap** ✅
- [ ] B. Slides 1-2: 3-year CCR model
- [ ] C. Slide 10: raw unmasked PII logs
- [ ] D. Slides 4-5: MuleSoft source code

**Answer:** A

> [!TIP]
>
> **Why:** Slides 8-9 cover the production deployment roadmap. Slide 1 is the executive summary, 2-3 architecture, 4-5 test results and sample conversations, 6-7 limitations and recommendations, and 10 next steps and stakeholder alignment.

### Question 10

A stakeholder expects the sandbox prototype to include every production feature, such as complex external integrations. How should you respond?

- [ ] A. Build all integrations in the sandbox immediately
- [x] **B. Frame the POC as a prototype proving core value and explain production will add Data 360, MuleSoft, and full-scale testing** ✅
- [ ] C. Skip the POC and go straight to production
- [ ] D. Promise a 12-week SE-led implementation

**Answer:** B

> [!TIP]
>
> **Why:** Manage expectations by framing the POC as proof of core value; complex integrations and full-scale testing belong to production, and SEs do not run long implementations.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A, C, D |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an Agent in a Sandbox](https://trailhead.salesforce.com/content/employee/modules/sandbox-project-implementation-and-handoff/build-an-agent-in-a-sandbox)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Sandbox Project Implementation and Handoff**](../README.md) · [↪️ Next **2️⃣ Calculate Your Project’s CCR**](../02-calculate-your-projects-ccr/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
