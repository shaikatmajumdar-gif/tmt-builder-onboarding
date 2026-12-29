# Get Your Demo Org and Slide Template

> [!NOTE]
>
> Section 1 of 4 · Module [Advanced Agentic Workflow Architecture](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture) · original page: [Get Your Demo Org and Slide Template](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/get-your-demo-org)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit gets you ready for the Agentforce trail and its 5-day live training. You provision a demo org from a template called Agentforce NOW Workshop - Headless 360 & Agentforce Vibes. You can get it either through OrgFarm or through Solutions Workspace. Then you turn on Einstein, Agentforce Agents and Data Cloud, and create a baseline agent called Customer Support Assistant from an Agent Script. You also get the slide template for the capstone executive presentation. You use the demo org throughout the trail to practice features hands-on, such as state variables in Agentforce Builder. The unit takes about 15 minutes to read, but org provisioning can take much longer.

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [↪️ Next **2️⃣ Operationalize Hybrid Reasoning and Agent Script**](../02-operationalize-hybrid-reasoning-and-agent-script/README.md)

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

- Provision and prepare a demo org by enabling Einstein, Agentforce Agents and Data 360.
- Create a baseline Agentforce agent from a script and get the slide deck for the capstone project.
- Use the demo org to review and practice product features throughout the trail.

### 2. Option 1: Get a demo org from OrgFarm

- Log in to Okta, then log in to OrgFarm.
- Go to the template named Agentforce NOW Workshop - Headless 360 & Agentforce Vibes and select Use Template.
- In the Single/On-Demand Production Org tile, select Request an Org.
- Select your Organization Name and set an Expiry Date up to 30 days in the future, then select Submit Request.
- Check status in the My Orgs section. Creation can take a few minutes and may take over an hour.
- When it is done, select Open to open the org, or click the tile to see Access Details (Username and Password).

### 3. Option 2: Get a demo org from Solutions Workspace

- Use this option if you prefer to manage demo orgs in Solutions Workspace. Copy the TTID (Trialforce ID) from the same template in OrgFarm.
- Log in to Okta and then Solutions Workspace. Select the Demos icon in the left menu, then Create & Manage.
- Enter a Name for the org (for example Vibe Coding Workshop) and paste the Trialforce ID.
- Associate the demo org with a specific opportunity, because you are building a demo for a specific use case. If you don't, the org expires in 30 days.
- Select Create Demo. The status can take a few hours to change from Signup In Progress to Login, so refresh every 15 minutes.
- Select Login to open the org. If you land on a Salesforce Classic page with an Insufficient Privileges error, select Switch to Lightning Experience.

### 4. Turn on Einstein, Agentforce and Data Cloud

- From the Setup gear icon, select Setup. Turn on Einstein if it isn't already enabled, refresh the browser, then turn on Agentforce Agents.
- From the Setup gear icon, select Data Cloud Setup.
- If you see the error 'We hit a snag. We couldn't set up your metadata.', select Retry. It should then finish setting up.

### 5. Create the baseline agent

- Open the App Launcher, search for Agentforce Studio and open it.
- Select the drop-down arrow next to New Agent, then New from Script. Paste the whole Agent Script into the Create agent from script dialog.
- Select Create Agent and Save, then Select User to assign a user to the agent.
- In the Explorer pane, blue dots next to labels mean unsaved work. Red dots or red text mean errors you must fix before testing.
- Select Commit Version (and confirm) to create a working version to fall back on. Then select Activate (and confirm).
- If the agent can't activate, toggle Agentforce off and back on.
- The script defines agent Customer Support Assistant (developer name `Customer_Support_Assistant`, template `SvcCopilotTmpl__AgentforceServiceAgent`). It has an `agent_router` start agent that transitions to the subagents orders, refunds, preferences, escalation, off_topic and ambiguous_question. It uses linked variables (such as `EndUserId` and `ContactId`) and mutable variables (such as `LoyaltyTier` and `Checked_Loyalty_Tier`).

