# Plan: Define Measurable Success Criteria with the Chief AI Officer

> [!NOTE]
>
> Section 2 of 9 · Module [The Distinct Phases and Roles of the ADLC](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc) · original page: [Plan: Define Measurable Success Criteria with the Chief AI Officer](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/plan-define-measurable-success-criteria-with-the-chief-ai-officer)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the plan phase of the Agent Development Lifecycle (ADLC). In this phase a business defines what the agent is for and which measurable business outcomes it must drive. The chief AI officer translates executive strategy into measurable agent outcomes. The team then uses scenario mapping to set the agent's boundaries and produce clear requirements for the build phase. Finally, the team uses the Salesforce catalog to identify the data, metadata, prebuilt subagents and actions the agent needs. The aim is to avoid building an agent that is impressive in a vacuum but useless in a real workflow.

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **1️⃣ Design: Map Metadata with the Salesforce Catalog**](../01-design-map-metadata-with-the-salesforce-catalog/README.md) · [↪️ Next **3️⃣ Build: Translate Business Objectives into Reality with the Agent Builder**](../03-build-translate-business-objectives-into-reality-with-the-ag/README.md)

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

### 1. Set the North Star for Agentic Operations

- The plan phase is where a business defines the agent's purpose and the specific business outcomes it must drive.
- Building without a clear definition of success is like building a skyscraper without a blueprint.
- Planning prevents the trap of a tool that is impressive in a vacuum but useless in a real workflow.
- Planning is the difference between a science project and a predictable business asset.

### 2. Align Executive Vision with the Chief AI Officer

- The chief AI officer leads the plan phase by translating high-level business objectives into measurable agent outcomes.
- They make sure the agent's goals align with the company's broader strategy, for example reducing case volume or increasing upsell opportunities.
- This alignment makes the agent a revenue-driver rather than a cost-center.
- Without this executive mandate, agents often lack the access to data or systems they need to be effective.

### 3. Architect Reliability Through Scenario Mapping

- Once intent is clear, the team architects the agent's boundaries through scenario mapping.
- Scenario mapping is like building a flight simulator for your AI before it ever touches the sky.
- Defining scenarios early creates a clear set of requirements for the build phase.
- This moves the organization away from reactive patching and toward intentional engineering.

### 4. Design the Technical Architecture with the Salesforce Catalog

- With the mission defined, the team maps out technical requirements and uses the Salesforce catalog to identify the exact data and metadata the agent needs.
- Instead of starting from a blank page, the team selects from a library of prebuilt subagents and actions. This builds the agent on existing business logic rather than unproven experiments.
- This is the stage where a general idea becomes a specific technical blueprint.
- The catalog grounds every part of the agent in authoritative data from the start.
- It lets the agent builder see which systems are available for connection before configuration begins.
- This proactive design prevents the technical debt that often stalls vibe-coded projects.
- The next phase has the agent builder use deterministic logic to turn the blueprints into a working agent, which avoids vibe-coding.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Plan phase | The ADLC phase where a business defines the agent's purpose, measurable success criteria and the business outcomes it must drive. |
| Chief AI officer | The executive who leads the plan phase by translating business objectives into measurable agent outcomes and aligning them with company strategy. |
| Scenario mapping | Defining the scenarios an agent must handle early on. It sets the agent's boundaries and creates clear requirements for the build phase. |
| Salesforce catalog | A library of prebuilt subagents and actions. The team uses it to identify the data and metadata an agent needs and the systems available for connection. |
| Vibe-coding | Building an agent without a clear plan or deterministic logic. It tends to create technical debt that stalls projects. |
| Reactive patching | Fixing problems as they appear because boundaries and requirements weren't defined up front. Scenario mapping helps prevent it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why the plan phase prevents building a science project instead of a business asset.
- [ ] I can describe the chief AI officer's role in translating business objectives into measurable agent outcomes.
- [ ] I can explain why an executive mandate matters for data and system access.
- [ ] I can describe how scenario mapping defines boundaries and requirements for the build phase.
- [ ] I can explain how scenario mapping moves a team from reactive patching to intentional engineering.
- [ ] I can explain how the Salesforce catalog supports technical design and avoids technical debt.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary risk of skipping the plan phase and moving directly from design to build?

- [ ] A. The agent builder lacks access to the Salesforce catalog and is forced to start from a blank slate.
- [ ] B. The agent tester will have no edge cases to validate, making the testing phase impossible to complete.
- [x] **C. The team builds an agent that might be technically impressive but lacks alignment to specific business outcomes, resulting in a science project rather than a predictable business asset.** ✅
- [ ] D. The A/B Testing API cannot function without a formally documented success criteria baseline to compare against.

**Answer:** C

