# Connect Agents to Lightning Experience and Email

> [!NOTE]
>
> Section 2 of 4 · Module [Agentforce Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels) · original page: [Connect Agents to Lightning Experience and Email](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/connect-agents-to-lightning-experience-and-email)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce internal deployment channels put AI where employees already work: Lightning Experience, collaboration hubs such as Microsoft Teams, and email. Each channel solves a different productivity problem, from contextual CRM automation to taming the asynchronous email surge, and all of them stay inside the Salesforce ecosystem. The unit also gives sellers a positioning playbook built on the digital workforce narrative and on ROI proof points.

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **1️⃣ Explore Supported Deployment Channels**](../01-explore-supported-deployment-channels/README.md) · [↪️ Next **3️⃣ Connect Agents to Messaging Channels**](../03-connect-agents-to-messaging-channels/README.md)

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

- Describe how Agentforce integrates with Lightning Experience and email to support sales and service workflows.
- Explain the productivity and ROI benefits of deploying agents in CRM and collaboration environments.
- The three internal channels covered are Lightning Experience, collaboration hubs (for example Microsoft Teams) and email. Each tackles a distinct productivity challenge.

### 2. Lightning Experience: the productivity hub

- Agent deployment in Lightning Experience is the foundation for employee-facing automation.
- Contextual intelligence: agents are embedded directly in the CRM. They can summarize records, update fields and search knowledge bases within the user's natural workflow.
- Native permissions: the agent is built on the platform, so it respects every security rule and sharing setting already set up in the org.
- Integrated workflow: the agent has native access to the 27 years of workflows, Apex code and business processes that run the customer's business.

### 3. The collaboration teammate

- Customers can bring CRM data into collaboration hubs through autonomous agents.
- Platform portability: with the Agentforce Experience Layer, a business builds logic once and it renders natively as a component.
- Employee support: agents handle routine internal questions such as 'What is the status of this IT ticket?'. Teams can stay in their primary collaboration hub.
- Cross-cloud intelligence: a service agent can learn from sales data and the reverse, which breaks down departmental silos.

### 4. Email: manage the asynchronous surge

- Email is a high-volume, high-friction channel and one of the fastest places to show Agentforce ROI.
- Autonomous triage: agents read unstructured incoming emails, categorize them, and autonomously draft professional responses or create CRM cases.
- Learning architecture: AI workflows extract structured insights, such as competitor mentions or customer pain points, from email threads. They log these to custom objects for analysis.
- Seamless escalation: if an inquiry is too complex, the agent summarizes the whole thread and routes it to a service rep. The rep gets full context, so customers never have to repeat themselves.

### 5. The seller playbook: positioning internal agents

- Lead with the digital workforce narrative.
- Augmentation over replacement: agents are not replacing employees. They reclaim the 500,000+ hours human teams spend on repetitive tasks.
- Immediate ROI: cite customers like Smartsheet, whose employees saved 54 minutes per day after deploying internal help desk agents.

### 6. What's next

- The next unit covers external digital messaging channels such as WhatsApp and SMS. These deliver 24/7 service without additional headcount.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning Experience agent | An Agentforce agent embedded in the CRM UI. It summarizes records, updates fields and searches knowledge inside the user's workflow. |
| Agentforce Experience Layer | Lets a business build agent logic once and have it render natively as a component in different surfaces, such as collaboration hubs. |
| Autonomous triage | An agent reads unstructured incoming emails, categorizes them, and drafts responses or creates CRM cases on its own. |
| Seamless escalation | The agent summarizes the full thread and routes it to a service rep, so full context is kept. |
| Digital workforce narrative | A positioning approach in which agents augment employees by reclaiming time spent on repetitive tasks, rather than replacing them. |
| Native permissions | The agent follows the org's existing security rules and sharing settings, because it is built on the platform. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three internal channels: Lightning Experience, collaboration hubs such as Teams, and email.
- [ ] List what Lightning Experience agents do: summarize records, update fields, search knowledge.
- [ ] Explain why native permissions matter.
- [ ] Explain the Agentforce Experience Layer and what 'build once' means.
- [ ] Describe email autonomous triage, learning architecture and seamless escalation.
- [ ] Recall the seller talking points: augmentation over replacement, 500,000+ hours, and Smartsheet saving 54 minutes per day.
- [ ] Know the next unit covers external messaging channels: WhatsApp and SMS.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A Sales leader asks how Agentforce can reduce manual work for their reps within Salesforce without requiring reps to switch to a separate app. Which deployment option best addresses this?

- [ ] A. An Agentforce email agent that autonomously handles all inbound Sales inquiries and creates CRM cases without rep involvement
- [ ] B. An Agentforce Voice agent deployed via Partner Telephony so reps can call the agent directly from any phone
- [x] **C. An agent deployed within Lightning Experience that surfaces contextual intelligence and automates next steps natively inside the CRM where reps already work** ✅
- [ ] D. A WhatsApp-based agent that sends reps proactive deal alerts and suggested responses via mobile messaging

**Answer:** C

