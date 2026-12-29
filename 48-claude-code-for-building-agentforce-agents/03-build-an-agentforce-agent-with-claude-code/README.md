# Build an Agentforce Agent with Claude Code

> [!NOTE]
>
> Section 3 of 3 · Module [Claude Code for Building Agentforce Agents](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents) · original page: [Build an Agentforce Agent with Claude Code](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents/build-an-agentforce-agent-with-claude-code)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use Claude Code to build a Salesforce Agentforce Service Agent end to end for a fictional company, Pronto Food Delivery. You work in three stages. First, Claude Code writes a product requirements document (PRD) as a Markdown file. Second, you have it save a plan and build, deploy and activate the solution from the PRD. Third, you have Claude Code test the agent with 10-15 utterances, fix bugs and recommend improvements. The unit ends with a few other useful skills. It takes about 5 minutes and has a +100 point challenge. The main ideas are to plan before building, to save checkpoints, and to let Claude also test the agent. The prompts use a broad "allow all Bash commands" permission only to speed things up. The unit says this is not a best practice.

---
---

[↩️ Back to **Claude Code for Building Agentforce Agents**](../README.md) · [⬅️ Previous **2️⃣ Configure Claude Code for Salesforce Development**](../02-configure-claude-code-for-salesforce-development/README.md)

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

- Use Claude Code to create a PRD with the requirements for a new Salesforce solution.
- Create a plan from the PRD for Claude Code to use to build the solution.
- Have Claude Code build the solution based on the plan.

### 2. What a PRD is and why you create one

- A product requirements document (PRD) is the blueprint for what you are building. It defines the what and the why before any code is written. It covers purpose, features, functionality and success metrics.
- Creating a PRD is a best practice. It gives you a starting point to refer back to, review and edit before and after the build step.
- A PRD does not contain the code or the build instructions.
- In this unit you start Claude from your local `pronto-demo-org` folder by running `claude`. This should open a browser window so you can log in to the Pronto Demo Org. This assumes you did the previous unit's setup.
- You paste one large prompt that creates the PRD. When Claude asks to approve creating the `.md` file, select Yes. Then check the reply to confirm the PRD exists.
- The prompt says: do not build anything yet, only create the PRD in a Markdown file. The file is `PRDs/pronto-customer-support-prd.md`.

### 3. What the PRD prompt specifies

- The agent is named `Pronto Customer Service Agent`. It is a production-quality Agentforce Service Agent. The intended flow is PRD -> .agent build -> validate -> deploy -> test -> publish -> activate -> verify.
- The prompt pre-approves every normal approval gate (spec approval, implementation-path choice, publish/activate confirmation, security-test confirmation). It also tells Claude to work autonomously and to add permissions allowing all Bash commands for the project. The permission is there to expedite the build and is not a best practice.
- Context: Pronto runs a 4-tier loyalty program: Basic &lt; Silver &lt; Gold &lt; Pronto One. `Contact.Loyalty_Tier__c` (Text 50) holds the tier. It is managed by CRM and is read-only to the agent. The agent must never define or call any action that writes it.
- Skills: the primary plugin is `agentforce-adlc` (`agentforce-generate`, `agentforce-test`, `agentforce-observe`). If that is not installed, use the `forcedotcom/sf-skills` equivalents (same 3 names, plus `automation-flow-generate`, `platform-permission-set-generate`, `platform-metadata-deploy`, `dx-org-permission-set-assign`). If neither is installed, follow the Agent Script facts directly.
- The PRD must cover persona and tone. Guardrails: never modify or promise a tier change; escalate on any legal/fraud mention; escalate after 2 unresolved turns.
- It needs one subagent per topic, at minimum Verification, Loyalty Benefits, Order Status/Delivery, Returns & Exchanges, Policy/FAQ and Escalation. Each has a tier-based (Basic/Silver/Gold/Pronto One) decision tree reaching Tier Lookup, Benefits Explanation and Escalation as outcomes.
- Data and context: the Contact fields read; a linked `@MessagingEndUser.ContactId` variable when the channel already knows the contact, otherwise verify by email; `Loyalty_Tier__c` added read-only to the Contact page layout.
- A Loyalty Tier Lookup autolaunched Flow takes an email input and returns `loyaltyTier` (String) and `contactFound` (Boolean). It is exposed as an agent action.
- A dedicated Einstein Agent User (not a named person) gets a permission set with flow-run, Contact read, and FLS on `Loyalty_Tier__c`.
- The PRD also defines the `.agent` bundle structure and developer_name. It defines 6+ `AiEvaluationDefinition` test cases: a known tier lookup, an unknown email, one per tier's benefits, an escalation trigger and an out-of-scope request. It also covers the OWASP security suite (Mode C1-author, already approved).

