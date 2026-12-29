# Learn Best Practices for Agentforce 360 Configuration

> [!NOTE]
>
> Section 1 of 4 · Module [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features) · original page: [Learn Best Practices for Agentforce 360 Configuration](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/learn-best-practices-for-agentforce-360-configuration)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches an architect's framework for configuring Agentforce 360 at enterprise scale. You first decide WHAT you are invoking (a simple prompt, an AI workflow, or an agentic process). Then you decide HOW to invoke it, using one of three patterns: A (User-Driven), B (Data-Driven) or C (External-Driven). The unit also covers the Flow vs. Apex rule, the security-first checklist, Data 360 as a foundation, the learning architecture pattern, multi-channel strategy, the three-tier consumption model, and real-world success patterns. The goal is to match the right pattern to the right business problem so solutions are powerful, scalable, maintainable and cost-aware.

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [↪️ Next **2️⃣ Complete the Initial Agentforce 360 Setup**](../02-complete-the-initial-agentforce-360-setup/README.md)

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

### 1. Learning objectives and mindset

- Apply best practices for configuring and implementing Agentforce.
- Set up Agentforce from initial configuration to end-user experience.
- Tailor setup to customer requirements and technical discovery, and ensure a smooth implementation.
- Agentforce is described as a conductor orchestrating business processes, data sources and user experiences. The skill is knowing when, why and how to invoke AI strategically.
- Agentic workflows move from pre-defined, static workflows to dynamic, goal-driven, autonomous processes.

### 2. Question 1: What are we invoking?

- Not every AI use case needs a full agent. Over-engineering drives up cost and complexity.
- Simple Prompt: a single, stateless 'turn' with an LLM. It can generate, summarize and classify. Example: draft a follow-up email. Analogy: a calculator.
- AI Workflow: a pre-defined, multi-step sequence that orchestrates prompts, data and actions. Example: Research Account (read CRM data, search the web, analyze and summarize, then update records). Analogy: a recipe.
- Agentic Process: a dynamic, stateful process with a goal. It can reason, plan, use tools and self-correct. Example: Triage Case (classify, find the policy, then draft a reply, escalate or launch a process). Analogy: a chef.

### 3. Question 2: How are we invoking it? The three patterns

- The 'how' is a strategic choice. It affects user experience, scalability and the consumption model.
- Pattern A, User-Driven: initiated directly by an end-user action such as a button click or chat interaction. It is the core of the 'unlimited, per-user' SKUs, and these actions are unmetered for licensed customers. It creates daily value, speeds adoption and gets organizations 'thinking in AI'.
- Pattern A examples: on-demand generation (a button gives an immediate response from a simple prompt or AI workflow) and on-demand agent-work (a button invokes a full agentic process for complex tasks).
- Pattern A technical options: Flow uses a Screen Flow, or a Quick Action calling an Auto-Launched Flow with the 'AI Agent action' element. Apex uses a custom LWC calling an `@AuraEnabled` Apex controller with `Invocable.Action.createCustomAction('generateAiAgentResponse', agentApiName)`.
- Pattern B, Data-Driven: initiated by data changes (triggers) or system schedules. It is the primary engine for business transformation and scalable AI consumption. It is always metered (consumes credits) regardless of user license, and each use case automates high-volume manual tasks.
- Pattern B sub-patterns: record-triggered automation (create and update events), scheduled and batch automation (fixed schedules over large volumes), and learning architecture (AI workflows extract insights from CRM data at scale).
- Pattern B best practice: place agent invocation in a 'Run Asynchronously' path. This prevents Flow timeouts and lets user saves complete instantly.
- Pattern C, External-Driven: initiated by external systems, extending Agentforce beyond internal users. It suits high-scale, customer-facing applications, is always metered, and enables custom-branded AI experiences and enterprise integration.
- Pattern C has two implementation styles. The conversational style is for smart chat experiences, is stateful (has memory), and retains the full history and context across multiple messages. The task-based style executes single automated tasks, is stateless (no memory), and treats every system call as a fresh, independent instruction.

### 4. Advanced architectural foundations

