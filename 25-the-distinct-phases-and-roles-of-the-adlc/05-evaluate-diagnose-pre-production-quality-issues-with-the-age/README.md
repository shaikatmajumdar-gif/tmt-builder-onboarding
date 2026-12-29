# Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead

> [!NOTE]
>
> Section 5 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/evaluate-diagnose-pre-production-quality-issues-with-the-agent-qa-lead)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the evaluate phase of the Agent Development Lifecycle (ADLC) and the role of the agent QA lead. The QA lead diagnoses quality issues while the agent is still in preproduction. These are issues where an answer is technically correct but misses the intended tone, context or business standard. You will learn how accuracy differs from effectiveness, how custom scoring evals turn a subjective vibe check into a verifiable score, and how the QA lead hunts for hallucinations and logic gaps and works with the agent builder to fix instructions. The unit takes about 5 minutes.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **4️⃣ Test: Validate Edge Cases and Scenario Reliability with the Agent Tester**](../04-test-validate-edge-cases-and-scenario-reliability-with-the-a/README.md) · [↪️ Next **6️⃣ Deploy: Move Pilots to Production with Enterprise Quality Gates**](../06-deploy-move-pilots-to-production-with-enterprise-quality-gat/README.md)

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

- Distinguish between accuracy and effectiveness in agent output.
- Explain how custom scoring evals let the QA lead define business-specific success criteria.

### 2. Refining the agentic voice before it reaches the customer

- A technically correct answer isn't always a high-quality one. A response can be factually true but miss the intended tone or context.
- The agent QA lead identifies and diagnoses these quality issues while the agent is in preproduction.
- The QA lead acts as the final curator of the agent's digital personality.
- They analyze the delta between the subagent's output and the desired business standard so the agent represents the brand well.
- This phase moves beyond pass-fail testing into qualitative excellence.

### 3. Accuracy versus effectiveness

- Think of the evaluate phase as a rehearsal before opening night. The agent tester checks whether the agent can follow the script (accuracy). The QA lead checks whether the performance lands with the audience (effectiveness).
- The QA lead looks for subtle flaws, such as a response that is too robotic or a subagent that gives too much unnecessary detail.
- This diagnostic work keeps a vibe-coded feel from leaking into a professional environment.
- The goal is an agent that doesn't just solve the problem but does so in a way that builds customer trust.

### 4. Custom scoring evals

- Custom scoring evals define exactly what a good outcome looks like for specific scenarios.
- The evaluators score every interaction against business-specific criteria, such as empathy in a support case or precision in a sales quote.
- They move evaluation from a subjective vibe check to a verifiable score.

### 5. Preventing hallucinations with rigorous review

- The QA lead hunts for hallucinations or logic gaps that survived the initial build.
- They analyze why a specific response failed and work with the agent builder to adjust the instructions.
- This feedback loop creates a predictable business asset. By the end of the phase, the agent has been scrubbed of the unpredictability that plagues standalone LLM prototypes.
- Leadership can deploy with confidence: they no longer hope the agent behaves, they verify that it will.
- The next topic is the quality gates required to move a pilot into a high-stakes production environment.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent QA lead | The ADLC role that diagnoses qualitative quality issues, such as tone, excess detail, hallucinations and logic gaps, in preproduction. |
| Evaluate phase | The ADLC phase, compared to a rehearsal before opening night, where agent quality is judged against business standards before release. |
| Custom scoring eval | An evaluator that scores every interaction against business-specific criteria, such as empathy or precision, to give a verifiable score. |
| Accuracy | Whether the agent's output is factually correct and follows the script. The agent tester primarily checks this. |
| Effectiveness | Whether a response lands well with the audience: right tone, context and level of detail, in a way that builds trust. |
| Hallucination | A fabricated or unsupported agent response that the QA lead looks for during review. |
| Vibe-coded feel | An unpolished, unpredictable quality that the evaluate phase prevents from leaking into a professional environment. |
| Delta | The gap between the subagent's output and the desired business standard, which the QA lead analyzes. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the difference between accuracy (tester) and effectiveness (QA lead).
- [ ] I can describe the QA lead's role as the final curator of the agent's digital personality.
- [ ] I can give examples of subtle flaws: robotic tone and unnecessary detail.
- [ ] I can explain how custom scoring evals replace a vibe check with a verifiable score.
- [ ] I can name example criteria: empathy in support and precision in sales quotes.
- [ ] I can describe how the QA lead and agent builder work together to fix hallucinations and logic gaps.
- [ ] I know that this phase happens in preproduction, before quality gates for production.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

An agent’s response to a billing dispute is factually correct but uses a robotic, impersonal tone that doesn’t reflect the company’s brand voice. Which role is responsible for catching this type of issue during the ADLC?

- [ ] A. Agent tester, whose job is to validate that agent responses are accurate across diverse test scenarios
- [ ] B. Agent builder, who adjusts the deterministic sandwich to produce more natural-sounding outputs
- [x] **C. Agent QA lead, who diagnoses qualitative flaws like robotic tone that pass automated testing but fall below business standards** ✅
- [ ] D. Agent supervisor, who monitors live sessions and flags tone issues as they occur in production

