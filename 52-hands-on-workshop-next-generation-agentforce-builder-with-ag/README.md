# Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script

> [!NOTE]
>
> Study guide for the Trailhead module [Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder) · 4 sections · 39 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣1️⃣ Superbadge: Prompt Builder Templates**](../51-superbadge-prompt-builder-templates/README.md) · [↪️ Next **5️⃣3️⃣ Agentforce Testing Tools and Strategies**](../53-agentforce-testing-tools-and-strategies/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Agentforce Builder](01-get-started-with-agentforce-builder/README.md) · 10 questions
   - This unit introduces the next-generation Agentforce Builder through a hands-on workshop for the fictional Pronto Food Delivery company. You learn what the Builder and Agent Script are, how the Explorer, Canvas and Agentforce Assistant fit together, and how to create a "Pronto Interview Agent" in Agentforce Studio. You then configure its details, system messages and languages, and add two variables: a string variable (`Current_Interview_Step`) and a list variable (`Interview_Questions`). The unit takes about 10 minutes and ends with a +100 point challenge.
2. [2️⃣ Build Subagents](02-build-subagents/README.md) · 10 questions
   - This unit shows how to enforce a required workflow in a multi-turn Agentforce conversation. The example is a Pronto candidate-screening agent. A step variable, `Current_Interview_Step`, records where the candidate is in the interview. Four subagents (`Establish_Interest`, `Determine_Eligibility`, `Pass_to_Human`, `End_The_Interview`) each do one job. Inside a subagent, the LLM judges the candidate's answer and uses a utility action to set the next step value. The `Agent_Router` (the `start_agent` subagent) then reads the variable with deterministic If/Else logic and transitions to the matching subagent. This follows the Agent Script pattern "Enforce Required Workflows Through Subagents In Multi Turn Conversations". The unit takes about 10 minutes and ends with a +100 point challenge.
3. [3️⃣ Add Actions and Data](03-add-actions-and-data/README.md) · 9 questions
   - This unit shows you how to give the Pronto Interview Agent reference data and actions. First, you create an Agentforce Data Library from a job description PDF and attach it to the agent. Next, you add the standard Answer Questions with Knowledge (AQWK) action to the Pass to Human subagent from the Asset Library. Then you reference that action in the subagent's instructions with the @ menu. Last, you add a placeholder action, Set Eligibility to True, to see how Flow and Prompt Template actions fit in. You then delete the placeholder, because the agent doesn't yet gather and verify candidate contact information.
4. [4️⃣ Trace the Decision-Making Process](04-trace-the-decision-making-process/README.md) · 10 questions
   - This unit covers the Trace tool in Agentforce Builder and how it helps you understand and debug an agent's decision-making. You learn how Agent Script, the Agent Graph and the Atlas Reasoning Engine work together to give guided determinism. You then preview the Pronto Interview Agent, watch subagents and variables change, and inspect action inputs and outputs. The unit ends with next steps for making the agent enterprise-ready and a troubleshooting path if the agent won't save or preview.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Agentforce Builder

- [ ] Name the two Builder views: Canvas and Script.
- [ ] Explain what Agent Script is and its three capabilities: Deterministic Control, Context Engineering, Action Sequencing.
- [ ] Describe the roles of the Explorer, Canvas and Agentforce Assistant.
- [ ] List the four essential Explorer blocks: Settings, Subagents, Connections, Variables.
- [ ] Remember the steps to create the Pronto Interview Agent from Agentforce Studio, including New User and Skip Ahead.
- [ ] Know the Description, Agent-Level Instructions, and default Welcome and Error messages used in the exercise.
- [ ] Know the voice and allowed-language rule.
- [ ] Know that the Assistant needs your approval, can invent actions and subagents, and doesn't consume flex credits.
- [ ] Create `Current_Interview_Step` (String, default `New Interview`) and `Interview_Questions` (List of String, JSON default).
- [ ] Remember that list indexes start at 0.

### Build Subagents

- [ ] Explain how a step variable and subagents enforce workflow order.
- [ ] Create a subagent and a `Set a variable` utility action.
- [ ] Reference list items with zero-based indexes.
- [ ] Name the four utility types and what each does.
- [ ] Contrast utility actions with custom actions.
- [ ] Fix `{! }` list variable breakage in Script view.
- [ ] Build the router's If/Else transitions for each `Current_Interview_Step` value.
- [ ] Remember that transitions are one-way, and avoid transition loops.
- [ ] Distinguish `subagent.actions` from `subagent.reasoning.actions`.

### Add Actions and Data

- [ ] I can list the steps to create the Pronto Roles To Hire data library with Data Type Files.
- [ ] I can attach a data library to an agent using Data > Data Library.
- [ ] I know the AQWK action stands for Answer Questions With Knowledge and comes from the Asset Library.
- [ ] I can add an action to a subagent with the + sign and Add from Asset Library.
- [ ] I can reference an action in instructions by typing @ and selecting Actions.
- [ ] I can create a placeholder action and name the action types (Flow, Prompt Template, Placeholder).
- [ ] I can delete an action from the Explorer and save the agent.
- [ ] I understand why the Set Eligibility to True action was removed in this unit.

### Trace the Decision-Making Process

- [ ] I can name the three things the Trace tool shows: subagents, actions and variable changes.
- [ ] I can explain how Agent Script, Agent Graph and Atlas Reasoning Engine relate.
- [ ] I know that guided determinism means reliable control of AI agents.
- [ ] I can preview an agent and watch the Variables window and `Current_Interview_Step`.
- [ ] I can open an action's Input and Output from Preview Settings.
- [ ] I know that Reset Simulator starts a new conversation.
- [ ] I can explain why Trace helps debug failed deterministic conditions.
- [ ] I know the steps for New from Script when save or preview fails.
- [ ] I can list the Messaging setup pieces for hosting on an Experience site.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣1️⃣ Superbadge: Prompt Builder Templates**](../51-superbadge-prompt-builder-templates/README.md) · [↪️ Next **5️⃣3️⃣ Agentforce Testing Tools and Strategies**](../53-agentforce-testing-tools-and-strategies/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
