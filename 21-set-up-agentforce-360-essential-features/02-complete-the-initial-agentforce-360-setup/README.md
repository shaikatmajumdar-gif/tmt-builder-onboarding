# Complete the Initial Agentforce 360 Setup

> [!NOTE]
>
> Section 2 of 4 · Module [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features) · original page: [Complete the Initial Agentforce 360 Setup](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/complete-the-initial-agentforce-360-setup)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit gives a five-phase roadmap for the initial Agentforce setup. The phases run in order: Foundation (editions and licenses), Data 360, Einstein and the Einstein Trust Layer, Permissions, and the Build in Agentforce Studio. The message for customers is to follow a sequence, not a feature dump. If you skip a step or change the order, the implementation will fail. The unit also has an "Oh No" troubleshooting checklist and takeaways for sellers guiding customers. Note: from April 2026, agent topics are called subagents. Functionality is the same, and you may see both terms in the docs.

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **1️⃣ Learn Best Practices for Agentforce 360 Configuration**](../01-learn-best-practices-for-agentforce-360-configuration/README.md) · [↪️ Next **3️⃣ Enhance End-User Experience**](../03-enhance-end-user-experience/README.md)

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

### 1. Phase 1: Foundation (Licenses and Editions)

- Check the right keys are in place before you configure anything.
- Edition check: Agentforce requires Enterprise Edition, Unlimited Edition, or Performance Edition.
- License verification: confirm the Agentforce Service/Sales Agent license (the core license).
- Also confirm Agentforce for Service/Sales, which is required for specific capability sets.
- Salesforce Foundations: verify the Entitlements SKU is provisioned. It includes 1K conversations and 200K Einstein requests.

### 2. Phase 2: Data 360 (Critical Dependency)

- Agentforce works hand-in-glove with Data 360. This is the most common point of failure.
- Provisioning check: in Setup go to Salesforce Foundations, find the prompt 'Turn on Data 360...', and select Go to Data 360 Setup. Do not skip this.
- Data 360 is required for Agentforce's knowledge management, analytics, and external data connections.
- Multi-org trap: with a single org, proceed as normal. With multiple orgs, stop and decide whether this org needs its own Data 360 instance or should be a companion to another.
- If it is a companion org, provision the Data 360 One Companion SKU before Agentforce to prevent accidental provisioning.
- Sandbox testing needs credits. A Flex Credits Pack (100K credits) is about $500, and data storage is included at no extra cost under the current provisioning SKU.
- The legacy Data Cloud Provisioning SKU goes end-of-sale for net new accounts on August 1, 2026.

### 3. Phase 3: Einstein and Trust Layer

- Activate Einstein: in Setup, search for Einstein Setup, toggle Turn on Einstein to On, then refresh the browser.
- Configure the Trust Layer: in Setup, search for Einstein Trust Layer. Ensure AES-256 encryption and TLS 1.2+ compliance. Configure Zero Data Retention (ZDR), Toxicity Detection, and Secure Data Retrieval.
- Enable Agentforce: in Setup, search for Agentforce Agents and toggle it On.

### 4. Phase 4: Permissions (Gatekeeper)

- This is where users get locked out. Also pay attention to the permission sets assigned to agents, so agents can reach the data, flows, and prompts they need.
- Admin setup: create an Agentforce Default Admin Permission Set containing API Enabled, Customize Application, and Manage Permission Sets and Profiles.
- User profile rule: users must be assigned the Agent User Profile. Standard profiles with added permissions often fail.
- Assign these user permission sets: Agentforce Service Agent User, Agentforce Service Agent Object Access, and Data 360 User.
- Agent access: in Setup, search for Permission Sets, select Agent Access, and choose which agents a user can view.

### 5. Phase 5: The Build (Agentforce Builder)

- Launch: from the App Launcher, search for and select Agentforce Studio.
- Create: select the type of agent.
- Subagents (Expertise) define what the agent knows, for example Order Management.
- Instructions (Guide) give specific rules on how the agent behaves.
- Actions (Tasks) give real capabilities, such as Answer with Knowledge or Update Record.
- Finish by activating the agent.

### 6. Troubleshooting: Oh No Checklist

- Is the user assigned the Agent User Profile?
- Is Data 360 actually turned on?
- Does the user have 'Customize Application' or 'Manage Bots'?
- Is 'Agentforce for Sales' licensed and enabled?
- Is Data 360 provisioned? Without it you lose RAG (knowledge retrieval) and grounding.

