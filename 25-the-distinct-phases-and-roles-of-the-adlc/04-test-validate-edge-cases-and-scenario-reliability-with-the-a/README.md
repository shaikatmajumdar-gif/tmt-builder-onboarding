# Test: Validate Edge Cases and Scenario Reliability with the Agent Tester

> [!NOTE]
>
> Section 4 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Test: Validate Edge Cases and Scenario Reliability with the Agent Tester](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/test-validate-edge-cases-and-scenario-reliability-with-the-agent-tester)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the test phase of the Agent Development Lifecycle (ADLC) and the role of the agent tester. The tester acts like a simulator instructor: they go beyond simple happy-path conversations to create the edge cases and messy scenarios where a subagent might lose its way. Doing this before real-world contact confirms the agent follows its instructions and actions, avoids hallucinations, and keeps the deterministic logic the builder implemented intact under pressure. Because Agentforce runs on a unified platform, the tester can check how different subagents interact without stitching together fragmented tools. The unit takes about 5 minutes and ends by pointing to the next step, where the agent QA lead diagnoses subtle quality flaws that automated tests might miss.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **3️⃣ Build: Translate Business Objectives into Reality with the Agent Builder**](../03-build-translate-business-objectives-into-reality-with-the-ag/README.md) · [↪️ Next **5️⃣ Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead**](../05-evaluate-diagnose-pre-production-quality-issues-with-the-age/README.md)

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

### 1. Role of the agent tester

- The agent tester is like a simulator instructor. A pilot shouldn't meet a storm for the first time with passengers aboard, and an agent shouldn't meet unexpected behavior for the first time with real customers.
- The tester creates the specific scenarios where a subagent might lose its way.
- The goal is for the agent's responses to stay accurate even when faced with complex or unexpected human behavior.

### 2. Moving beyond simple conversations

- In the test phase the team goes beyond simple conversations to find the boundaries of the system.
- The tester looks for messy edge cases, which usually make a vibe-coded prototype fall apart.
- Tests confirm the agent adheres to its instructions and actions even when a customer gives conflicting information.

### 3. Risk avoided by rigorous scenario mapping

- Catching issues early helps the organization avoid the reputational risk of a hallucinating AI in a live environment.
- Scenario mapping is a systematic approach to failure prevention, not ad hoc chatting with the agent.

### 4. Reliability on the unified platform

- Agentforce operates on a unified platform, so the tester can validate how different subagents interact without stitching together fragmented tools.
- Systematic scenario testing confirms that the deterministic logic implemented by the builder holds up under pressure.
- This turns a risky experiment into a predictable business asset that leadership can trust, and it separates a flashy demo from a reliable member of the digital workforce.

### 5. What comes next

- Scenario validation is the first safety net.
- An agent can give a technically correct answer that is still poor quality. The agent QA lead diagnoses these subtle flaws that automated tests might miss before go-live.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent tester | The ADLC role that stress-tests the agent with edge cases and scenarios before it reaches real users, like a simulator instructor. |
| Edge case | A messy or unexpected situation, such as a customer giving conflicting information, that simple conversations don't reveal. |
| Vibe-coded prototype | A prototype that seems to work in simple conversations but falls apart on messy edge cases. |
| Deterministic logic | Logic implemented by the builder that must behave predictably and hold up under pressure during testing. |
| Unified platform | Agentforce's single platform, which lets the tester validate subagent interactions without stitching together fragmented tools. |
| Hallucination | An AI giving made-up or incorrect output, which creates reputational risk if it happens in a live environment. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the agent tester as a simulator instructor.
- [ ] I can say why edge cases and conflicting customer information matter.
- [ ] I can name the risk avoided: a hallucinating AI creating reputational risk in a live environment.
- [ ] I can explain how the unified platform helps validate subagent interactions.
- [ ] I know testing confirms the builder's deterministic logic holds up under pressure.
- [ ] I know the agent QA lead covers subtle quality flaws next.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

During the test phase, how is the agent tester similar to a simulator instructor?

- [ ] A. The agent tester trains the LLM on new data by simulating thousands of customer conversations automatically.
- [ ] B. The agent tester uses a flight simulator metaphor to explain the A/B testing API to executive stakeholders.
- [x] **C. The agent tester creates challenging edge cases before the agent reaches real users.** ✅
- [ ] D. The agent tester pilots the agent through the first 100 live customer sessions before handing it off to the agent supervisor.

**Answer:** C

> [!TIP]
>
> **Why:** Like a simulator instructor, the tester creates challenging scenarios and edge cases before the agent meets real users. The tester doesn't train the LLM, explain APIs, or run live sessions.