### 6. Slide template and using the org

- In the 5-day live training you build an executive-level presentation to go with your demonstration.
- Copy the Salesforce First Call Deck: Corporate Presentation FY27 - Welcome to the Agentic Enterprise. It centers on an agentic enterprise architecture with four connected systems: Slack, Agentforce, Customer 360 and Data 360.
- A companion Messaging Guidebook covers messaging hierarchy, tone and voice.
- Use the demo org to practice building an agent, connecting it to Data 360, ingesting third-party data and more. Open it when you learn features like state variables to practice in Agentforce Builder.
- Use the Slack channel #agentforce-now-in-a-box for help.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| OrgFarm | An internal tool, accessed after Okta login, where you request a demo org from a template. |
| Solutions Workspace | An alternative place to create and manage demo orgs, using the Trialforce ID (TTID) copied from the OrgFarm template. |
| TTID / Trialforce ID | The ID of the OrgFarm template that you enter in Solutions Workspace to spin up a demo org. |
| Agentforce Studio | The App Launcher app where you create agents, including from a script. |
| Agent Script | A script that defines an agent's system instructions, config, variables, language, start agent and subagents. You paste it in to create an agent. |
| Commit Version | Saves a working version of the agent that you can return to if later changes go wrong. |
| First Call Deck | The Salesforce slide template, Corporate Presentation FY27 - Welcome to the Agentic Enterprise, used for the capstone presentation. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Agent Script structure (excerpt)

