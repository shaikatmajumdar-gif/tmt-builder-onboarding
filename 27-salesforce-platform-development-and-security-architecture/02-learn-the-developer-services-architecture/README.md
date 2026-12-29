# Learn the Developer Services Architecture

> [!NOTE]
>
> Section 2 of 3 · Module [Salesforce Platform Development and Security Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture) · original page: [Learn the Developer Services Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/learn-the-developer-services-architecture)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Developer Services support Agent and Application Lifecycle Management (ALM) on the Salesforce Platform. ALM is what you do (building and managing changes to agents and apps from design to release). DevOps is how you do it (culture, practices and tools that shorten the development lifecycle). The lifecycle has four stages, Build, Test, Deploy and Observe, all sitting on a foundation of Governance. The unit covers the tools for each stage and the governance topics: the Trust Layer, Guardian, Digital Wallet, and Agentforce User Licenses (AULs) and Platform User Licenses (PULs).

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [⬅️ Previous **1️⃣ Explore the Foundations of Salesforce Platform**](../01-explore-the-foundations-of-salesforce-platform/README.md) · [↪️ Next **3️⃣ Discover the Salesforce Guardian Architecture**](../03-discover-the-salesforce-guardian-architecture/README.md)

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

### 1. ALM and DevOps

- ALM is the process of building and managing changes to agents and applications from design to final release. Think of it as what you do.
- DevOps combines cultural philosophies, practices and tools to shorten the software development lifecycle. Think of it as how you do it.
- DevOps breaks down barriers between development and operations teams. This speeds feature delivery and improves support.
- The same lifecycle applies whether a team customizes out-of-the-box apps such as Sales Cloud, builds from scratch, or embeds Agentforce in existing apps.
- The lifecycle starts with defining goals, mapping requirements and creating a roadmap, so that solutions address the right business problems.

### 2. Four core stages plus Governance

- Build: developers and admins build features and configure conversational experiences.
- Test: validate features and interactions in a safe environment before go-live.
- Deploy: move validated work into production through a structured process.
- Observe: monitor how agents and apps perform in the real world. The insights feed back into planning for continuous improvement.
- Governance is the foundational layer under all four stages. It provides guardrails, standards and compliance oversight.

### 3. Build stage: visual (low-code/no-code) tools

- Schema Builder and Object Creator define and streamline data models.
- Salesforce Sandbox is an isolated environment that clones production metadata and data. It is used to test integrations or train users without risking live processes. Data Mask and Seed seed sandboxes with relevant, masked data for compliance.
- Flow Builder automates routine tasks such as follow-up tasks, reminder emails and record updates.
- App Builder creates and customizes apps. Experience Builder builds external sites. Both use drag and drop.
- Model Builder creates no-code predictive models. Prompt Builder augments experiences with targeted AI prompts.
- Agentforce Builder describes and configures agents with AI. It offers pre-built templates and a visual, instruction-based editor that connects agents to Prompts, Flows, Apex and APIs. Teams can also build conversationally.

### 4. Build stage: pro-code tools

- Agentforce Vibes IDE is a browser-based VS Code with the Agentforce Vibes extension, available in virtually every sandbox.
- Agentforce Vibes (enterprise vibe coding) uses a collaborative, AI-powered Dev Agent to turn ideas into code and apps. It is context-aware, automates repetitive tasks and is protected by the Salesforce Trust Layer.
- Lifecycle Center tracks changes in development sandboxes and syncs them to GitHub, giving a shared source of truth.
- Because of the shared source of truth, low-code and pro-code users work together. They can use clicks in the Lifecycle Center UI or the CLI in an IDE, and flows, agent configurations and code all stay in sync.

### 5. Test stage