> [!TIP]
>
> **Why:** Without the plan phase, the agent can be impressive in a vacuum but not tied to business outcomes, which makes it a science project rather than a predictable business asset. The other options describe consequences the unit doesn't claim.

### Question 2

What does scenario mapping during the plan phase specifically prevent in later ADLC stages?

- [ ] A. It prevents the agent supervisor from needing to intervene in live production sessions.
- [ ] B. It prevents the LLM from producing hallucinations by caching all possible responses in advance.
- [x] **C. It prevents reactive patching by defining the agent’s boundaries and creating a clear set of requirements before build begins.** ✅
- [ ] D. It prevents the chief AI officer from needing to review agent performance data during the control and orchestrate phase.

**Answer:** C

> [!TIP]
>
> **Why:** Scenario mapping defines boundaries and requirements early. This moves the organization from reactive patching to intentional engineering. It doesn't cache responses or remove later oversight.

### Question 3

What is the chief AI officer's main role in the plan phase?

- [ ] A. Writing the agent's Apex code
- [x] **B. Translating high-level business objectives into measurable agent outcomes** ✅
- [ ] C. Running the agent's production tests
- [ ] D. Configuring prebuilt actions in the catalog

**Answer:** B

> [!TIP]
>
> **Why:** The chief AI officer leads the effort by turning executive objectives into measurable agent outcomes aligned with company strategy. Coding, testing and configuration belong to other roles and phases.

### Question 4

Which are examples of business goals the chief AI officer might align an agent with?

- [x] **A. Reducing case volume** ✅
- [x] **B. Increasing upsell opportunities** ✅
- [ ] C. Replacing the Salesforce catalog
- [ ] D. Eliminating the need for scenario mapping

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit names reducing case volume and increasing upsell opportunities as strategic goals. The other two aren't goals described in the unit.

### Question 5

Why does the executive mandate matter for an agent?

- [x] **A. Without it, agents often lack access to the data or systems they need to be effective.** ✅
- [ ] B. It removes the need for a build phase.
- [ ] C. It guarantees the agent never hallucinates.
- [ ] D. It automatically generates subagents.

**Answer:** A

> [!TIP]
>
> **Why:** The unit says that without an executive mandate, agents often lack access to needed data and systems.

### Question 6

What is the analogy used for scenario mapping?

- [x] **A. A flight simulator for your AI before it touches the sky** ✅
- [ ] B. A skyscraper elevator
- [ ] C. A cookbook of prompts
- [ ] D. A safety net under a trapeze

**Answer:** A

> [!TIP]
>
> **Why:** Scenario mapping is compared to building a flight simulator for your AI before it ever touches the sky. It means testing boundaries in a safe space before real use.

### Question 7

How does the Salesforce catalog help in the plan phase?

- [x] **A. It lets the team select from prebuilt subagents and actions and identify required data and metadata.** ✅
- [ ] B. It deploys the agent to production.
- [ ] C. It replaces the chief AI officer.
- [ ] D. It writes scenario maps automatically.

**Answer:** A

> [!TIP]
>
> **Why:** The catalog is a library of prebuilt subagents and actions. It helps identify the exact data and metadata the agent needs, so the team doesn't start from a blank page.

### Question 8

What problem does designing with the catalog help avoid?

- [x] **A. Technical debt that often stalls vibe-coded projects** ✅
- [ ] B. Excess licensing costs
- [ ] C. The need for any measurable success criteria
- [ ] D. Too many prebuilt actions

**Answer:** A

> [!TIP]
>
> **Why:** Designing proactively with the catalog grounds the agent in authoritative data and existing business logic. This prevents the technical debt that stalls vibe-coded projects.

### Question 9

Which statement best describes the result of good plan-phase work?

- [x] **A. A general idea becomes a specific technical blueprint tied to business outcomes.** ✅
- [ ] B. The agent is built first and requirements are discovered later.
- [ ] C. The agent relies on unproven experiments.
- [ ] D. The agent's purpose is decided during testing.

**Answer:** A

> [!TIP]
>
> **Why:** The plan phase moves the business from a general idea to a specific technical blueprint with defined outcomes and requirements. The other options describe the opposite of what the unit recommends.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | B |
| 4 | A, B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Plan: Define Measurable Success Criteria with the Chief AI Officer](https://trailhead.salesforce.com/content/employee/modules/the-distinct-phases-and-roles-of-the-adlc/plan-define-measurable-success-criteria-with-the-chief-ai-officer)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **The Distinct Phases and Roles of the ADLC**](../README.md) · [⬅️ Previous **1️⃣ Design: Map Metadata with the Salesforce Catalog**](../01-design-map-metadata-with-the-salesforce-catalog/README.md) · [↪️ Next **3️⃣ Build: Translate Business Objectives into Reality with the Agent Builder**](../03-build-translate-business-objectives-into-reality-with-the-ag/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