### Question 2

What specific risk does rigorous scenario testing during the test phase help an organization avoid in a live environment?

- [ ] A. Over-spending on API calls when the agent handles too many simultaneous customer requests at scale
- [ ] B. The chief AI officer setting unrealistic success criteria that the agent cannot meet under normal operating conditions
- [x] **C. A hallucinating or instruction-violating AI reaching real customers and creating reputational risk for the business** ✅
- [ ] D. The agent builder inadvertently writing Agent Script rails that are too restrictive for probabilistic reasoning to function

**Answer:** C

> [!TIP]
>
> **Why:** Catching issues early avoids the reputational risk of a hallucinating AI, or one that violates its instructions, in a live environment. The other options describe cost, goal-setting, or builder concerns that the unit doesn't tie to this risk.

### Question 3

Which kind of problem is the agent tester MOST focused on finding?

- [x] **A. Messy edge cases that make a vibe-coded prototype fall apart** ✅
- [ ] B. Only the simplest happy-path conversations
- [ ] C. Marketing cookie settings
- [ ] D. Billing errors in the org

**Answer:** A

> [!TIP]
>
> **Why:** The tester moves beyond simple conversations to find edge cases and messy failure modes.

### Question 4

Why does the unified platform help the tester?

- [ ] A. It removes the need for any testing
- [x] **B. It lets the tester validate how different subagents interact without stitching together fragmented tools** ✅
- [ ] C. It guarantees the agent never hallucinates
- [ ] D. It replaces the builder's deterministic logic

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce's unified platform lets the tester check subagent interactions in one place. It doesn't remove the need for testing or guarantee no hallucinations.

### Question 5

What does systematic scenario testing confirm about the builder's work?

- [x] **A. That deterministic logic holds up under pressure** ✅
- [ ] B. That the agent has the largest possible knowledge base
- [ ] C. That the agent can ignore instructions when customers disagree
- [ ] D. That the prototype is a flashy demo

**Answer:** A

> [!TIP]
>
> **Why:** Testing confirms the deterministic logic the builder implemented holds up under pressure.

### Question 6

A customer gives conflicting information during a test. What should the agent do?

- [x] **A. Adhere to its instructions and actions** ✅
- [ ] B. Abandon its instructions to please the customer
- [ ] C. Invent an answer
- [ ] D. End every conversation

**Answer:** A

> [!TIP]
>
> **Why:** Scenario testing checks that the agent adheres to its instructions and actions even when the customer provides conflicting information.

### Question 7

What separates a flashy demo from a permanent, reliable member of the digital workforce?

- [ ] A. A more impressive voice
- [x] **B. Rigorous, systematic testing** ✅
- [ ] C. Fewer subagents
- [ ] D. Skipping the test phase

**Answer:** B

> [!TIP]
>
> **Why:** The rigor of testing turns a risky experiment into a predictable business asset leadership can trust.

### Question 8

Which are true of the test phase? Select all that apply.

- [x] **A. It explores the boundaries of the system beyond simple conversations.** ✅
- [x] **B. It helps ensure responses stay accurate with unexpected human behavior.** ✅
- [ ] C. It replaces the agent QA lead's need to find subtle quality flaws.
- [ ] D. It exposes the agent to real customers first so failures can be found live.

**Answer:** A, B

> [!TIP]
>
> **Why:** Testing explores boundaries and keeps responses accurate under unexpected behavior. It is only the first safety net. The QA lead still diagnoses subtle flaws, and testing happens before real-world contact.

### Question 9

What does the next unit's agent QA lead address?

- [x] **A. Technically correct answers that are still poor quality, which automated tests might miss** ✅
- [ ] B. Writing the initial agent prompts
- [ ] C. Setting up cookies
- [ ] D. Deploying the agent to production

**Answer:** A

> [!TIP]
>
> **Why:** The unit closes by noting that the agent QA lead diagnoses subtle flaws, such as poor-quality but technically correct answers, that automated tests might miss.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | A, B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Test: Validate Edge Cases and Scenario Reliability with the Agent Tester](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/test-validate-edge-cases-and-scenario-reliability-with-the-agent-tester)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **3️⃣ Build: Translate Business Objectives into Reality with the Agent Builder**](../03-build-translate-business-objectives-into-reality-with-the-ag/README.md) · [↪️ Next **5️⃣ Evaluate: Diagnose Pre-Production Quality Issues with the Agent QA Lead**](../05-evaluate-diagnose-pre-production-quality-issues-with-the-age/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