### 4. Agent Script facts used in the prompt

- `default_agent_user` goes in the `access` block and is required for a service agent.
- A subagent = description + `reasoning.instructions` (`->` for logic, `|` for prompt text) + `reasoning.actions` + `actions:`.
- Reference syntax: `@variables.x`, `@actions.x`, `@subagent.x`, `@outputs.x` in logic; `{!@variables.x}` inside prompt text.
- A deterministic `transition to @subagent.X` at the top of instructions forces a required step. Use it for identity/tier verification before anything else.
- `available when` hides an action or subagent from the LLM entirely.
- Flow-backed actions use `target: "flow://<Flow_API_Name>"`.
- An `after_reasoning:` block can count turns and force a transition at a threshold. It is used for the rule 'escalate after 2 unresolved turns'.
- 'Topic' and 'subagent' mean the same thing, but 'topic' has been replaced by 'subagent'.

### 5. Reviewing the PRD

- Ask Claude: `Summarize the PRD.` Check the summary for: the agent's name, persona, tone, opening phrase and guardrails; the agent's instructions and deterministic logic; the proposed topics/subagents; and the Flow's logic with its input and output variables.

### 6. Build the solution from the plan

- Best practice: have Claude save the plan to a file first. This creates a checkpoint in case the session resets or you hit a limit, and keeps the PRD and plan together. If Claude gets confused midway, refer back to a step, for example: 'Refer back to Step 3 of the saved plan and fix the variable names.'
- The build prompt asks Claude to: generate the authoring bundle; write the `.agent` file; build and deploy the Flow, page-layout change and permission set (with assignment); validate the bundle; live-preview with real actions across every subagent and branch and fix issues until behavior matches the PRD; write and run the eval suite and iterate to a clean pass; then publish, activate and verify the activated agent with a final preview.
- Ask for a short report: PRD path, bundle name, Flow/permission-set names, test results, activation status.
- Afterwards, check your org for the custom field on Contact, the new Flow and the Agentforce Agent.
- Be prepared to answer questions, give guidance and give more instructions if the solution does not work. You may still be prompted to continue even with the Bash permission.
- Alternative approach: tell Claude Code you are building an Agentforce Agent and ask it to walk you through each PRD section one at a time instead of building everything at once.

### 7. Test it from Claude Code

- It is a best practice to have Claude test your agent too.
- The test prompt asks Claude to run 10-15 diverse utterances through the Pronto Customer Service agent. It uses `/agentforce-generate` and `/agentforce-test`, and the Salesforce Agent Preview non-interactive chat via the CLI (`sf agent`). It tests, iterates and deploys an improved version, continues until results are satisfactory, and reports all bugs, how they were fixed, and recommended next steps.
- Read the recommendations, which are meant to improve the agent. You can apply them yourself or ask Claude: `Make the appropriate changes to apply those recommendations.`

### 8. Other useful skills

