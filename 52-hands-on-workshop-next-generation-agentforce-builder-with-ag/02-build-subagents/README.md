# Build Subagents

> [!NOTE]
>
> Section 2 of 4 · Module [Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder) · original page: [Build Subagents](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/take-the-next-steps-with-your-agent)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to enforce a required workflow in a multi-turn Agentforce conversation. The example is a Pronto candidate-screening agent. A step variable, `Current_Interview_Step`, records where the candidate is in the interview. Four subagents (`Establish_Interest`, `Determine_Eligibility`, `Pass_to_Human`, `End_The_Interview`) each do one job. Inside a subagent, the LLM judges the candidate's answer and uses a utility action to set the next step value. The `Agent_Router` (the `start_agent` subagent) then reads the variable with deterministic If/Else logic and transitions to the matching subagent. This follows the Agent Script pattern "Enforce Required Workflows Through Subagents In Multi Turn Conversations". The unit takes about 10 minutes and ends with a +100 point challenge.

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce Builder**](../01-get-started-with-agentforce-builder/README.md) · [↪️ Next **3️⃣ Add Actions and Data**](../03-add-actions-and-data/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Why step variables and subagents

- A step (state) variable defines the current subagent. The agent router selects the subagent based on the variable's value.
- Inside a subagent, the LLM evaluates the customer's answer and sets the step variable's next value.
- Use this pattern when the agent must pass through subagents in a defined order, and the order can depend on earlier answers.
- Use it for long multi-turn conversations where a response may be incomplete or invalid. The agent stays in the same subagent and asks clarifying questions.
- Use it so the agent moves on only when the current subagent's task is complete.

### 2. Building the Establish_Interest subagent

- In the Explorer, hover over Subagent, select the plus sign, then choose New Subagent. Name it `Establish Interest` and use the description 'Confirm if, and why the candidate is interested in working at Pronto.' Select Create and Open.
- Reasoning instructions: confirm whether the candidate is interested, let them give context, and ask the first question from the list variable.
- List indexes start at 0. The first question is `{!@variables.Interview_Questions[0]}`. In Script view, replace the placeholder `LISTQUESTION1` with that reference.
- The Canvas view does not display list variable values. It shows `{! }` instead.
- Add a utility action: under Actions Available For Reasoning, choose Create a utility action. Set Utility Type to 'Set a variable', Name to `Set_Current_Interview_Step`, and Description to 'Set the Current_Interview_Step variable.'
- In the instructions, use the @ menu to reference the action and the variable. If the candidate is interested, call `Set_Current_Interview_Step` with `Current_Interview_Step` set to "Interested". If not interested, set it to "End The Interview".

### 3. Utility actions versus custom actions

- Custom actions trigger external business logic, such as Prompt Templates, Flows, Apex, Predictive Models, or APIs.
- Utility actions handle conversational operations and session management natively in the reasoning engine. They need no custom development.
- `@utils.setVariables` captures information from the user's natural language response and maps it to variables.
- `@utils.transition` routes permanently to a different subagent. It is a one-way transfer, and prior instruction context is discarded.
- `@utils.escalate` hands the conversation to a human representative, for example via Omni-Channel.
- `@utils.end_session` closes the conversation immediately. Use it after a task completes or when the conversation enters an invalid or inappropriate state.

### 4. Determine_Eligibility, Pass_to_Human and End_The_Interview

- Create `Determine_Eligibility` by pasting Agent Script in Script view of the Interest subagent, below the last `with Current_Interview_Step = ...` line.
- It asks `Interview_Questions[1]` and `Interview_Questions[2]`, each needing a yes or no. It waits for the first answer before asking the next.
- If the candidate has not answered yes to both, it explains that passing is required. If both pass, it sets `Current_Interview_Step` to "Eligible". If the candidate is not eligible, it sets it to "End The Interview".
- Known bug: editing the subagent in Canvas breaks the list variable references so they show as `{! }`, which causes an agent error. Fix it in Script view by restoring `{!@variables.Interview_Questions[1]}` and `{!@variables.Interview_Questions[2]}`.
- `Pass_to_Human` (name 'Pass to Human'): tells the candidate they passed screening and that Pronto HR will reach out in a few days.
- `End_The_Interview` (name 'End The Interview'): thanks the candidate, apologizes, and says they do not meet the current qualifications for the role.

### 5. Adding logic to Agent_Router

- Delete the default instruction 'Select the best tool to call based on conversation history and user's intent.'
- Type `/` to open Inline Actions and choose If/Else (Conditional). Pick the variable Current Interview Step and compare `==` to "New Interview". Nest a Transition to the Interest subagent inside it.
- To add the next condition outside the first If, switch to Script view, because Canvas would nest it inside the first If.
- Conditions: Interested transitions to the eligibility subagent. Eligible transitions to Pass to Human. End The Interview transitions to End The Interview. Pass to Human gives instructions to discuss the role or working at Pronto if the candidate has further questions.
- The router is deterministic. If/then conditions mean your instructions decide the path, not the LLM.

### 6. Transitions, tools and actions

- Transitions move execution from one subagent to another. They can be exposed as reasoning actions for the LLM, run deterministically with conditionals, or chained after actions.
- Transitions are one-way and do not return to the originating subagent. With `@utils`, the current subagent's prompt is discarded.
- In reasoning instructions, a deterministic transition is written `transition to @subagent.Name`, without the `@utils.` prefix.
- Tips: name transition actions with a `go_to_` prefix, reference them in prompts (for example `{!@actions.go_to_escalation}`), use deterministic transitions sparingly, and avoid transition loops such as A to B and back to A.
- Tools are executables the LLM can call. They are defined in `reasoning.actions` and can be actions or utilities.
- `subagent.actions` are available from logic-based reasoning instructions. `subagent.reasoning.actions` are available to the LLM and can be referenced in prompt-based instructions. Canvas handles this distinction automatically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Step variable | A state variable, here `Current_Interview_Step`, whose value identifies the current stage and drives which subagent is active. |
| Agent Router | The `start_agent` subagent. It checks the step variable and transitions to the matching subagent using If/Else logic. |
| Utility action | A native action for conversational operations, such as setting variables, transitioning, escalating, or ending the session. It needs no custom development. |
| Custom action | An action that triggers external business logic such as a Flow, Apex, Prompt Template, Predictive Model, or API. |
| `@utils.setVariables` | A utility that captures information from the user's response and maps it to variables. |
| `@utils.transition` | A utility that permanently routes to another subagent. It is one-way, and the prior instruction context is discarded. |
| `@utils.escalate` | A utility that hands the conversation to a human representative. |
| `@utils.end_session` | A utility that closes the conversation immediately. |
| Deterministic logic | Logic such as if/then conditions in which your instructions, not the LLM, decide what the agent does. |
| Reasoning actions (tools) | Actions and utilities in `subagent.reasoning.actions` that the LLM can call and that prompts can reference. |
| List variable index | List indexes start at 0, so the first item is `@variables.Interview_Questions[0]`. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Determine_Eligibility subagent

```agentscript
subagent Determine_Eligibility:
    label: "Determine Eligibility"
    description: "Confirm if the candidate is eligible to work at Pronto."
    reasoning:
        instructions: ->
            | Ask the candidate: {!@variables.Interview_Questions[1]}
             Request a simple yes or no response. Wait for a response to this first question before asking the next question.
            | Ask the candidate: {!@variables.Interview_Questions[2]}
             Request a simple yes or no response.
             If they have not answered yes to both questions, explain that passing is required for the role.
             If the candidate has passed both, call {!@actions.Set_Current_Interview_Step} with {!@variables.Current_Interview_Step} set to "Eligible".
             If the candidate is NOT eligible to work, call {!@actions.Set_Current_Interview_Step} with {!@variables.Current_Interview_Step} set to "End The Interview".
        actions:
            Set_Current_Interview_Step: @utils.setVariables
                description: "Set the Current_Interview_Step variable."
                with Current_Interview_Step = ...
```

### Router conditional transition

```agentscript
# Now that the candidate is interested, check for eligibility to work
if @variables.Current_Interview_Step == "Interested":
    transition to @subagent.Eligibility
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how a step variable and subagents enforce workflow order.
- [ ] Create a subagent and a `Set a variable` utility action.
- [ ] Reference list items with zero-based indexes.
- [ ] Name the four utility types and what each does.
- [ ] Contrast utility actions with custom actions.
- [ ] Fix `{! }` list variable breakage in Script view.
- [ ] Build the router's If/Else transitions for each `Current_Interview_Step` value.
- [ ] Remember that transitions are one-way, and avoid transition loops.
- [ ] Distinguish `subagent.actions` from `subagent.reasoning.actions`.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why use step variables to track progress across multi-turn conversations?

- [ ] A. To automatically generate new list variables based on candidate responses.
- [x] **B. To ensure the agent follows required workflows by identifying which subagent should be active.** ✅
- [ ] C. To bypass the Agent Router and allow the LLM to choose any subagent randomly.
- [ ] D. To convert Canvas view scripts into permanent Agent Script files.

**Answer:** B

> [!TIP]
>
> **Why:** The step variable defines the current subagent, and the router selects the subagent from its value. That enforces the required order. The other options describe things step variables do not do. They don't generate lists, bypass the router, or convert scripts.

### Question 2

When using the Agent Router to manage subagent flow, how does the system guarantee deterministic transitions?

- [ ] A. By allowing the LLM to select the best tool based on conversational intent.
- [x] **B. By utilizing If/Else conditional logic that evaluates the state variable to trigger a transition command.** ✅
- [ ] C. By configuring the Agent Router to loop indefinitely until the candidate provides a valid answer.
- [ ] D. By disabling all utility actions except for the final subagent in the sequence.

**Answer:** B

> [!TIP]
>
> **Why:** If/Else conditions on the state variable trigger the transitions, so your instructions decide the path and the LLM does not. LLM tool selection is non-deterministic. Infinite looping is something to avoid. Disabling utility actions is not part of the pattern.

### Question 3

What is the index of the first question in the `Interview_Questions` list variable?

- [ ] A. 1
- [x] **B. 0** ✅
- [ ] C. -1
- [ ] D. It depends on the subagent

**Answer:** B

> [!TIP]
>
> **Why:** List indexes start at 0, so the first question is `{!@variables.Interview_Questions[0]}`.

### Question 4

Which utility handles a one-way, permanent route to another subagent, discarding the prior instruction context?

- [ ] A. `@utils.setVariables`
- [ ] B. `@utils.escalate`
- [x] **C. `@utils.transition`** ✅
- [ ] D. `@utils.end_session`

**Answer:** C

> [!TIP]
>
> **Why:** `@utils.transition` passes control to another subagent permanently and discards the current subagent's prompt. `setVariables` captures values, `escalate` hands off to a human, and `end_session` closes the conversation.

### Question 5

How do custom actions differ from utility actions?

- [x] **A. Custom actions trigger external logic such as Flows, Apex, or Prompt Templates, while utility actions run natively in the reasoning engine.** ✅
- [ ] B. Custom actions can only set variables, while utility actions call Apex.
- [ ] C. They are the same thing with different names.
- [ ] D. Utility actions require Apex development; custom actions do not.

**Answer:** A

> [!TIP]
>
> **Why:** Custom actions call external business logic. Utility actions manage variables, routing and sessions natively and need no custom development.

### Question 6

After editing the `Determine_Eligibility` subagent in Canvas, the agent errors because list references show as `{! }`. What is the fix?

- [ ] A. Delete the subagent and start over.
- [x] **B. Switch to Script view and restore `{!@variables.Interview_Questions[1]}` and `{!@variables.Interview_Questions[2]}`.** ✅
- [ ] C. Rename the list variable.
- [ ] D. Add a `go_to_` prefix to the action.

**Answer:** B

> [!TIP]
>
> **Why:** Canvas edits currently break list variable references, which is a known bug. Restoring the references in Script view fixes the error.

### Question 7

Which are valid ways to expose or execute transitions? (Select all that apply.)

- [x] **A. As reasoning actions the LLM can select** ✅
- [x] **B. Deterministically with conditionals** ✅
- [x] **C. Chained after actions complete** ✅
- [ ] D. By guaranteeing a return to the originating subagent

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Transitions can be reasoning actions, conditional, or chained after actions. They are one-way and never return to the originating subagent.

### Question 8

Why is it easier to add the second router condition (Interested to Eligibility) in Script view?

- [ ] A. Canvas does not support If statements.
- [x] **B. In Canvas, new instructions added after the first If are nested inside it unless the If is closed.** ✅
- [ ] C. Script view runs faster.
- [ ] D. Conditions can only be written in Script view.

**Answer:** B

> [!TIP]
>
> **Why:** The unit notes that adding instructions without closing the If statement places them inside it. Script view lets you add a separate top-level condition.

### Question 9

In a subagent's reasoning instructions, how is a deterministic transition written?

- [ ] A. `@utils.transition to Subagent`
- [x] **B. `transition to @subagent.Name`** ✅
- [ ] C. `go_to @Name`
- [ ] D. `@actions.transition`

**Answer:** B

> [!TIP]
>
> **Why:** Transitions in reasoning instructions do not use the `@utils.` prefix. They use `transition to @subagent.Name`.

### Question 10

What should be avoided when designing subagent transitions?

- [ ] A. Using the `go_to_` prefix
- [x] **B. Transition loops such as A to B and then B back to A** ✅
- [ ] C. Referencing transitions in prompts
- [ ] D. Using conditionals in the router

**Answer:** B

> [!TIP]
>
> **Why:** Circular transitions can cause infinite loops. The `go_to_` prefix and prompt references are recommended tips.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build Subagents](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/take-the-next-steps-with-your-agent)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce Builder**](../01-get-started-with-agentforce-builder/README.md) · [↪️ Next **3️⃣ Add Actions and Data**](../03-add-actions-and-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
