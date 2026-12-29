# Add Actions and Data

> [!NOTE]
>
> Section 3 of 4 · Module [Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder) · original page: [Add Actions and Data](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/write-agent-topics-with-agent-script)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows you how to give the Pronto Interview Agent reference data and actions. First, you create an Agentforce Data Library from a job description PDF and attach it to the agent. Next, you add the standard Answer Questions with Knowledge (AQWK) action to the Pass to Human subagent from the Asset Library. Then you reference that action in the subagent's instructions with the @ menu. Last, you add a placeholder action, Set Eligibility to True, to see how Flow and Prompt Template actions fit in. You then delete the placeholder, because the agent doesn't yet gather and verify candidate contact information.

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **2️⃣ Build Subagents**](../02-build-subagents/README.md) · [↪️ Next **4️⃣ Trace the Decision-Making Process**](../04-trace-the-decision-making-process/README.md)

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

### 1. Learning objectives

- Create an Agentforce Data Library and associate it with an agent. The library gives the agent reference data about candidate roles.
- Configure and manage actions within a subagent.
- Add actions such as Flows and Prompt Templates.

### 2. Add an Agentforce Data Library

- Purpose: the agent needs the job description of the role candidates are interested in, so you give it a data library.
- Save the agent first. Then download the Job Description PDF to your computer.
- Select the back arrow to leave Agentforce Builder. Select Data, then Data Libraries. This opens a new browser tab.
- Create the library with Name `Pronto Roles To Hire` and Description `Job descriptions for roles at Pronto`. Select Save.
- Set Data Type to Files. Select Select Files, choose the downloaded PDF, and select Upload. When the upload completes, select Done.
- Return to Agentforce Studio and open the Pronto Interview Agent. Select Data, then Data Library. In the Data Library section, select the Pronto Roles To Hire library.
- Sequence to remember: create the library, upload the file, open the agent, then Data > Data Library > choose the library. You don't link it through the canvas or the Asset Library.

### 3. Add the AQWK action

- Answer Questions With Knowledge is often called the AQWK action. It is a standard action in the Asset Library, and it uses the data library to answer questions.
- Select the plus (+) sign next to the Pass to Human subagent and select Add from Asset Library.
- Search for Answer. Select the Select button for Answer Questions with Knowledge, then select Add to Agent.
- The subagent now shows the associated action in the explorer, in the canvas, and in Agent Script.

### 4. Use the AQWK action in instructions

- Open the Pass to Human subagent in Canvas view.
- Add this sentence to the end of the existing instructions: `Answer whatever other questions the candidate has about the role or Pronto using`.
- After the word 'using', type the @ symbol. A menu lists the resources available to this subagent.
- Select Actions, then select Answer Questions with Knowledge. This inserts a reference to the action in the instructions.

### 5. Add placeholder actions

- Scenario: you want an action that records a candidate's eligibility by setting the Eligibility field on the Candidate object to True. A Salesforce Flow suits this, so you add a placeholder and create the flow later.
- Save the agent. Select the plus (+) sign next to the Pass to Human subagent.
- Set Action Name to `Set Eligibility to True`. Set Description to `Set the Eligibility field on the Candidate object to True.` Set Reference Action Type to Placeholder action. Select Create and Open.
- Other action types include Flow and Prompt Template. If an active flow called Set Eligibility to True existed, you would choose Flow as the type and then select that flow.
- The subagent now has the new action. You could create the flow and update the action to use it.
- In this scenario you remove the action. The agent doesn't yet gather and verify the candidate's contact information, so more work is needed before this functionality makes sense.
- To delete it: in the Explorer, hover over the action, select the 3 dots, select Delete, then select Save.

### 6. Resources and challenge

- Resources listed include Agent Script patterns (using variables, list variables, enforcing subagent sequencing with variables), the Agentforce Builder website, and the Trailhead modules Quick Start: Assemble a Service Agent with Agentforce Builder and Programmatic Instructions in Agentforce.
- The unit ends with a challenge worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Data Library | A library of reference data, such as uploaded files, that an agent can use to ground its answers. In this unit it is named Pronto Roles To Hire and holds the job description PDF. |
| AQWK action | The Answer Questions With Knowledge action, a standard action in the Asset Library. It answers questions from the agent's data. |
| Asset Library | The library of standard actions you can add to a subagent through Add from Asset Library. |
| Subagent | A part of the agent that has its own instructions and actions. In this unit, the Pass to Human subagent. |
| Placeholder action | An action type that reserves a spot for an action you will build later, such as a flow. |
| Reference Action Type | The setting that decides what an action calls. Options include Flow, Prompt Template, and Placeholder action. |
| @ menu | The menu that appears when you type @ in subagent instructions. It lists the resources available to the subagent, such as actions. |
| Agent Script | The script view of the agent, where the subagent and its associated actions also appear. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Instruction sentence added to the Pass to Human subagent

```
Answer whatever other questions the candidate has about the role or Pronto using @actions.Answer_Questions_with_Knowledge
```

### Placeholder action settings