**Answer:** C

> [!TIP]
>
> **Why:** The QA lead diagnoses qualitative flaws, such as robotic tone, in preproduction. The tester checks accuracy. The builder fixes issues after they are diagnosed. A supervisor in production would be too late, because this phase happens before the customer sees the agent.

### Question 2

How do custom scoring evals improve upon subjective quality review in the evaluate phase?

- [ ] A. They automatically rewrite subagent instructions when a score falls below a set threshold, removing the QA lead from the process.
- [ ] B. They measure token counts and response speed to produce a composite efficiency score for each subagent.
- [x] **C. They score every interaction against business-specific criteria—such as empathy in support or precision in sales quotes—replacing a vibe check with a verifiable, repeatable standard.** ✅
- [ ] D. They compare each agent response against competitor chatbots to ensure Agentforce scores higher on industry benchmarks.

**Answer:** C

> [!TIP]
>
> **Why:** Custom scoring evals score interactions against business-specific criteria, which turns a subjective vibe check into a verifiable score. The QA lead stays involved and works with the builder. The evals are not about speed, token counts or competitor benchmarks.

### Question 3

Which analogy does the unit use to contrast the agent tester with the QA lead?

- [x] **A. The tester checks that the agent can follow the script, and the QA lead checks that the performance lands with the audience.** ✅
- [ ] B. The tester writes the script, and the QA lead memorizes it.
- [ ] C. The tester sells the product, and the QA lead supports it.
- [ ] D. The tester deploys the agent, and the QA lead monitors it.

**Answer:** A

> [!TIP]
>
> **Why:** The evaluate phase is likened to a rehearsal before opening night. The tester checks script-following (accuracy) and the QA lead checks audience impact (effectiveness).

### Question 4

Which of these is a flaw the QA lead looks for that an accuracy check might miss? Select all that apply.

- [x] **A. A response that is too robotic** ✅
- [x] **B. A subagent that gives too much unnecessary detail** ✅
- [x] **C. A response that misses the intended context** ✅
- [ ] D. A response with the wrong CSS color

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The QA lead looks for subtle effectiveness flaws such as robotic tone, excess detail and missed context. CSS color is not discussed and is unrelated.

### Question 5

When does the QA lead diagnose quality issues?

- [ ] A. Only after the agent is live in production
- [x] **B. While the agent is still in preproduction** ✅
- [ ] C. Before any agent is built
- [ ] D. Only when customers complain

**Answer:** B

> [!TIP]
>
> **Why:** The QA lead catches issues in preproduction, before the agent reaches customers.

### Question 6

What does the QA lead do after analyzing why a specific response failed?

- [ ] A. Deletes the agent
- [x] **B. Works with the agent builder to adjust the instructions** ✅
- [ ] C. Waits for customers to report it
- [ ] D. Disables all scoring evals

**Answer:** B

> [!TIP]
>
> **Why:** The feedback loop between QA lead and agent builder, where instructions are adjusted, creates a predictable business asset.

### Question 7

What is the main benefit of rigorous review for leadership?

- [ ] A. They can hope the agent behaves well.
- [x] **B. They can verify that the agent will behave as expected and deploy with confidence.** ✅
- [ ] C. They no longer need any business criteria.
- [ ] D. They avoid needing production quality gates.

**Answer:** B

> [!TIP]
>
> **Why:** By the end of the phase the agent has been scrubbed of LLM-prototype unpredictability, so leaders verify behavior rather than hope. Quality gates for production are still the next topic.

### Question 8

Which pair is an example of business-specific criteria for custom scoring evals?

- [x] **A. Empathy in a support case and precision in a sales quote** ✅
- [ ] B. Server uptime and database size
- [ ] C. Number of Apex classes and page layouts
- [ ] D. Token count and latency

**Answer:** A

> [!TIP]
>
> **Why:** The unit gives empathy in support and precision in sales quotes as examples. The other options are technical metrics, not the business-specific qualitative criteria described.

### Question 9

Why does the unit say the evaluate phase moves beyond pass-fail testing?

- [ ] A. Because pass-fail tests are never used in the ADLC
- [x] **B. Because it also assesses qualitative excellence, such as tone, brand fit and trust, not only whether an answer is right** ✅
- [ ] C. Because the QA lead replaces the agent builder
- [ ] D. Because hallucinations are acceptable if the tone is good

**Answer:** B

> [!TIP]
>
> **Why:** A correct answer can still fail on tone, context or detail. The QA lead evaluates these qualities so the agent represents the brand and builds trust.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/evaluate-diagnose-pre-production-quality-issues-with-the-agent-qa-lead)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **4️⃣ Test: Validate Edge Cases and Scenario Reliability with the Agent Tester**](../04-test-validate-edge-cases-and-scenario-reliability-with-the-a/README.md) · [↪️ Next **6️⃣ Deploy: Move Pilots to Production with Enterprise Quality Gates**](../06-deploy-move-pilots-to-production-with-enterprise-quality-gat/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