- `/dx-org-manage What is the InstanceName of my Salesforce Organization?` finds the org's instance.
- `/agentforce-architecture-analyze Analyze the Pronto Max Service Agent` checks the architecture of an agent.
- `/platform-permission-set-generate` can create a permission set, for example `AgentSetup` using the system permission 'Use Setup with Agentforce'.
- `/dx-org-permission-set-assign` assigns a permission set, for example assigning `AgentSetup` to your user ID.
- Resources listed include Slack canvases and channels (`#claude-code-support`, `#community-claude-code`) and Claude docs on Agent Skills, Skills Authoring Best Practices and Claude Code Overview.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| PRD (product requirements document) | The blueprint that defines the what and why of a project (purpose, features, functionality, success metrics) before any code is written. |
| Claude Code | The coding agent, run from the command line with `claude`, used here to write the PRD, build, deploy and test the agent. |
| agentforce-adlc | The primary plugin containing skills for building Agentforce agents, including `agentforce-generate`, `agentforce-test` and `agentforce-observe`. |
| forcedotcom/sf-skills | The fallback skill set, with the same three agentforce skill names plus others such as `automation-flow-generate` and `platform-permission-set-generate`. It is used if `agentforce-adlc` is not installed. |
| Agent Script | The language of the `.agent` file, with subagents, `->` logic, `\|` prompt text, actions and variable references. |
| Subagent | The current name for what used to be called a topic. It is a unit of agent behavior made of description, reasoning instructions, actions and action definitions. |
| `default_agent_user` | A setting in the `access` block of the `.agent` file. It is required for a service agent. |
| `available when` | A condition that hides an action or subagent from the LLM entirely. |
| `after_reasoning:` | A block that runs after reasoning. It can count turns and force a transition, for example to escalate after 2 unresolved turns. |
| `AiEvaluationDefinition` | The metadata type for agent test cases, used for the eval suite. |
| Loyalty Tier Lookup Flow | An autolaunched Flow taking an email and returning `loyaltyTier` (String) and `contactFound` (Boolean), exposed as an agent action via `flow://`. |
| Einstein Agent User | A dedicated user, not a named person, that the service agent runs as. It has a permission set for flow-run, Contact read and FLS on `Loyalty_Tier__c`. |
| `sf agent` | The Salesforce CLI command group used for non-interactive Agent Preview chat testing. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Starting Claude and prompts in sequence

```text
cd pronto-demo-org
claude

# 1. Paste the PRD prompt (creates PRDs/pronto-customer-support-prd.md, no build)
# 2. Summarize the PRD.
# 3. Work autonomously: ... Build and deploy it based on the PRD. ...
# 4. Work autonomously: ... Execute 10-15 diverse utterances through the Pronto Customer Service agent ...
```

### Agent Script reference syntax (from the unit's facts)

```text
@variables.x      # in logic
@actions.x
@subagent.X
@outputs.x
{!@variables.x}   # inside prompt text
target: "flow://<Flow_API_Name>"   # flow-backed action
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what a PRD is (what and why) and why to create one first.
- [ ] I know the primary plugin is `agentforce-adlc` and that `sf-skills` is the fallback.
- [ ] I can list the minimum subagents: Verification, Loyalty Benefits, Order Status/Delivery, Returns & Exchanges, Policy/FAQ, Escalation.
- [ ] I know the guardrails: never modify or promise a tier change, escalate on legal/fraud, escalate after 2 unresolved turns.
- [ ] I remember `Loyalty_Tier__c` is read-only to the agent.
- [ ] I know the Flow inputs and outputs (email -> `loyaltyTier`, `contactFound`).
- [ ] I can recall the Agent Script basics: `default_agent_user`, `->` and `|`, `available when`, `after_reasoning:`, `flow://`.
- [ ] I know to save the plan as a checkpoint and can describe the build prompt steps.
- [ ] I can describe the testing prompt (10-15 utterances, `sf agent` preview) and how to apply recommendations.
- [ ] I know the other skills: `/dx-org-manage`, `/agentforce-architecture-analyze`, `/platform-permission-set-generate`, `/dx-org-permission-set-assign`.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does a PRD contain?

- [x] **A. A PRD defines the what and the why of a project.** ✅
- [ ] B. A PRD contains the code to build a solution.
- [ ] C. A PRD contains the instructions for how to build a solution.
- [ ] D. A PRD contains nuts. Avoid them if you have nut allergies.

**Answer:** A

> [!TIP]
>
> **Why:** A PRD is the blueprint that defines the what and why (purpose, features, functionality, success metrics) before any code is written. It is not the code or the build instructions. The nuts option is a joke.

### Question 2

What is the primary plugin, which contains a number of skills, that should be used to build Agentforce agents?

- [ ] A. agentforce-generate
- [ ] B. sf-skills
- [x] **C. agentforce-adlc** ✅
- [ ] D. agentforce-bot-upgrade

**Answer:** C

> [!TIP]
>
> **Why:** `agentforce-adlc` is the primary plugin. It contains skills such as `agentforce-generate`, `agentforce-test` and `agentforce-observe`. `agentforce-generate` is one skill inside it. `sf-skills` is the fallback if the plugin is not installed.

### Question 3

Why does the unit recommend having Claude save the plan to a file before building?

- [x] **A. It creates a checkpoint you can refer back to if the session resets or you hit a limit.** ✅
- [ ] B. It is required for the Flow to deploy.
- [ ] C. It lets Claude skip validation.
- [ ] D. It automatically publishes the agent.