```
Action Name: Set Eligibility to True
Description: Set the Eligibility field on the Candidate object to True.
Reference Action Type: Placeholder action
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the steps to create the Pronto Roles To Hire data library with Data Type Files.
- [ ] I can attach a data library to an agent using Data > Data Library.
- [ ] I know the AQWK action stands for Answer Questions With Knowledge and comes from the Asset Library.
- [ ] I can add an action to a subagent with the + sign and Add from Asset Library.
- [ ] I can reference an action in instructions by typing @ and selecting Actions.
- [ ] I can create a placeholder action and name the action types (Flow, Prompt Template, Placeholder).
- [ ] I can delete an action from the Explorer and save the agent.
- [ ] I understand why the Set Eligibility to True action was removed in this unit.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which standard agent in the Asset Library uses the Agentforce Data Library?

- [ ] A. Set Eligibility to True
- [ ] B. Pronto Roles To Hire
- [ ] C. Pass to Human
- [x] **D. Answer Questions with Knowledge** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Answer Questions with Knowledge (the AQWK action) is the standard Asset Library item that uses the data library to answer questions. The question says 'agent', but this is an action. Set Eligibility to True is a placeholder action you create yourself. Pronto Roles To Hire is the data library, not an Asset Library item. Pass to Human is a subagent.

### Question 2

After creating a Data Library, what is the correct sequence of steps to make this data available to the agent?

- [x] **A. Open the agent, select Data, select Data Library, and choose the data library.** ✅
- [ ] B. Open the agent, type the @ symbol in the canvas instructions, and select the data library.
- [ ] C. Open the specific subagent, select Add from Asset Library, and search for the data library.
- [ ] D. Open the Data Library browser tab, select the agent, and link the PDF directly to the canvas.

**Answer:** A

> [!TIP]
>
> **Why:** You open the agent, select Data, then Data Library, and choose the library. The @ menu references resources such as actions, not the data library. The Asset Library holds standard actions, not your libraries. The PDF is uploaded to the library, not linked to the canvas.

### Question 3

What Data Type did you choose when creating the Pronto Roles To Hire data library?

- [x] **A. Files** ✅
- [ ] B. Knowledge articles
- [ ] C. Flow
- [ ] D. Prompt Template

**Answer:** A

> [!TIP]
>
> **Why:** You set Data Type to Files and uploaded the Job Description PDF. Flow and Prompt Template are action types, not data types.

### Question 4

Why was the Job Description PDF added to a data library?

- [x] **A. So the agent has reference data about the roles candidates are interested in** ✅
- [ ] B. So the agent can set the Eligibility field to True
- [ ] C. So the agent can transfer conversations to a human
- [ ] D. So the agent can run a flow

**Answer:** A

> [!TIP]
>
> **Why:** The data library gives the agent reference data about the roles at Pronto. The other options describe unrelated actions or subagents.

### Question 5

How do you add the AQWK action to the Pass to Human subagent?

- [x] **A. Select + next to the subagent, choose Add from Asset Library, search for Answer, select the action, and select Add to Agent** ✅
- [ ] B. Type @ in the global agent settings and choose Data Library
- [ ] C. Create a flow named Answer Questions with Knowledge
- [ ] D. Delete the subagent and recreate it

**Answer:** A

> [!TIP]
>
> **Why:** The AQWK action is a standard Asset Library action, added through the + next to the subagent and then Add from Asset Library.

### Question 6

What happens when you type the @ symbol in a subagent's instructions in Canvas view?

- [x] **A. A menu opens that lists the resources available to the subagent, such as Actions** ✅
- [ ] B. The agent is saved and published
- [ ] C. The data library is uploaded
- [ ] D. The subagent is deleted

**Answer:** A

> [!TIP]
>
> **Why:** The @ symbol opens a menu of resources available to the subagent. You choose Actions and then the specific action to reference it in the instructions.

### Question 7

Which Reference Action Types are mentioned for actions in this unit? Select all that apply.

- [x] **A. Placeholder action** ✅
- [x] **B. Flow** ✅
- [x] **C. Prompt Template** ✅
- [ ] D. Data Library

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit mentions Placeholder action, Flow, and Prompt Template as action types. A Data Library is attached to the agent through Data, not chosen as an action type.

### Question 8

Why was the Set Eligibility to True placeholder action deleted at the end of the unit?

- [x] **A. The agent doesn't yet gather and verify the candidate's contact information, so more work is needed before this action makes sense** ✅
- [ ] B. Placeholder actions can't be deleted once saved
- [ ] C. Flows can't set fields on the Candidate object
- [ ] D. The AQWK action replaces it automatically

**Answer:** A

> [!TIP]
>
> **Why:** The unit explains the agent isn't yet gathering and verifying contact information, so the action is removed for now. You delete it from the Explorer through the 3 dots menu and Delete, then save.

### Question 9

Which choice describes how the action is removed from the subagent?

- [x] **A. Hover over it in the Explorer, select the 3 dots, select Delete, and save the agent** ✅
- [ ] B. Select the back arrow in Agentforce Builder
- [ ] C. Remove the data library from Data Library
- [ ] D. Edit the PDF and re-upload it

**Answer:** A

> [!TIP]
>
> **Why:** Actions are deleted in the Explorer through the 3 dots menu and Delete. Then you select Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Add Actions and Data](https://trailhead.salesforce.com/content/employee/modules/demo-lab-next-generation-agentforce-builder/write-agent-topics-with-agent-script)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../README.md) · [⬅️ Previous **2️⃣ Build Subagents**](../02-build-subagents/README.md) · [↪️ Next **4️⃣ Trace the Decision-Making Process**](../04-trace-the-decision-making-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