```yaml
config:
    developer_name: "Customer_Support_Assistant"
    agent_template: "SvcCopilotTmpl__AgentforceServiceAgent"
    agent_label: "Customer Support Assistant"
variables:
    Checked_Loyalty_Tier: mutable boolean = False
start_agent agent_router:
    label: "Agent Router"
    reasoning:
        actions:
            go_to_orders: @utils.transition to @subagent.orders
            go_to_refunds: @utils.transition to @subagent.refunds
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name both ways to get a demo org (OrgFarm and Solutions Workspace) and what each needs (Okta login; TTID for Solutions Workspace).
- [ ] Remember the OrgFarm expiry limit of 30 days and the 30-day expiry without an opportunity in Solutions Workspace.
- [ ] Know the setup order: turn on Einstein, refresh, turn on Agentforce Agents, then run Data Cloud Setup (Retry on the metadata error).
- [ ] Know the steps to create the agent: Agentforce Studio, New from Script, Create Agent and Save, Select User, Commit Version, Activate.
- [ ] Know what blue and red dots in the Explorer pane mean.
- [ ] Know the slide template and the Messaging Guidebook.
- [ ] Know the help channel: #agentforce-now-in-a-box.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you get a demo org for this demo lab?

- [ ] A. Salesforce.com
- [ ] B. The STORM app in Slack
- [ ] C. Org62
- [x] **D. Solutions Workspace** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit gives two ways to get the demo org: OrgFarm and Solutions Workspace. Of the listed options, only Solutions Workspace is one of them.

### Question 2

What is the longest expiry date you can set when requesting an org in OrgFarm?

- [ ] A. 7 days
- [x] **B. 30 days** ✅
- [ ] C. 60 days
- [ ] D. 90 days

**Answer:** B

> [!TIP]
>
> **Why:** OrgFarm lets you set an expiry date up to 30 days in the future.

### Question 3

Which two options does the unit give for getting a demo org?

- [x] **A. OrgFarm** ✅
- [x] **B. Solutions Workspace** ✅
- [ ] C. Org62
- [ ] D. Developer Edition signup

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit lists OrgFarm and Solutions Workspace. The others are not mentioned.

### Question 4

In Solutions Workspace, what do you enter to spin up the org from the template?

- [x] **A. The Trialforce ID (TTID) copied from the OrgFarm template** ✅
- [ ] B. Your Okta password
- [ ] C. The agent's developer name
- [ ] D. The Slack channel ID

**Answer:** A

> [!TIP]
>
> **Why:** You copy the TTID from the Agentforce NOW Workshop - Headless 360 & Agentforce Vibes template in OrgFarm and enter it as the Trialforce ID.

### Question 5

Why should you associate a Solutions Workspace demo org with an opportunity?

- [ ] A. It makes provisioning faster
- [x] **B. Without one, the demo org expires in 30 days** ✅
- [ ] C. It enables Data Cloud automatically
- [ ] D. It is required to log in

**Answer:** B

> [!TIP]
>
> **Why:** The org is for a demo built for a specific use case. If you don't specify an opportunity, it expires in 30 days.

### Question 6

After logging in you see a Salesforce Classic page with an Insufficient Privileges error. What should you do?

- [ ] A. Request a new org
- [x] **B. Select Switch to Lightning Experience** ✅
- [ ] C. Turn Einstein off
- [ ] D. Retry Data Cloud Setup

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to select Switch to Lightning Experience at the top of the page.

### Question 7

Data Cloud Setup shows 'We hit a snag. We couldn't set up your metadata.' What should you do?

- [ ] A. Delete the org
- [x] **B. Select Retry** ✅
- [ ] C. Contact your manager before doing anything else
- [ ] D. Turn off Einstein

**Answer:** B

> [!TIP]
>
> **Why:** Selecting Retry should let the setup finish successfully.

### Question 8

Which features do you turn on in Setup before creating the agent?

- [x] **A. Einstein, then Agentforce Agents (after refreshing the browser)** ✅
- [ ] B. Only Slack
- [ ] C. Only Data Cloud
- [ ] D. Experience Cloud

**Answer:** A

> [!TIP]
>
> **Why:** Turn on Einstein if it isn't already on, refresh the browser, then turn on Agentforce Agents. Data Cloud is set up separately through Data Cloud Setup.

### Question 9

In the Explorer pane of Agentforce Builder, what do red dots or red text mean?

- [ ] A. Unsaved work
- [x] **B. Errors to fix before testing the agent** ✅
- [ ] C. The agent is active
- [ ] D. The agent was committed

**Answer:** B

> [!TIP]
>
> **Why:** Blue dots mean unsaved work. Red dots or red text mean errors you must correct before testing.

### Question 10

Why do you select Commit Version before activating the agent?

- [x] **A. It creates a working version to refer back to if later changes go wrong** ✅
- [ ] B. It assigns the user to the agent
- [ ] C. It enables Agentforce
- [ ] D. It deletes the script

**Answer:** A

> [!TIP]
>
> **Why:** A committed version is a known working baseline to build on or return to.

### Question 11

Your agent won't activate. What does the unit suggest?

- [x] **A. Toggle Agentforce off and back on** ✅
- [ ] B. Recreate the org
- [ ] C. Remove the script
- [ ] D. Switch to Classic

**Answer:** A

> [!TIP]
>
> **Why:** The unit's tip is to toggle Agentforce off, then back on.

### Question 12

Which four connected systems anchor the First Call Deck's agentic enterprise architecture?

- [x] **A. Slack, Agentforce, Customer 360, Data 360** ✅
- [ ] B. Tableau, MuleSoft, Heroku, Slack
- [ ] C. Sales Cloud, Service Cloud, Marketing Cloud, Commerce Cloud
- [ ] D. Okta, OrgFarm, Solutions Workspace, Slack

**Answer:** A

> [!TIP]
>
> **Why:** The deck centers on Slack, Agentforce, Customer 360 and Data 360.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | A, B |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | A |
| 11 | A |
| 12 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Your Demo Org and Slide Template](https://trailhead.salesforce.com/content/employee/modules/advanced-agentic-workflow-architecture/get-your-demo-org)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Advanced Agentic Workflow Architecture**](../README.md) · [↪️ Next **2️⃣ Operationalize Hybrid Reasoning and Agent Script**](../02-operationalize-hybrid-reasoning-and-agent-script/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