- Partial or Full Copy Sandboxes with Data Mask & Seed simulate realistic environments while keeping data secure.
- Scale Test simulates peak load on a Full Sandbox to confirm apps and agents handle real-world traffic.
- DevOps Testing runs automated tests, including Apex unit tests and code analysis, to validate functionality and security.
- Agentforce Testing Center validates an AI agent's accuracy against defined test cases.
- Agentforce Vibes can help with test case generation and scenario validation.
- Code Analyzer unifies several industry-leading code scanners with the Graph Engine. It helps write performant, secure code.
- Apex Guru gives AI-driven insights on performance and code efficiency. It reduces technical debt.

### 6. Deploy stage

- Lifecycle Center manages the move of validated changes from testing to production through automated deployments. It tracks changes and reduces manual errors.
- Scale Center gives real-time observability into performance metrics after deployment. It can serve as a unified source of truth for performance talks with stakeholders.
- Salesforce CLI creates and manages orgs, synchronizes source to and from orgs, and creates and installs packages.
- DX Inspector monitors and manages metadata changes in sandboxes, commits them to Lifecycle Center, and lets users create pull requests for review from the org.
- Metadata API moves metadata between orgs during development.

### 7. Observe stage

- Event Monitoring and Field Audit Trail track usage and system activity, and track changes to sensitive data, for security and compliance.
- Agentforce Observability is a central way to monitor, optimize and scale autonomous agents. It drives adoption, gives insights and quantifies ROI.
- Security Center gives a centralized view of security posture across all sandboxes and production orgs. It uses Agentforce to summarize user activity for faster threat investigations. It offers templates to identify high-risk sensitive data. Data Classification is part of Security Center and finds where sensitive information lives.
- Scale Center gives near real-time performance metrics and AI-driven insights for Apex, Reports and Database performance. The Agentforce Scale Agent detects and resolves scale hotspots in production or full-copy sandboxes.

### 8. Governance, AULs and PULs

- Governance brings together people, technology and process across the whole lifecycle so teams can innovate quickly without compromising security or compliance.
- Secure innovation: the Trust Layer secures AI interactions. The Salesforce Guardian suite of security and privacy products helps manage data across the lifecycle. Data 360 and MuleSoft help govern data, metadata and APIs.
- Manage consumption and access: Digital Wallet tracks consumption credits for better budgeting. AULs and PULs give teams access to the solutions built.
- Agentforce User License (AUL) brings Agentforce capabilities to every user, including internal roles such as IT and HR requesters. It is a low-barrier entry point for Agentforce and Data 360 access.
- Platform User Licenses (PULs) let customers build and deploy custom apps and agents across departments, with seat-based or login-based options.
- Together AULs and PULs target non-Salesforce users and occasional Salesforce users, which covers nearly 60% of employees. AUL also sets up future upgrades to higher-tier Platform licenses.
- Plan the license strategy early so developers and users can use the solution as soon as the project is complete.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| ALM (Agent and Application Lifecycle Management) | The process of building and managing changes to agents and apps from design to final release. It is the what. |
| DevOps | Cultural philosophies, practices and tools that shorten the software development lifecycle. It is the how. |
| Lifecycle Center | A tool that tracks changes in development sandboxes, syncs them to GitHub as a shared source of truth, and automates deployment of validated changes to production. |
| Agentforce Vibes | AI-powered enterprise vibe coding with a collaborative Dev Agent that turns ideas into code. It is safeguarded by the Trust Layer. |
| Agentforce Vibes IDE | A browser-based VS Code with the Agentforce Vibes extension, available in virtually every sandbox. |
| Agentforce Builder | A tool to describe and configure agents with AI, using templates or a visual instruction-based editor. |
| Agentforce Testing Center | A tool that validates an AI agent's accuracy against defined test cases. |
| Scale Test | Simulates peak load on a Full Sandbox to validate scalability. |
| Scale Center | Provides near real-time performance metrics and AI-driven insights. It includes the Agentforce Scale Agent to resolve scale hotspots. |
| Code Analyzer | Unifies industry-leading code scanners with the Graph Engine to improve code quality, performance and security. |
| Apex Guru | Gives AI-driven insights on Apex performance and efficiency and reduces technical debt. |
| DX Inspector | Monitors metadata changes in sandboxes, commits them to Lifecycle Center and supports pull requests from the org. |
| Salesforce CLI | A command-line tool to create and manage orgs, sync source and create and install packages. |
| Metadata API | Used to move metadata between orgs during development. |
| Data Mask and Seed | Seeds sandboxes with relevant data that is masked to help meet compliance requirements. |
| Event Monitoring | Monitors system activity and usage of apps and agents for security and compliance. |
| Field Audit Trail | Tracks changes to sensitive data. |
| Agentforce Observability | A central way to monitor, optimize and scale autonomous agents and quantify ROI. |
| Security Center | A centralized view of security posture across sandboxes and production orgs. It includes Data Classification. |
| Digital Wallet | Tracks consumption credits so customers know what is spent and can budget. |
| AUL (Agentforce User License) | A foundational SKU that brings Agentforce access to every user across an organization. |
| PUL (Platform User License) | A license to build and deploy custom apps and agents, with seat-based or login-based options. |
| Salesforce Guardian | A suite of security and privacy products that helps manage data across the development lifecycle. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define ALM (what) versus DevOps (how).
- [ ] List the four stages (Build, Test, Deploy, Observe) and say that Governance underpins them.
- [ ] Name the low-code builders and what each does.
- [ ] Name the pro-code tools: Agentforce Vibes IDE, Agentforce Vibes and Lifecycle Center.
- [ ] Explain how a shared source of truth keeps low-code and pro-code work in sync.
- [ ] Match each Test tool to its purpose: Sandboxes with Data Mask & Seed, Scale Test, DevOps Testing, Testing Center, Code Analyzer, Apex Guru.
- [ ] Match each Deploy tool to its purpose: Lifecycle Center, Scale Center, Salesforce CLI, DX Inspector, Metadata API.
- [ ] Describe the Observe tools: Event Monitoring, Field Audit Trail, Agentforce Observability, Security Center and Scale Center.
- [ ] Explain the governance pillars: Trust Layer, Guardian, Data 360 and MuleSoft, Digital Wallet.
- [ ] Explain AUL versus PUL and why to plan the license strategy early.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which core stage of the Agent and Application Lifecycle Management focuses on analyzing real-world performance to provide data for future planning and continuous improvement?