- Enterprise Agentic Architecture: successful AI needs architectural thinking about data flow, security boundaries and integration patterns that scale, not just deploying models.
- Agent development lifecycle: agents are software products. Follow conception (ideation), design (prototyping), development (testing) and production (monitoring and iteration).
- Agentic patterns and implementation: guidance on when to use each approach, from simple prompts to multi-agent orchestration, with a focus on Agentforce and Salesforce platform integration points.
- Flow vs. Apex principle: always use Flow, until you must use Apex.
- Use Flow for speed-to-value, declarative and linear processes, record-triggered or scheduled automation, Screen Flows for guided processes, and exposing a simple process via the Flow REST API.
- Use Apex for complex bespoke logic Flow can't express, high-volume data (over 50k records) needing Batch Apex, fine-grained control over agent calls, a custom LWC with a complex UI, and a custom `@RestResource` API for complex integrations.

### 5. Security-first configuration and Data 360

- Establish the trust foundation before building any agent.
- Trust Layer: verify zero data retention policies are active.
- Permissions: define strict user access controls using the Agent User Profile.
- Governance: establish data ownership and audit trails.
- Compliance: align with industry requirements such as HIPAA, SOX and GDPR.
- Data 360 is architectural, not optional. Every Agentforce deployment requires it for Knowledge RAG (from the customer's knowledge base), agent analytics (dashboards proving ROI and deflection rates) and learning architecture (structured data extraction and insights).

### 6. Advanced implementation patterns

- Learning architecture is a high-consumption pattern. AI workflows extract insights from CRM data and save structured intelligence.
- Service Pain Point Extractor: triggered by case closure or transcript creation. The AI workflow reads the conversation, identifies and categorizes pain points, and saves structured data to a custom object for reporting and agent grounding.
- Competitor Intelligence Extractor: triggered by an email message received or a task logged. The AI workflow identifies competitor mentions, sentiment and context, and links the intelligence to opportunities.
- Multi-modal channel strategy: deploy the same agent brain across channels with channel-specific optimizations.
- WhatsApp: mobile-first, short responses, rich media.
- Voice: natural interruption handling, pronunciation customization.
- Web Chat: interactive components, visual elements, guided flows.
- Employee channels: Slack integration, mobile app deployment.

### 7. Consumption model strategy

- Tier 1 (Foundation): Salesforce Foundations entitlement. It includes 1,000 conversations and 200,000 Einstein Requests at no cost.
- Tier 2 (Standard): Flex Credits Pack at $500 per 100,000 Flex Credits. One action = 20 Flex Credits ($0.10) in Production and 16 Flex Credits ($0.08) in Sandbox.
- Tier 3 (Enterprise): custom scoping with Data 360 specialists for high-volume implementations.
- Legacy Data Cloud Provisioning and Starter SKUs go end-of-sale for net new accounts on August 1, 2026.

### 8. Real-world success patterns and conclusion

- Service transformation: before, cases were routed by basic rules and manually triaged. After, an Agentforce agent handles intake, triages and resolves common issues autonomously, and learning architecture extracts insights for continuous improvement.
- Sales acceleration: a Pattern B nightly Opportunity Health Scan identifies risks, updates scores and creates tasks. Pattern A adds on-demand account research and territory planning. The result is scalable pipeline management with predictable AI consumption.
- Recommended customer journey: start with Pattern A to drive adoption, identify Pattern B opportunities for transformation and scalable consumption, then use Pattern C to scale to external users and custom applications.
- Next step after this unit: execute the initial Agentforce 360 setup sequence so agents can access complete customer context.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Simple Prompt | A single, stateless turn with an LLM, used to generate, summarize or classify. The 'calculator'. |
| AI Workflow | A pre-defined, multi-step sequence orchestrating prompts, data and actions. The 'recipe'. |
| Agentic Process | A dynamic, stateful, goal-driven process that can reason, plan, use tools and self-correct. The 'chef'. |
| Pattern A (User-Driven) | Invocation initiated by an end-user action, such as a button click or chat. Unmetered for licensed users on unlimited per-user SKUs. |
| Pattern B (Data-Driven) | Invocation initiated by data changes or schedules. Always metered, and the engine for scalable automation. |
| Pattern C (External-Driven) | Invocation initiated by external systems for customer-facing or custom applications. Always metered. It can be stateful (conversational) or stateless (task-based). |
| Run Asynchronously path | A record-triggered Flow path where agent invocation should be placed. It avoids Flow timeouts and lets saves finish instantly. |
| Learning architecture | A pattern where AI workflows extract structured insights from CRM data at scale and save them, for example to a custom object. |
| Data 360 | The architectural foundation required for every Agentforce deployment. It supports Knowledge RAG, agent analytics and learning architecture. |
| Trust Layer | The security foundation where zero data retention policies should be verified as active. |
| Agent User Profile | The profile used to define strict user access controls for an agent. |
| Flex Credits | The consumption currency. One action costs 20 credits ($0.10) in Production or 16 credits ($0.08) in Sandbox. |
| RAG | Retrieval-Augmented Generation, which grounds responses in the customer's knowledge base. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the difference between a Simple Prompt, an AI Workflow and an Agentic Process.
- [ ] I can describe Patterns A, B and C, their triggers and their metering.
- [ ] I know to use a Run Asynchronously path for agent invocation in Pattern B.
- [ ] I can distinguish stateful (conversational) from stateless (task-based) Pattern C implementations.
- [ ] I can apply 'Always use Flow, until you must use Apex' and list when Apex is needed.
- [ ] I can list the security checklist items and the reasons Data 360 is required.
- [ ] I can describe the learning architecture examples and channel-specific optimizations.
- [ ] I can recall the three consumption tiers and the Flex Credit costs per action.
- [ ] I can recommend the order of Patterns A, B and C for a customer's AI journey.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A customer wants to automatically extract competitor mentions from incoming emails and log them to a custom object for sales analysis. Which invocation pattern should you recommend?

- [ ] A. Pattern A (User-Driven) with a Quick Action that reps click to manually analyze competitor intelligence from their emails.
- [x] **B. Pattern B (Data-Driven) with a record-triggered flow that runs asynchronously when EmailMessage records are created to invoke an AI workflow.** ✅
- [ ] C. Pattern C (External-Driven) using the Conversational API to maintain stateful memory of all competitor mentions across email threads.
- [ ] D. Pattern A (User-Driven) with a Screen Flow that guides sales reps through a step-by-step process to identify and categorize competitors.

**Answer:** B

> [!TIP]
>
> **Why:** The task is automatic and triggered by data (a new email), so it fits Pattern B. A record-triggered flow with a Run Asynchronously path invokes the AI workflow without blocking saves. Options A and D require manual user action, so they are not automatic. Pattern C is for external systems, and stateful memory isn't needed here.

### Question 2

Which capability is a dynamic, stateful process with a goal that can reason, plan, use tools and self-correct?

- [ ] A. Simple Prompt
- [ ] B. AI Workflow
- [x] **C. Agentic Process** ✅
- [ ] D. Screen Flow

**Answer:** C

> [!TIP]
>
> **Why:** An Agentic Process (the 'chef') is stateful and goal-driven. A Simple Prompt is a single stateless turn, and an AI Workflow is a pre-defined multi-step sequence.

### Question 3

Which statements about metering are correct?

- [x] **A. Pattern A actions are unmetered for licensed customers on unlimited per-user SKUs.** ✅
- [x] **B. Pattern B processes are always metered regardless of user license.** ✅
- [x] **C. Pattern C is always metered.** ✅
- [ ] D. Pattern B is unmetered if the user has a license.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Pattern A is unmetered for licensed users. Patterns B and C are always metered (they consume credits) regardless of license.

### Question 4

What is the best practice when invoking an agent from a record-triggered flow in Pattern B?

- [ ] A. Invoke it synchronously in the before-save path.
- [x] **B. Place the invocation in a 'Run Asynchronously' path.** ✅
- [ ] C. Use a Screen Flow.
- [ ] D. Invoke it only from Batch Apex.

**Answer:** B

> [!TIP]
>
> **Why:** The Run Asynchronously path prevents Flow timeouts and lets the user's save complete instantly. Synchronous invocation risks timeouts, and Screen Flows are user-facing.

### Question 5

In Pattern C, which implementation style is stateless and treats each call as an independent, one-time instruction?

- [ ] A. Conversational, for smart chat experiences
- [x] **B. Task-based, for single automated tasks** ✅
- [ ] C. Both styles are stateless
- [ ] D. Neither style is stateless

**Answer:** B

> [!TIP]
>
> **Why:** The task-based style executes single automated tasks with no memory. The conversational style is stateful and retains the history and context of the conversation.

### Question 6

Which scenario justifies using Apex over Flow?

- [ ] A. A linear declarative process that is record-triggered
- [x] **B. Processing more than 50k records that needs Batch Apex** ✅
- [ ] C. A simple guided process using a Screen Flow
- [ ] D. Exposing a simple process through the Flow REST API

**Answer:** B

> [!TIP]
>
> **Why:** The principle is 'Always use Flow, until you must use Apex'. High-volume processing (over 50k records) needing Batch Apex is one of the cases that requires Apex. The other options are Flow use cases.

### Question 7

Which items belong on the essential security checklist before building an agent?

- [x] **A. Verify zero data retention policies in the Trust Layer** ✅
- [x] **B. Define access controls with the Agent User Profile** ✅
- [x] **C. Establish data ownership and audit trails** ✅
- [ ] D. Skip compliance until after launch

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The checklist covers the Trust Layer, Permissions (Agent User Profile), Governance (ownership and audit trails) and Compliance (HIPAA, SOX, GDPR). Compliance must be aligned up front, not deferred.

### Question 8

Why is Data 360 described as architectural, not optional, for Agentforce?

- [x] **A. It is required for Knowledge RAG, agent analytics and learning architecture** ✅
- [ ] B. It replaces the Einstein Trust Layer
- [ ] C. It is only needed for Pattern C
- [ ] D. It is only needed in Sandbox

**Answer:** A

> [!TIP]
>
> **Why:** Every Agentforce deployment requires Data 360 for Knowledge RAG, agent analytics (ROI and deflection dashboards) and learning architecture. It is not limited to one pattern and does not replace the Trust Layer.

### Question 9

In the consumption model, how many Flex Credits does one action cost in Production, and in Sandbox?

- [x] **A. 20 in Production, 16 in Sandbox** ✅
- [ ] B. 16 in Production, 20 in Sandbox
- [ ] C. 20 in both
- [ ] D. 100 in Production, 80 in Sandbox

**Answer:** A

> [!TIP]
>
> **Why:** One action is 20 Flex Credits ($0.10) in Production and 16 Flex Credits ($0.08) in Sandbox.

### Question 10

What is the recommended order for leading a customer on their AI journey?

- [ ] A. Start with Pattern C, then B, then A
- [x] **B. Start with Pattern A for adoption, identify Pattern B for transformation, then use Pattern C for external scale** ✅
- [ ] C. Start with Pattern B only
- [ ] D. Deploy full agents everywhere first

**Answer:** B

> [!TIP]
>
> **Why:** Start with Pattern A to drive adoption and quick value, then add Pattern B for transformation and scalable consumption, then Pattern C to extend to external users. Deploying full agents everywhere ignores the warning that over-engineering raises cost and complexity.

### Question 11

A user needs a quick draft of a follow-up email on demand. What is the most appropriate approach?

- [ ] A. A full agentic process triggered nightly
- [x] **B. A Simple Prompt invoked through a user-driven action (Pattern A)** ✅
- [ ] C. A custom Batch Apex job
- [ ] D. A stateful Pattern C conversational API

**Answer:** B

> [!TIP]
>
> **Why:** Drafting an email is a single stateless generation task, so a Simple Prompt fits. A user-initiated button (Pattern A) avoids over-engineering. A full agent, Batch Apex or Pattern C would add cost and complexity.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A, B, C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | A |
| 9 | A |
| 10 | B |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn Best Practices for Agentforce 360 Configuration](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/learn-best-practices-for-agentforce-360-configuration)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [↪️ Next **2️⃣ Complete the Initial Agentforce 360 Setup**](../02-complete-the-initial-agentforce-360-setup/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
