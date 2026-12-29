# Trace the Decision-Making Process

> [!NOTE]
>
> Section 4 of 4 · Module [Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder) · original page: [Trace the Decision-Making Process](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/trace-the-decision-making-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the Trace tool in Agentforce Builder and how it helps you understand and debug an agent's decision-making. You learn how Agent Script, the Agent Graph and the Atlas Reasoning Engine work together to give guided determinism. You then preview the Pronto Interview Agent, watch subagents and variables change, and inspect action inputs and outputs. The unit ends with next steps for making the agent enterprise-ready and a troubleshooting path if the agent won't save or preview.

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **3️⃣ Add Actions and Data**](../03-add-actions-and-data/README.md)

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

- Inspect state variables and deterministic conditions with the Trace tool.
- Explain why session tracing with the Trace tool matters.
- Use the Trace tool to inspect state variables and the details of decision steps.

### 2. About the Trace tool

- The Trace tool in Agentforce Builder gives detailed insight into agent behavior and decision-making.
- It lets you review full-trace data, including subagents selected, actions triggered and variable changes.
- It lets you simulate agent behavior and view detailed interaction summaries in real time.
- Because it shows state values when conditions are evaluated, it helps you debug deterministic transition conditions that fail.

### 3. Agent Script, Agent Graph and Atlas Reasoning Engine

- Agent Script is the user-facing language for building agents. It combines flexible natural language instructions with logic such as if/then conditions and sequencing steps. It is compiled into the Agent Graph.
- Agent Graph is the agent's core structure. It breaks complex tasks into smaller, controllable parts called nodes. It manages the agent's memory so the agent can handle interruptions and return to the main goal. It enforces rules for predictable behavior. You never see it directly, because you work in Agent Script.
- Atlas Reasoning Engine runs the Agent Graph. It uses the structure to enforce business rules and to orchestrate the agent's actions reliably. This gives predictable outcomes for complex enterprise tasks.
- Together these give reliable control, called guided determinism, over AI agents.

### 4. Previewing the agent

- In Agentforce Builder (Canvas or Script view), select Preview. In the Let's Chat window, enter a task such as: I'd like to apply for the position.
- The Establish Interest subagent starts with instructions to confirm that the candidate is interested. It then asks the interview question from the list variable. This is why the agent asks about your interest twice.
- Answer the interview questions, such as the government ID and driver's license questions. Watch the Preview Settings window and the Variables window to see which subagents are called and how the value of `Current_Interview_Step` changes.
- The Pass to Human subagent uses the Data Library by running the Answer Questions With Knowledge action. Select that Action line in Preview Settings to review its Input and Output.
- Select the circular Reset Simulator icon to start a new conversation. Then deviate from the earlier conversation and watch which subagents are called and how the agent reasons.

### 5. Next steps to make the agent enterprise-ready

- The workshop focused on building, controlling and debugging an agent. You used Canvas and Agent Script to add deterministic logic and variables, and the Trace tool to inspect the hybrid reasoning process in real time.
- To host the agent on an Experience site with the Messaging connection, create an enhanced Messaging channel, set up a service channel, a messaging queue and a routing configuration, and create an inbound flow that routes conversations from the channel to the agent.
- You also create an escalation flow that routes conversations to a service rep, a queue or a different agent.
- If you use an Enhanced Chat channel, add the associated embedded service deployment to a website or app.
- Agent Script 301 is an experimental training solution for practitioners, available at bit.ly/aiphub.

### 6. Troubleshooting save or preview failures

- If the agent keeps failing to save or preview, create it from Agent Script. Download the text file with the completed Pronto Interview Agent script and copy its text.
- In Agentforce Studio, select the drop-down arrow next to the New Agent button and choose New from Script.
- Paste the script into the Create agent from script dialog box and select Create Agent.
- Then save, commit and activate the agent. If asked to select a user for the agent, select an existing one.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Trace tool | A tool in Agentforce Builder that shows full-trace data for a session: subagents selected, actions triggered and variable changes. |
| Agent Script | The user-facing language for building agents. It combines natural language instructions with logic and is compiled into the Agent Graph. |
| Agent Graph | The compiled core structure of an agent. It splits tasks into nodes, manages memory and enforces rules for predictable behavior. |
| Atlas Reasoning Engine | The engine that runs the Agent Graph and enforces business rules to orchestrate agent actions reliably. |
| Guided determinism | Reliable control over AI agents. It comes from combining flexible instructions with deterministic logic. |
| Reset Simulator | The circular icon in Preview that starts a new conversation. |
| Current_Interview_Step | A variable in the Pronto Interview Agent whose value changes as the interview proceeds. You can watch it in the Variables window. |
| Answer Questions With Knowledge | The action that the Pass to Human subagent runs to use the Data Library. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

