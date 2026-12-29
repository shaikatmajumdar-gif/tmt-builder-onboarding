# Articulate Features and Capabilities for Agentforce User Licenses

> [!NOTE]
>
> Section 2 of 2 · Module [Platform and Agentforce User Licenses: Features and Capabilities](https://trailhead.salesforce.com/content/employee/modules/platform-and-agentforce-user-licenses-features-and-capabilities) · original page: [Articulate Features and Capabilities for Agentforce User Licenses](https://trailhead.salesforce.com/content/employee/modules/platform-and-agentforce-user-licenses-features-and-capabilities/articulate-features-and-capabilities-for-agentforce-user-licenses)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the Agentforce User License (AUL): the "seed" license that connects every employee and contractor to Salesforce, Slack, and Agentforce. You learn what an AUL is, which standard objects it reaches, its limitations, how it fits in the AUL, Salesforce Platform Login, and Platform User License (PUL) framework, how to position it with stakeholders, and how the "Seed and Grow" strategy plays out in an HOA management company use case. It also covers a deal-win example about an airline's TechOps team.

---
---

[↩️ Back to **Platform and Agentforce User Licenses: Features and Capabilities**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Capabilities for Platform User Licenses**](../01-articulate-features-and-capabilities-for-platform-user-licen/README.md)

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

### 1. What an AUL is

- An Agentforce User License (AUL) connects every employee and contractor to Salesforce, Slack, and Agentforce. It acts as the service interface for an organization.
- Staff can talk to AI agents in Slack to ask questions, submit requests, and check statuses without needing full CRM access.
- Ask questions: an agent finds answers from the Knowledge Base, such as the jury duty policy or how to reset a VPN.
- Submit requests: users log support tickets or cases for IT and HR from the chat window.
- Check status: users see updates on open cases or tasks without contacting a human agent.
- An AUL is a SKU, but the underlying license provisioned to users is the Unified Employee License (UEL).
- AULs let organizations deploy employee apps and agents for all employees across Salesforce via Slack. They connect departments like HR, Legal, and Finance and power use cases such as IT Service Management (ITSM) and Employee Success.
- Employee agents are deployed on Slack and Experience Cloud sites.
- Prerequisites: Salesforce Foundations, Data 360 Provisioning, and Salesforce Foundations - Entitlements - Flex Credits. AUL users consume flex credits when an action is triggered while using Agentforce.
- Check the Internal Agentforce User License FAQs for the latest prerequisites and requirements.

### 2. Building the agentic enterprise on the Headless 360 platform

- Modern CIOs invest in AI across departments for their employees, not just for one department.
- The Headless 360 platform supports an agentic enterprise in three ways: Slack as the conversational interface for day-to-day work; low-code and pro-code tools to build custom agents and apps; and out-of-the-box or custom employee agents.
- The AUL is the essential SEED license. It gives easy access to wall-to-wall offerings for any employee, regardless of department.

### 3. Considerations and limitations

- Objects: Cases, activities and tasks, and calendar and events are create, read, update, and delete (CRUD). Knowledge articles, accounts, and contacts are read only.
- The four standard objects highlighted in the unit are Accounts, Contacts, Knowledge, and Cases.
- No custom objects. If a use case needs custom object access, a higher-tier license is required.
- Interface restrictions: AUL agents and apps are accessible only via Slack or Experience Cloud sites, with no direct access to the standard Salesforce Lightning UI.
- Fixed entitlements: AULs do not increase platform-wide limits such as API calls or data storage.
- Internal use only: for employees and contractors, not external customers.

### 4. A scalable licensing framework (Seed and Grow)

- Selling an AUL launches a journey, not just a deal. Salesforce is moving toward a Slack-first UI, and the AUL is the foundational conversational layer.
- AUL is the seed: simple FAQ agents that tap into the Knowledge base, ITSM, and HR Requestor in Slack or a portal.
- Salesforce Platform Login is the growth step: infrequent access for custom app users, to build quickly.
- Platform User License (PUL) is full scale: build custom apps and agents.
- Organizations graduate up the tiers as AI maturity grows and departments need custom objects or bespoke apps.

### 5. Positioning AULs and knowing the customer

- Focus stakeholder conversations on time-to-value and operational efficiency.
- Wall-to-wall agentic strategy: avoids AI silos, so everyone (such as HR in London and IT in San Francisco) works from the same single source of truth.
- Slack-first employee experience: employees prefer their existing communication tools to a new CRM interface. This lowers the barrier to adoption and speeds ROI.
- Lowered support costs: AULs suit requestor personas. FAQ agents use Salesforce Knowledge and manage cases in Slack, reducing manual tickets for ITSM and HR help desks.
- Top-priority customers already have Slack, do not have a Salesforce Core license for all employees, and want Agentforce for every employee.
- Existing Salesforce CRM customers looking to give additional users Agentforce access are also a priority.

### 6. Use case: HOA management company

- Problem: hundreds of property managers and maintenance staff in the field face information silos. They waste time hunting for HR policies and SOPs, so service is inconsistent.
- Phase 1, the AUL seed: agents run in Slack and an internal portal using Accounts, Contacts, Knowledge, and Cases. An Employee Knowledge Agent summarizes HR and IT policies. A Process Guidance Agent gives step-by-step instructions, such as onboarding new building managers. A Basic Intake Agent uses Cases to route complex issues to back-office teams.
- Phase 2, scaling with PUL: the company needs to track amenity reservations, property violations, and vendor contracts, which need custom objects. PULs bring custom objects, enhanced security (sharing and access controls), and an operations orchestrator agent that coordinates vendor tasks and property inspections.
- Phase 3, the resident experience: a resident portal with a resident concierge agent answers policy questions. Residents submit architectural requests, book amenities, and view and resolve violations. An approval workflow agent evaluates requests for compliance before routing them to a manager for a digital signature.
- Analogy: moving from AUL to PUL is like upgrading from a basic toolkit to a full workshop.

### 7. Deal win: airline TechOps (internal only)

- The customer is a major U.S. airline whose TechOps team maintains over 850 aircraft and thousands of ground equipment assets.
- Challenge: Salesforce was limited to a core group of 4,000 users. They needed to add 11,000 users to initiate and process service requests in custom applications.
- Journey: the opportunity came from an App Dev entry point. It used license swaps and new seats.
- Solution: Lightning Platform Plus. Future Agentforce use could enable proactive support, with predictive data and custom agents suggesting a support request before an incident occurs.
- This story is internal only. Use the Platform Customer Stories deck for externally approved stories.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce User License (AUL) | A SKU that is the seed license connecting every employee and contractor to Salesforce, Slack, and Agentforce for internal service use. |
| Unified Employee License (UEL) | The underlying license actually provisioned to users when an AUL is purchased. |
| Seed and Grow | Strategy of starting with AULs for broad employee service and graduating to Platform Login and Platform User Licenses as needs mature. |
| Platform User License (PUL) | Full-scale license for building custom apps and agents, with custom objects and enhanced security. |
| Salesforce Platform Login | Growth-tier license giving infrequent access to custom app users. |
| Headless 360 platform | The platform used to build the agentic enterprise with Slack, low-code and pro-code tools, and employee agents. |
| Flex Credits | Entitlement consumed by AUL users when an action is triggered while using Agentforce. |
| Requestor persona | An employee seeking support, such as from IT or HR. This persona is a perfect fit for AULs. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define an AUL and explain that the UEL is the license actually provisioned.
- [ ] List the four standard objects (Accounts, Contacts, Knowledge, Cases) and which are CRUD and which are read only.
- [ ] State the AUL limitations: no custom objects, Slack or Experience Cloud only, fixed entitlements, internal use only.
- [ ] Name the prerequisites and explain that flex credits are consumed when Agentforce actions are triggered.
- [ ] Explain the Seed and Grow tiers: AUL, Salesforce Platform Login, Platform User License.
- [ ] Describe the three positioning points: wall-to-wall strategy, Slack-first experience, and lowered support costs.
- [ ] Identify top-priority AUL customers.
- [ ] Walk through the three HOA phases and the agents in each.
- [ ] Recall the airline TechOps deal win details and that the story is internal only.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which four standard objects are accessible with create, read, update, and delete (CRUD) or read-only permissions through an Agentforce User License (AUL)?

- [ ] A. Leads, Opportunities, Campaigns, and Forecasts
- [ ] B. Custom Objects, Products, Pricebooks, and Assets
- [ ] C. Leads, Orders, Solutions, and Contracts
- [x] **D. Accounts, Contacts, Knowledge, and Cases** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit names Accounts, Contacts, Knowledge, and Cases as the four standard objects in an AUL. Cases are CRUD, while Knowledge, accounts, and contacts are read only. The other options include sales objects or custom objects, which an AUL does not provide.

### Question 2

In the “Seed and Grow” strategy, why is the Agentforce User License (AUL) considered the seed for an organization’s agentic enterprise journey?

- [ ] A. It provides the full administrative rights required to build complex custom applications and bespoke data models.
- [x] **B. It allows an organization to immediately deploy AI agents to the entire workforce via existing tools like Slack.** ✅
- [ ] C. It automatically upgrades all legacy CRM licenses to the latest Agentforce Service Agent (ASA) tier.
- [ ] D. It increases platform-wide limits for API calls and data storage to support large-scale data ingestion.

**Answer:** B

> [!TIP]
>
> **Why:** The AUL is the seed because it puts Agentforce in the hands of the whole workforce through tools they already use, like Slack. It does not allow custom objects, it does not upgrade licenses, and it does not raise API or storage limits.

### Question 3

Which license is actually provisioned to users when a customer buys an AUL SKU?

- [ ] A. Salesforce Platform Login
- [x] **B. Unified Employee License (UEL)** ✅
- [ ] C. Platform User License (PUL)
- [ ] D. Lightning Platform Plus

**Answer:** B

> [!TIP]
>
> **Why:** The AUL is a SKU, but the underlying license provisioned to users is the Unified Employee License.

### Question 4

Through which interfaces can agents and apps powered by an AUL be accessed? Select all that apply.

- [x] **A. Slack** ✅
- [x] **B. Experience Cloud sites** ✅
- [ ] C. The standard Salesforce Lightning UI
- [ ] D. Custom objects in a Lightning app

**Answer:** A, B

> [!TIP]
>
> **Why:** AUL agents and apps are limited to Slack and Experience Cloud sites. There is no direct Lightning UI access and no custom objects.

### Question 5

Which of the following is a limitation of AULs? Select all that apply.

- [x] **A. They do not provide access to custom objects.** ✅
- [x] **B. They do not increase platform-wide limits such as API calls or data storage.** ✅
- [ ] C. They are intended for external customers.
- [x] **D. They are intended for employees and contractors only.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** AULs have no custom objects, have fixed entitlements, and are internal use only. They are not for external customers.

### Question 6

A customer's HOA company needs to track amenity reservations, property violations, and vendor contracts. What is the right move?

- [ ] A. Stay on AUL and use the four standard objects
- [x] **B. Graduate to Platform User Licenses to gain custom objects** ✅
- [ ] C. Buy more flex credits to unlock custom objects on the AUL
- [ ] D. Move agents to the Lightning UI under the AUL

**Answer:** B

> [!TIP]
>
> **Why:** Specialized data needs custom objects, which AULs do not support. The HOA graduated to PULs, which provide custom objects, enhanced security, and an operations orchestrator agent.

### Question 7

Which customer is a top-priority prospect for an AUL?

- [ ] A. A customer with no Slack that wants only a few power users in CRM
- [x] **B. A customer that already has Slack, lacks a Core license for all employees, and wants Agentforce for every employee** ✅
- [ ] C. A customer wanting an external customer portal for its clients
- [ ] D. A customer needing heavy custom object data models for a few developers

**Answer:** B

> [!TIP]
>
> **Why:** Priority customers already have Slack, do not have Core licenses for all employees, and want Agentforce for everyone. Existing CRM customers wanting Agentforce for more users are also a priority.

### Question 8

Which prerequisites does an organization need for AUL?

- [x] **A. Salesforce Foundations, Data 360 Provisioning, and Salesforce Foundations - Entitlements - Flex Credits** ✅
- [ ] B. Sales Cloud Unlimited, Marketing Cloud, and Commerce Cloud
- [ ] C. Platform User Licenses and Lightning Platform Plus
- [ ] D. Experience Cloud Partner licenses only

**Answer:** A

> [!TIP]
>
> **Why:** The unit lists Salesforce Foundations, Data 360 Provisioning, and Salesforce Foundations - Entitlements - Flex Credits. AUL users consume flex credits when Agentforce actions are triggered.

### Question 9

In the licensing framework, which order correctly shows seed, growth, and full scale?

- [ ] A. Platform User License, Salesforce Platform Login, AUL
- [x] **B. AUL, Salesforce Platform Login, Platform User License** ✅
- [ ] C. Salesforce Platform Login, AUL, Platform User License
- [ ] D. AUL, Platform User License, Salesforce Platform Login

**Answer:** B

> [!TIP]
>
> **Why:** AUL is the seed for simple FAQ agents. Platform Login is the growth step for infrequent custom app users. PUL is full scale for building custom apps and agents.

### Question 10

In Phase 1 of the HOA story, which agent uses Cases to route complex issues to the right back-office teams?

- [ ] A. Employee Knowledge Agent
- [ ] B. Process Guidance Agent
- [x] **C. Basic Intake Agent** ✅
- [ ] D. Resident Concierge Agent

**Answer:** C

> [!TIP]
>
> **Why:** The Basic Intake Agent uses Cases for routing. The Employee Knowledge Agent summarizes policies using Knowledge. The Process Guidance Agent gives step-by-step instructions. The resident concierge agent comes later, in Phase 3.

### Question 11

Which solution did the airline TechOps customer implement to add 11,000 users to its custom applications?

- [ ] A. Agentforce User License
- [x] **B. Lightning Platform Plus** ✅
- [ ] C. Salesforce Platform Login only
- [ ] D. Slack Enterprise Grid

**Answer:** B

> [!TIP]
>
> **Why:** The airline implemented Lightning Platform Plus, using license swaps and new seats, to build custom application features for initiating and processing technical requests.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | A, B |
| 5 | A, B, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Articulate Features and Capabilities for Agentforce User Licenses](https://trailhead.salesforce.com/content/employee/modules/platform-and-agentforce-user-licenses-features-and-capabilities/articulate-features-and-capabilities-for-agentforce-user-licenses)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Platform and Agentforce User Licenses: Features and Capabilities**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Capabilities for Platform User Licenses**](../01-articulate-features-and-capabilities-for-platform-user-licen/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