- [ ] A. Test stage
- [x] **B. Observe stage** ✅
- [ ] C. Build stage
- [ ] D. Deploy stage

**Answer:** B

> [!TIP]
>
> **Why:** The Observe stage monitors how agents and apps perform in the real world. The insights feed back into planning. Test validates before go-live, Build creates features, and Deploy moves work into production.

### Question 2

How do Developer Services support the Application Lifecycle Management process for teams using both low-code and pro-code tools?

- [ ] A. By requiring pro-code developers to manually convert low-code configurations into Apex code before deployment
- [ ] B. By isolating the low-code building environment from the pro-code versioning system to prevent metadata conflicts
- [ ] C. By restricting the use of Agentforce agents to projects developed exclusively with high-code IDEs
- [x] **D. By providing a shared source of truth that keeps all components and configurations in sync across different development styles** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Lifecycle Center and related tools provide a shared source of truth. Flows, agent configurations and code stay in sync whether users work with clicks or the CLI. The other options describe isolation, manual conversion or restrictions that the unit does not describe.

### Question 3

Which of the following are the four core stages of Platform ALM, supported by a Governance layer?

- [x] **A. Build, Test, Deploy, Observe** ✅
- [ ] B. Plan, Build, Release, Retire
- [ ] C. Design, Code, Test, Maintain
- [ ] D. Build, Deploy, License, Audit

**Answer:** A

> [!TIP]
>
> **Why:** The four stages are build, test, deploy and observe. Governance is the foundation beneath them rather than a fifth stage in the sequence.

### Question 4

Which tool simulates peak load on a Full Sandbox to confirm an app can handle real-world traffic?