> [!TIP]
>
> **Why:** A Lightning Experience agent is embedded in the CRM, so reps get contextual intelligence and automation without leaving it. The email, voice and WhatsApp options all move reps to other channels or tools, or don't address the rep workflow in the CRM.

### Question 2

A service leader wants to deploy Agentforce to handle inbound customer emails autonomously—triage, draft responses, and escalate when needed. Which deployment best supports this use case?

- [ ] A. Lightning Experience deployment with an email action, which lets reps manually trigger email drafts from within the CRM
- [x] **B. An Agentforce email agent that monitors inbound messages, classifies intent, drafts contextual replies, and routes complex cases to a rep** ✅
- [ ] C. A WhatsApp agent with an email fallback, which converts WhatsApp conversations into email threads for customers who prefer async communication
- [ ] D. An SMS agent that sends outbound email summaries to customers after each interaction is resolved

**Answer:** B

> [!TIP]
>
> **Why:** The email agent matches the autonomous triage, response drafting and escalation described for email. The first option is manual rather than autonomous. The WhatsApp and SMS options are different channels and don't handle inbound email.

### Question 3

Why does an agent in Lightning Experience respect the org's existing security and sharing settings?

- [ ] A. It runs outside Salesforce and copies the rules
- [x] **B. It is built on the platform, so it uses native permissions** ✅
- [ ] C. Admins must rebuild the rules for each agent
- [ ] D. It ignores sharing to work faster

**Answer:** B

> [!TIP]
>
> **Why:** Because the agent is built on the platform, it respects every security rule and sharing setting already in the org. It needs no copied or rebuilt rules, and it doesn't bypass sharing.

### Question 4

Which are capabilities of agents embedded in Lightning Experience? Select all that apply.

- [x] **A. Summarizing records** ✅
- [x] **B. Updating fields** ✅
- [x] **C. Searching knowledge bases** ✅
- [ ] D. Replacing the CRM data model

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists summarizing records, updating fields and searching knowledge bases within the user's workflow. Replacing the data model is not mentioned.

### Question 5

What does the Agentforce Experience Layer enable in collaboration hubs?

- [x] **A. Building logic once and rendering it natively as a component** ✅
- [ ] B. Rewriting the agent for every hub
- [ ] C. Disabling CRM data access
- [ ] D. Converting email to SMS

**Answer:** A

> [!TIP]
>
> **Why:** The Experience Layer provides platform portability. A business builds logic once and it renders natively as a component.

### Question 6

In the email channel, what happens when an inquiry is too complex for the agent?

- [ ] A. The agent closes the email
- [x] **B. The agent summarizes the whole thread and routes it to a service rep, keeping context** ✅
- [ ] C. The customer must restate the issue to a rep
- [ ] D. The email is deleted and a case is created

**Answer:** B

> [!TIP]
>
> **Why:** Seamless escalation means the agent passes a summary of the full thread to a rep, so customers don't have to repeat themselves.

### Question 7

How can email AI workflows support analysis, such as competitor mentions or customer pain points?

- [x] **A. They extract structured insights from email threads and log them to custom objects** ✅
- [ ] B. They forward every email to the sales manager
- [ ] C. They delete unstructured emails
- [ ] D. They only work in Teams

**Answer:** A

> [!TIP]
>
> **Why:** The learning architecture extracts structured insights from unstructured email threads and logs them directly to custom objects for analysis.

### Question 8

Which message best fits the seller playbook for internal agents?

- [ ] A. Agents will replace employees to cut headcount
- [x] **B. Agents augment employees by reclaiming the 500,000+ hours spent on repetitive tasks** ✅
- [ ] C. Agents only work for external customers
- [ ] D. Agents require a separate app for reps

**Answer:** B

> [!TIP]
>
> **Why:** The playbook stresses augmentation over replacement, using the digital workforce narrative and the 500,000+ hours reclaimed from repetitive work.

### Question 9

Which customer example is cited as immediate ROI from an internal help desk agent?

- [x] **A. Smartsheet, saving employees 54 minutes per day** ✅
- [ ] B. Smartsheet, saving 5 minutes per week
- [ ] C. A WhatsApp retailer saving 24 hours per day
- [ ] D. Microsoft, saving 500,000 hours

**Answer:** A

> [!TIP]
>
> **Why:** Smartsheet saved employees 54 minutes per day by deploying internal help desk agents.

### Question 10

Which cross-cloud benefit is described for collaboration-hub agents?

- [x] **A. A service agent can learn from sales data and vice versa** ✅
- [ ] B. Sales and service data must stay separate
- [ ] C. Agents only read service data
- [ ] D. Agents need separate permission models per cloud

**Answer:** A

> [!TIP]
>
> **Why:** Cross-cloud intelligence lets a service agent learn from sales data and the reverse, which breaks down departmental silos.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Connect Agents to Lightning Experience and Email](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/connect-agents-to-lightning-experience-and-email)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **1️⃣ Explore Supported Deployment Channels**](../01-explore-supported-deployment-channels/README.md) · [↪️ Next **3️⃣ Connect Agents to Messaging Channels**](../03-connect-agents-to-messaging-channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