How can you get more information about a line of Agent Script that has an error?

- [x] **A. Hover your mouse over the red squiggly lines in the full agent's definition script.** ✅
- [ ] B. Review the Agent Definition in Script view.
- [ ] C. Refer to the help documentation.
- [ ] D. Just try saving the agent again.

**Answer:** A

> [!TIP]
>
> **Why:** Hovering over the red squiggly lines in the script shows details about the error on that line. The other options don't give targeted information about the specific error. Retrying a save doesn't explain anything.

### Question 2

When a deterministic transition condition fails, what specific information does the Trace tool provide to help the agent author debug the issue?

- [ ] A. It displays the subagent that the agent failed to transition to.
- [ ] B. It provides an AI-generated explanation of the agent's reasoning for choosing a different subagent.
- [x] **C. It allows inspection of the state values at the exact moment the transition condition was evaluated.** ✅
- [ ] D. It automatically suggests a corrected Agent Script to resolve the condition failure.

**Answer:** C

> [!TIP]
>
> **Why:** The Trace tool lets you inspect the state variable values at the moment the condition was evaluated. This shows why the condition failed. It doesn't auto-generate explanations or corrected scripts.

### Question 3

Which component runs the Agent Graph and enforces business rules to orchestrate agent actions?

- [ ] A. Agent Script
- [x] **B. Atlas Reasoning Engine** ✅
- [ ] C. Preview Settings window
- [ ] D. Data Library

**Answer:** B

> [!TIP]
>
> **Why:** The Atlas Reasoning Engine runs the Agent Graph. Agent Script is the language you write, and it is compiled into the graph.

### Question 4

What happens to Agent Script that you write?

- [ ] A. It is interpreted directly, with no compilation step.
- [x] **B. It is compiled into the Agent Graph.** ✅
- [ ] C. It is converted into a Flow.
- [ ] D. It is stored only as a Data Library article.

**Answer:** B

> [!TIP]
>
> **Why:** Agent Script is compiled into the Agent Graph structure for execution. You never see the graph directly.

### Question 5

Which of the following does the Trace tool let you review? (Select all that apply.)

- [x] **A. Subagents selected** ✅
- [x] **B. Actions triggered** ✅
- [x] **C. Variable changes** ✅
- [ ] D. Billing details of the org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Full-trace data includes the subagents selected, actions triggered and variable changes. Billing details are not part of the trace.

### Question 6

Why does the agent ask about your interest twice in the Pronto preview?

- [ ] A. It's a bug in the Preview tool.
- [x] **B. The Establish Interest subagent first confirms interest, then asks the interview question from the list variable.** ✅
- [ ] C. The Pass to Human subagent repeats questions.
- [ ] D. The Reset Simulator replays the question.

**Answer:** B

> [!TIP]
>
> **Why:** The Establish Interest subagent's instructions start by confirming interest, and it then asks the interview question from the list variable, which is also about interest.

### Question 7

How do you review the Input and Output of the Answer Questions With Knowledge action in Preview?

- [x] **A. Select the action's Action line in Preview Settings.** ✅
- [ ] B. Open the Data Library setup page.
- [ ] C. Reset the simulator.
- [ ] D. Download the script file.

**Answer:** A

> [!TIP]
>
> **Why:** Selecting the Action line in the Preview Settings window shows the action's Input and Output.

### Question 8

What does the Reset Simulator icon do?

- [ ] A. Deletes the agent
- [x] **B. Starts a new conversation** ✅
- [ ] C. Activates the agent
- [ ] D. Commits the agent version

**Answer:** B

> [!TIP]
>
> **Why:** The circular Reset Simulator icon starts a new conversation, so you can try a different path.

### Question 9

If your agent keeps failing to save or preview, what is the suggested workaround?

- [ ] A. Delete the org
- [x] **B. Create the agent using New from Script in Agentforce Studio and paste the completed Pronto script** ✅
- [ ] C. Disable the Trace tool
- [ ] D. Rebuild it with only Canvas

**Answer:** B

> [!TIP]
>
> **Why:** Use the drop-down next to New Agent, select New from Script, paste the script and select Create Agent. Then save, commit and activate.

### Question 10

Which are needed to host the agent on an Experience site using the Messaging connection? (Select all that apply.)

- [x] **A. An enhanced Messaging channel** ✅
- [x] **B. A messaging queue and routing configuration** ✅
- [x] **C. An inbound flow routing conversations to the agent** ✅
- [ ] D. A custom Apex trigger on Account

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The setup needs an enhanced Messaging channel, a service channel, a queue, a routing configuration and an inbound flow. An escalation flow is also needed. No Account trigger is required.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Trace the Decision-Making Process](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/trace-the-decision-making-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **3️⃣ Add Actions and Data**](../03-add-actions-and-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