- [x] **A. Scale Test** ✅
- [ ] B. Code Analyzer
- [ ] C. Metadata API
- [ ] D. Data Classification

**Answer:** A

> [!TIP]
>
> **Why:** Scale Test simulates peak load performance on a Full Sandbox. Code Analyzer scans code, Metadata API moves metadata, and Data Classification finds sensitive data.

### Question 5

Which tools help validate quality in the Test stage? Select all that apply.

- [x] **A. Agentforce Testing Center** ✅
- [x] **B. Code Analyzer** ✅
- [x] **C. Apex Guru** ✅
- [ ] D. Digital Wallet

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Testing Center validates agent accuracy. Code Analyzer and Apex Guru improve code quality and performance. Digital Wallet tracks consumption credits and is a governance tool.

### Question 6

Which tool tracks changes in development sandboxes, syncs them to GitHub, and manages automated deployments of validated changes to production?

- [x] **A. Lifecycle Center** ✅
- [ ] B. Experience Builder
- [ ] C. Field Audit Trail
- [ ] D. Prompt Builder

**Answer:** A

> [!TIP]
>
> **Why:** Lifecycle Center tracks sandbox changes and syncs them to GitHub as a shared source of truth. It also manages automated deployments that reduce manual errors.

### Question 7

A team wants to track changes to sensitive data and monitor system activity after launch for security and compliance. Which services support this?

- [x] **A. Event Monitoring and Field Audit Trail** ✅
- [ ] B. Schema Builder and Flow Builder
- [ ] C. Salesforce CLI and Metadata API
- [ ] D. Model Builder and App Builder

**Answer:** A

> [!TIP]
>
> **Why:** Event Monitoring tracks system activity and usage. Field Audit Trail tracks changes to sensitive data. Both are used in the Observe stage.

### Question 8

What does Digital Wallet help customers do?

- [x] **A. Track consumption credits and budget from real data** ✅
- [ ] B. Classify sensitive data
- [ ] C. Run Apex unit tests
- [ ] D. Build predictive models with no code

**Answer:** A

> [!TIP]
>
> **Why:** Digital Wallet is part of managing consumption. It shows how much is being spent so customers can budget based on real data.

### Question 9

Which statements about AULs and PULs are correct? Select all that apply.

- [x] **A. AULs bring Agentforce capabilities to every user, including roles such as IT and HR requesters** ✅
- [x] **B. PULs offer seat-based or login-based options for building and deploying custom apps and agents** ✅
- [x] **C. Together they target non-Salesforce users and occasional Salesforce users, covering nearly 60% of employees** ✅
- [ ] D. AULs can only be used by developers with pro-code tools

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three statements match the unit. AULs are not limited to developers. They give broad access across the organization.

### Question 10

Which tool is a browser-based version of VS Code with an extension tailored for Salesforce development and available in virtually every sandbox?

- [x] **A. Agentforce Vibes IDE** ✅
- [ ] B. Flow Builder
- [ ] C. Security Center
- [ ] D. Scale Center

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Vibes IDE is the browser-based VS Code with the Agentforce Vibes extension. The other tools are a low-code automation builder and observability or security tools.

### Question 11

Which tool provides a centralized view of security posture across all sandboxes and production orgs and includes Data Classification?

- [x] **A. Security Center** ✅
- [ ] B. DX Inspector
- [ ] C. Agentforce Builder
- [ ] D. Apex Guru

**Answer:** A

> [!TIP]
>
> **Why:** Security Center gives a centralized view of security posture and uses Agentforce to summarize user activity. Data Classification is part of it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | A |
| 5 | A, B, C |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A, B, C |
| 10 | A |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn the Developer Services Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/learn-the-developer-services-architecture)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [⬅️ Previous **1️⃣ Explore the Foundations of Salesforce Platform**](../01-explore-the-foundations-of-salesforce-platform/README.md) · [↪️ Next **3️⃣ Discover the Salesforce Guardian Architecture**](../03-discover-the-salesforce-guardian-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