**Answer:** A

> [!TIP]
>
> **Why:** A saved plan is a checkpoint that keeps the PRD and plan together. You can point Claude back to a step if it gets confused. It does not affect deployment or validation.

### Question 4

Which Agent Script construct would you use to force a required step, such as identity/tier verification, before anything else happens?

- [ ] A. `available when`
- [x] **B. A deterministic `transition to @subagent.X` at the top of the instructions** ✅
- [ ] C. `default_agent_user`
- [ ] D. A `|` prompt text line

**Answer:** B

> [!TIP]
>
> **Why:** A deterministic `transition to @subagent.X` at the top of instructions forces the step. `available when` hides things from the LLM. `default_agent_user` sets the running user.

### Question 5

How does the PRD prompt implement the rule 'escalate after 2 unresolved turns'?

- [x] **A. With an `after_reasoning:` block that counts turns and forces a transition at a threshold** ✅
- [ ] B. By writing to `Loyalty_Tier__c`
- [ ] C. By using `available when` on the Verification subagent
- [ ] D. By manually watching the chat

**Answer:** A

> [!TIP]
>
> **Why:** An `after_reasoning:` block can count turns and force a transition once a threshold is reached.

### Question 6

Which statements about `Contact.Loyalty_Tier__c` are true in this unit? (Select all that apply.)

- [x] **A. It is a Text 50 field.** ✅
- [x] **B. It is managed by CRM.** ✅
- [ ] C. The agent may update it to promote customers.
- [x] **D. It is read-only to the agent and added read-only to the Contact page layout.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The field is Text(50), managed by CRM and read-only to the agent. The agent must never define or call an action that writes it, and must never promise a tier change.

### Question 7

What are the inputs and outputs of the Loyalty Tier Lookup Flow?

- [x] **A. Input: email. Outputs: `loyaltyTier` (String) and `contactFound` (Boolean).** ✅
- [ ] B. Input: loyaltyTier. Output: email.
- [ ] C. Input: order ID. Output: refund amount.
- [ ] D. No inputs; output is a list of all Contacts.

**Answer:** A

> [!TIP]
>
> **Why:** The autolaunched Flow takes an email and returns `loyaltyTier` as a String and `contactFound` as a Boolean. It is exposed as an agent action.

### Question 8

Which is the best description of the testing step in this unit?

- [x] **A. Claude runs 10-15 diverse utterances through the agent using `/agentforce-generate`, `/agentforce-test` and `sf agent` preview chat, then fixes bugs, redeploys and reports recommendations.** ✅
- [ ] B. Testing is only done by hand in the Setup UI.
- [ ] C. Claude tests only one utterance.
- [ ] D. Testing is skipped because the PRD guarantees correctness.

**Answer:** A

> [!TIP]
>
> **Why:** The unit says it is a best practice to have Claude test the agent too. It iterates until results are satisfactory and reports bugs, fixes and next-step recommendations.

### Question 9

The prompts add permissions to allow all Bash commands. How does the unit describe this?

- [ ] A. A best practice for every project
- [x] **B. Only included to expedite the build, not a best practice** ✅
- [ ] C. Required by Salesforce for any deployment
- [ ] D. Something that stops all prompts from ever appearing

**Answer:** B

> [!TIP]
>
> **Why:** The unit says it is included only to expedite the build, not as a best practice. You may still be prompted to continue.

### Question 10

Which skill would you use to assign a permission set such as `AgentSetup` to your user?

- [x] **A. `/dx-org-permission-set-assign`** ✅
- [ ] B. `/agentforce-architecture-analyze`
- [ ] C. `/dx-org-manage`
- [ ] D. `/agentforce-observe`

**Answer:** A

> [!TIP]
>
> **Why:** `/dx-org-permission-set-assign` assigns permission sets. `/agentforce-architecture-analyze` analyzes agent architecture, and `/dx-org-manage` handles org info such as the instance name.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A, B, D |
| 7 | A |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an Agentforce Agent with Claude Code](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents/build-an-agentforce-agent-with-claude-code)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Claude Code for Building Agentforce Agents**](../README.md) · [⬅️ Previous **2️⃣ Configure Claude Code for Salesforce Development**](../02-configure-claude-code-for-salesforce-development/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