### 7. Seller Takeaways: How to Guide the Customer

- Respect the sequence. Don't let customers build an agent (Phase 5) before configuring the Trust Layer (Phase 3).
- Strategize Data 360. The multi-org conversation must happen before provisioning.
- Permissions matter. 90% of access issues get resolved when customers use the appropriate Agent User Profile.
- Validate by testing at the end of every phase. Don't build on a cracked foundation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The data foundation Agentforce depends on for knowledge management, analytics, and external data connections. It is the most common point of failure if not provisioned. |
| Data 360 One Companion SKU | The SKU to provision in a companion org before Agentforce, to prevent accidental provisioning of a separate Data 360 instance. |
| Einstein Trust Layer | The security layer configured in Setup. It covers AES-256 encryption, TLS 1.2+ compliance, Zero Data Retention, Toxicity Detection, and Secure Data Retrieval. |
| Zero Data Retention (ZDR) | A Trust Layer setting configured in Phase 3. |
| Agent User Profile | The profile users must be assigned for agent access. Standard profiles with added permissions often fail. |
| Agentforce Studio | The place, reached from the App Launcher, where you build agents with subagents, instructions, and actions. |
| Subagents | The expertise of an agent, such as Order Management. They were previously called topics (renamed from April 2026). |
| Actions | The tasks an agent can perform, such as Answer with Knowledge or Update Record. |
| RAG | Retrieval-augmented generation (knowledge retrieval). Without Data 360 provisioned, you lose RAG and grounding. |
| Flex Credits Pack | A pack of 100K credits, about $500, needed for sandbox testing. Data storage is included. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the 5 phases in order.
- [ ] List the 3 eligible editions.
- [ ] Explain why Data 360 is the critical dependency and what the multi-org question is.
- [ ] Know when to provision the Data 360 One Companion SKU (before Agentforce, for companion orgs).
- [ ] Recall the Setup steps: Einstein Setup, Einstein Trust Layer, Agentforce Agents.
- [ ] List the Trust Layer settings: AES-256, TLS 1.2+, ZDR, Toxicity Detection, Secure Data Retrieval.
- [ ] Recall the admin permission set contents and the three user permission sets.
- [ ] Remember the Agent User Profile rule and Agent Access in Permission Sets.
- [ ] Describe the build: Agentforce Studio, then subagents, instructions, actions, and activate.
- [ ] Run through the Oh No checklist.
- [ ] Remember to validate at the end of every phase.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A customer has successfully enabled Einstein and configured the Einstein Trust Layer. What is the next critical step they must complete before building their agent in Agentforce Studio?

- [ ] A. Create custom Subagents and Instructions in Agentforce Studio to define what the agent knows and how it should behave during customer interactions.
- [x] **B. Assign users the Agent User Profile and configure permission sets including Agentforce Service Agent User and Data 360 User permissions.** ✅
- [ ] C. Navigate to Setup, toggle on Agentforce Agents, and verify that the Salesforce Foundations entitlement includes 1K conversations and 200K Einstein requests.
- [ ] D. Launch the App Launcher, select Agentforce Studio, and begin defining Actions that specify the tasks the agent will perform for end users.

**Answer:** B

> [!TIP]
>
> **Why:** After Einstein and the Trust Layer (Phase 3), the roadmap moves to Phase 4: Permissions. Users need the Agent User Profile plus the Agentforce Service Agent User, Agentforce Service Agent Object Access, and Data 360 User permission sets. Options A and D are Phase 5 build activities, which come after permissions. Option C mixes in the entitlement check, which is a Phase 1 task. The Agentforce Agents toggle is only the last step of Phase 3, not the permissions step that prevents lockouts.

### Question 2

Which editions does Agentforce require?

- [ ] A. Professional, Enterprise, or Unlimited
- [x] **B. Enterprise, Unlimited, or Performance** ✅
- [ ] C. Essentials, Professional, or Enterprise
- [ ] D. Developer, Enterprise, or Performance

**Answer:** B

> [!TIP]
>
> **Why:** The unit lists Enterprise, Unlimited, and Performance Editions. Professional and Essentials are not listed.

### Question 3

Which phase order is correct for the initial setup roadmap?

- [x] **A. Foundation, Data 360, Einstein and Trust Layer, Permissions, Build** ✅
- [ ] B. Foundation, Einstein and Trust Layer, Data 360, Build, Permissions
- [ ] C. Data 360, Foundation, Permissions, Einstein and Trust Layer, Build
- [ ] D. Foundation, Permissions, Data 360, Build, Einstein and Trust Layer

**Answer:** A

> [!TIP]
>
> **Why:** The roadmap runs licenses and editions, then Data 360, then Einstein and the Trust Layer, then permissions, then the build. Changing the order causes the implementation to fail.

### Question 4

A customer has several Salesforce orgs and one is a companion org to another. What should you do before Agentforce is provisioned there?

- [x] **A. Provision the Data 360 One Companion SKU before Agentforce** ✅
- [ ] B. Skip Data 360 because the companion org doesn't need it
- [ ] C. Provision a separate Flex Credits Pack
- [ ] D. Assign the Agent User Profile to all users

**Answer:** A

> [!TIP]
>
> **Why:** For a companion org you provision the Data 360 One Companion SKU first. This prevents accidental provisioning of another Data 360 instance. Strategize the multi-org question before provisioning.

### Question 5

A user with a standard profile plus added permissions can't access agents. What is the most likely fix?

- [x] **A. Assign the Agent User Profile** ✅
- [ ] B. Turn off the Trust Layer
- [ ] C. Add more API calls to the org
- [ ] D. Switch the org to Professional Edition

**Answer:** A

> [!TIP]
>
> **Why:** Users must be assigned the Agent User Profile. Standard profiles with added permissions often fail. The unit says 90% of access issues are resolved this way.

### Question 6

Which permissions belong in the Agentforce Default Admin Permission Set?

- [x] **A. API Enabled** ✅
- [x] **B. Customize Application** ✅
- [x] **C. Manage Permission Sets and Profiles** ✅
- [ ] D. Modify All Data

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The admin permission set contains API Enabled, Customize Application, and Manage Permission Sets and Profiles. Modify All Data is not listed.

### Question 7

Which of these are Trust Layer items to configure in Phase 3?

- [x] **A. Zero Data Retention (ZDR)** ✅
- [x] **B. Toxicity Detection** ✅
- [x] **C. Secure Data Retrieval** ✅
- [ ] D. Data 360 One Companion SKU

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Trust Layer covers AES-256 encryption and TLS 1.2+ compliance, plus ZDR, Toxicity Detection, and Secure Data Retrieval. The Companion SKU is a Phase 2 Data 360 provisioning matter.

### Question 8

What do you lose if Data 360 isn't provisioned?

- [x] **A. RAG (knowledge retrieval) and grounding** ✅
- [ ] B. The ability to create profiles
- [ ] C. The App Launcher
- [ ] D. Einstein Setup toggle visibility only

**Answer:** A

> [!TIP]
>
> **Why:** The troubleshooting checklist says that without Data 360 you lose RAG (knowledge retrieval) and grounding. Data 360 is the most common point of failure.

### Question 9

In Agentforce Studio, which component defines the specific rules for how an agent should behave?

- [ ] A. Subagents
- [x] **B. Instructions** ✅
- [ ] C. Actions
- [ ] D. Agent Access

**Answer:** B

> [!TIP]
>
> **Why:** Instructions are the Guide, meaning rules on behavior. Subagents define expertise (what the agent knows). Actions are tasks like Answer with Knowledge or Update Record. Agent Access controls which agents a user can view.

### Question 10

Which statements about sandbox testing costs are accurate according to this unit?

- [x] **A. A Flex Credits Pack of 100K credits is about $500** ✅
- [x] **B. Data storage is included at no extra cost under the current provisioning SKU** ✅
- [ ] C. Sandbox testing needs no credits
- [x] **D. The legacy Data Cloud Provisioning SKU goes end-of-sale for net new accounts on August 1, 2026** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Sandbox testing needs credits, so option C is false. The other three statements come directly from the unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A, B, C |
| 7 | A, B, C |
| 8 | A |
| 9 | B |
| 10 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Complete the Initial Agentforce 360 Setup](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/complete-the-initial-agentforce-360-setup)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **1️⃣ Learn Best Practices for Agentforce 360 Configuration**](../01-learn-best-practices-for-agentforce-360-configuration/README.md) · [↪️ Next **3️⃣ Enhance End-User Experience**](../03-enhance-end-user-experience/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
