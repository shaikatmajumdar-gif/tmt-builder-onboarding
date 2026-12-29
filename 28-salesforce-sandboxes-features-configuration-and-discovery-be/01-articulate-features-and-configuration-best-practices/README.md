# Articulate Features and Configuration Best Practices

> [!NOTE]
>
> Section 1 of 2 · Module [Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices) · original page: [Articulate Features and Configuration Best Practices](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices/articulate-features-and-configuration-best-practices-for-sandbox)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce Sandboxes reduce the risk of change by giving teams secure, isolated copies of a production org. It covers the sandbox types (scratch orgs, Developer, Developer Pro, Partial Copy and Full Copy) and the jobs each one suits. It also covers the Create, Clone and Refresh workflow, built-in productivity features (source tracking, selective access, progress bar, storage upgrades, DX Inspector), why Full Copy Sandboxes matter for final verification, and the products that work with sandboxes: Agentforce Testing Center, Data 360 Sandboxes, Data Mask & Seed, Scale Test and Lifecycle Center. You can use it to describe risk mitigation features, list the features and limits of each sandbox type, and explain environment management best practices.

---
---

[↩️ Back to **Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices**](../README.md) · [↪️ Next **2️⃣ Conduct Technical Discovery**](../02-conduct-technical-discovery/README.md)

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

### 1. Why sandboxes matter (risk mitigation)

- A sandbox is a secure, isolated copy of a production org's metadata and data. It protects the live environment while teams test integrations, configure tools or train users.
- Testing directly in production risks broken business processes, performance degradation and overwritten data.
- Customers may not ask for a sandbox by name, but they do ask for insurance and time to market, and sandboxes provide both.
- Analogy: a sandbox is a dress rehearsal before opening night.

### 2. Sandbox types for building

- Scratch orgs: temporary orgs that are easy to create and deprecate, configured to test features.
- Developer Sandbox: an isolated developer environment for testing metadata changes. It has no production data, so you can populate it with Data Mask, Data Seed or synthetic data to stay compliant.
- Developer Pro Sandbox: larger storage limits for development and QA. Use it for integration testing or larger data sets while refining production metadata.

### 3. Sandbox types for testing

- Partial Copy Sandbox: a copy of production metadata plus a sample of production data, as defined by a sandbox template. Use it for QA tasks such as UAT, integration testing and training.
- Full Copy Sandbox: a replica of production, including all data (object records, attachments) and metadata. Only Full Copy supports performance testing, load testing and staging.
- Because Full Copy uses actual data, it is the best place to safely train, test and refine AI prompts and models before they go live.

### 4. Jobs to be done by sandbox type

- Scratch orgs, Developer and Developer Pro: write code, build software, test units, conduct QA. Developer Pro also adds integration testing.
- Partial Copy: build software, test units, QA, integration testing, test batch data, training, UAT.
- Full Copy: integration testing, test batch data, training, UAT, test performance and load capacity, stage pre-release software.

### 5. Sandbox templates

- Templates give precise control over which objects and data are copied.
- They are used with Partial Copy or Full Copy Sandboxes.
- They help customers stay within storage limits and ensure teams work only with relevant data.

### 6. Create, Clone and Refresh

- Create: Salesforce copies metadata from production to the sandbox, and the data copied depends on the sandbox type. Use it for a brand-new project, training, or a clean slate for a new developer. On Hyperforce, Quick Create builds sandboxes up to three times faster than standard builds, from a point-in-time snapshot of production.
- Clone: creates a copy of an existing sandbox, including its unique data and metadata, instead of pulling from production. Configure one gold standard environment and replicate it so developers can work in parallel without overwriting each other. Quick Clone works for all sandbox types and is up to three times faster on Hyperforce. It is useful for replicating bugs, creating template sandboxes, and providing staging, UAT and training environments.
- Refresh: updates a sandbox's metadata and data (depending on type) from the source org. For cloned sandboxes or those using a template, refresh updates data and metadata. The org ID of the sandbox changes every time it is refreshed. Use it to match the latest production configuration and data.

### 7. Built-in sandbox features

- Source tracking: for Developer and Developer Pro Sandboxes, Salesforce DX tooling automatically tracks metadata changes, so no manual tracking is needed and conflicts are resolved early.
- Selective sandbox access: use Public Groups to limit access to only the users who need it, instead of giving everyone access and fixing email addresses later.
- Monitor progress: a progress bar in Setup shows where a sandbox is in the creation or refresh queue.
- Storage upgrades: Developer and Developer Pro data storage can be upgraded to test larger data sets.
- DX Inspector: a change management tool that replaces the top bar in sandboxes and shows the current sandbox name. It gives quick access to metadata change tracking and to committing changes to Lifecycle Center. It also supports org-to-org metadata deployment (Beta) and configuration data deployment (Dev Preview). Its Changes tab gives a unified view of all modifications in the sandbox.

### 8. Ideal environment management path

- Code in Developer or Developer Pro sandboxes.
- Move to Partial Copy or Full Copy for dedicated QA.
- Before go-live, use a Full Copy Sandbox for UAT and load testing, with tools like Scale Test and Data Mask & Seed to ensure performance and privacy.
- This structured path applies to work from Salesforce releases to Agentforce.

### 9. Verifying success with Full Sandboxes

- A Full Sandbox is a complete mirror of production, with all metadata and object records.
- It is essential for training AI agents and testing complex integrations, where missing data relationships can cause errors.
- It is used for UAT, performance checks and staging final releases, and it eliminates risks like data corruption.

### 10. Agentforce Testing Center and Data 360 Sandboxes

- Agentforce Testing Center: generate custom test scenarios and use expert evaluation tools to assess response accuracy, conversation quality, topic recognition, action execution and knowledge retrieval.
- Data 360 Sandboxes: build, test and deploy Data 360 configurations (data streams, models, calculated insights) securely before go-live.
- A dedicated Data 360 sandbox helps with multiple development streams (a dedicated team and skill set), parallel Salesforce projects (other implementations don't impact Data 360), and complex configurations (activations, predictive AI, trust layer grounding).

### 11. Data Mask & Seed, Scale Test and Lifecycle Center

- Data Mask & Seed: automates sandbox seeding with real or synthetic data. It simplifies GDPR and HIPAA compliance by masking sensitive info while retaining underlying values.
- Scale Test: in a Full Sandbox, tests at production throughput and analyzes performance degradation. It can handle up to 4x more requests per second than a standard sandbox.
- Lifecycle Center: a low-code interface for change and release management. Sandboxes connect to it via DX Inspector, which tracks changes so users can commit metadata and create review requests. It links to work items, supports version control and source control branches, and moves changes through development, review and test environments.
- Customers can also move specific metadata (Beta) and configuration data (Dev Preview) from one org to a target org in one step.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Sandbox | A secure, isolated copy of a production org used to develop, test and train without risking live data or processes. |
| Scratch org | A temporary org that is easy to create and deprecate, used to configure and test features. |
| Developer Sandbox | An isolated environment for building and testing metadata changes, with no production data. |
| Developer Pro Sandbox | A Developer-style sandbox with larger storage, suited to development, QA and integration testing. |
| Partial Copy Sandbox | A sandbox with production metadata and a sample of data defined by a sandbox template. |
| Full Copy Sandbox | A complete replica of production, including all data and metadata. It is the only type supporting performance testing, load testing and staging. |
| Sandbox template | A definition used with Partial Copy or Full Copy Sandboxes to choose which objects and data to copy. |
| Create | Copies production metadata into a new sandbox. The data copied depends on the sandbox type. |
| Clone | Copies an existing sandbox with its data and metadata rather than pulling from production. |
| Refresh | Updates a sandbox from its source org. The sandbox's org ID changes with each refresh. |
| Quick Create / Quick Clone | Hyperforce features that build or clone sandboxes up to three times faster than standard builds. |
| Source tracking | Automatic metadata change tracking via Salesforce DX tooling in Developer and Developer Pro Sandboxes. |
| DX Inspector | A change management tool in sandboxes for tracking changes, committing to Lifecycle Center and deploying metadata or configuration data. |
| Lifecycle Center | A low-code interface for change and release management that integrates with version control. |
| Data Mask & Seed | A tool that masks sensitive data and seeds sandboxes with real or synthetic data for privacy-compliant testing. |
| Scale Test | A tool for testing at production throughput in a Full Sandbox. |
| Agentforce Testing Center | A tool for generating test scenarios and evaluating AI agent behavior. |
| Data 360 Sandbox | A sandbox for building, testing and deploying Data 360 configurations before go-live. |
| ALM | Agent and Application Lifecycle Management: the strategy of providing the right environment for each task. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the risks of testing in production and how sandboxes mitigate them.
- [ ] I can list the five environments (scratch org, Developer, Developer Pro, Partial Copy, Full Copy) and their jobs to be done.
- [ ] I know that only Full Copy supports performance testing, load testing and staging.
- [ ] I can distinguish Create, Clone and Refresh and say when to use each.
- [ ] I remember that a refresh changes the sandbox org ID.
- [ ] I can describe Quick Create and Quick Clone on Hyperforce (up to 3x faster).
- [ ] I can explain source tracking, Public Groups access, the progress bar, storage upgrades and DX Inspector.
- [ ] I can describe the ideal path: Developer or Developer Pro, then Partial Copy or Full Copy QA, then Full Copy UAT and load testing.
- [ ] I can describe Agentforce Testing Center, Data 360 Sandboxes, Data Mask & Seed, Scale Test and Lifecycle Center.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which sandbox is specifically required when a team needs to perform performance testing and load testing in an environment that’s a complete replica of production?

- [ ] A. Developer Pro
- [ ] B. Partial Copy
- [x] **C. Full Copy** ✅
- [ ] D. Developer

**Answer:** C

> [!TIP]
>
> **Why:** Only Full Copy Sandboxes support performance testing, load testing and staging, because they replicate production including all data and metadata. Developer Pro and Developer have no production data. Partial Copy has only a sample of data.

### Question 2

What’s the primary benefit of using the clone action when managing sandbox environments instead of the create action?

- [ ] A. It updates an existing sandbox with the most recent metadata from the production organization.
- [x] **B. It allows a team to replicate a "gold standard" configuration for multiple users to work in parallel.** ✅
- [ ] C. It provides a clean slate for new developers by pulling only metadata directly from production.
- [ ] D. It automatically tracks metadata changes using Salesforce DX tooling to resolve early conflicts.

**Answer:** B

> [!TIP]
>
> **Why:** Cloning copies an existing sandbox, with its data and metadata, so one gold standard environment can be replicated for parallel work. The first option describes refresh, the third describes create, and the fourth describes source tracking.

### Question 3

What happens to a sandbox's org ID when it is refreshed?

- [ ] A. It stays the same
- [x] **B. It changes each time it is refreshed** ✅
- [ ] C. It is copied from production
- [ ] D. It is only changed for Full Copy sandboxes

**Answer:** B

> [!TIP]
>
> **Why:** The org ID of the sandbox changes each time it's refreshed.

### Question 4

Which sandbox types can use sandbox templates to choose which objects and data to copy?

- [ ] A. Developer and Developer Pro
- [ ] B. Scratch orgs and Developer
- [x] **C. Partial Copy and Full Copy** ✅
- [ ] D. Only Developer Pro

**Answer:** C

> [!TIP]
>
> **Why:** Templates are used with Partial Copy or Full Copy Sandboxes to control the data copied and stay within storage limits.

### Question 5

Which are benefits of Quick Create and Quick Clone on Hyperforce? (Select all that apply.)

- [x] **A. Builds up to three times faster than standard builds** ✅
- [x] **B. Quick Create can build from a point-in-time snapshot of production** ✅
- [x] **C. Quick Clone works for all sandbox types** ✅
- [ ] D. They remove the need for any sandbox storage

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Quick Create and Quick Clone are up to three times faster on Hyperforce. Quick Create uses a point-in-time snapshot, and Quick Clone works for all sandbox types. Neither removes storage limits.

### Question 6

Which tool gives a unified Changes tab, replaces the top bar in sandboxes, and connects to Lifecycle Center?

- [ ] A. Scale Test
- [x] **B. DX Inspector** ✅
- [ ] C. Data Mask & Seed
- [ ] D. Agentforce Testing Center

**Answer:** B

> [!TIP]
>
> **Why:** DX Inspector tracks changes in the sandbox, shows the sandbox name, and lets users commit changes and create review requests in Lifecycle Center.

### Question 7

A customer needs to test at production throughput and handle up to 4x more requests per second than a standard sandbox. What should they use?

- [x] **A. Scale Test in a Full Sandbox** ✅
- [ ] B. Source tracking in a Developer Sandbox
- [ ] C. Sandbox templates in a Partial Copy Sandbox
- [ ] D. Public Groups

**Answer:** A

> [!TIP]
>
> **Why:** Scale Test in a Full Sandbox analyzes performance degradation and handles up to 4x more requests per second than a standard sandbox.

### Question 8

Which tool helps with GDPR and HIPAA compliance by masking sensitive information while retaining underlying values, and can seed sandboxes with synthetic data?

- [ ] A. Lifecycle Center
- [x] **B. Data Mask & Seed** ✅
- [ ] C. DX Inspector
- [ ] D. Scale Test

**Answer:** B

> [!TIP]
>
> **Why:** Data Mask & Seed masks sensitive data and automates seeding with real or synthetic data.

### Question 9

How can you limit sandbox access to only the users who need it without manually fixing email addresses afterward?

- [x] **A. Use Public Groups** ✅
- [ ] B. Use a Full Copy Sandbox
- [ ] C. Use Quick Clone
- [ ] D. Use the Setup progress bar

**Answer:** A

> [!TIP]
>
> **Why:** Selective sandbox access uses Public Groups to restrict access to the needed users.

### Question 10

Which are valid reasons to invest in a dedicated Data 360 sandbox? (Select all that apply.)

- [x] **A. Multiple development streams with a dedicated team** ✅
- [x] **B. Parallel Salesforce projects that shouldn't impact Data 360 work** ✅
- [x] **C. Testing complex activations, predictive AI and trust layer grounding** ✅
- [ ] D. Avoiding the need for any production org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** These are the three scenarios the unit lists. A sandbox never replaces production.

### Question 11

Which sandbox is the best place to safely train, test and refine AI prompts and models with actual data before going live?

- [ ] A. Scratch org
- [ ] B. Developer Sandbox
- [x] **C. Full Copy Sandbox** ✅
- [ ] D. Developer Pro Sandbox

**Answer:** C

> [!TIP]
>
> **Why:** Full Copy Sandboxes use actual production data and relationships, so they suit AI training and testing. Developer-type environments don't include production data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A, B, C |
| 11 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Articulate Features and Configuration Best Practices](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices/articulate-features-and-configuration-best-practices-for-sandbox)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices**](../README.md) · [↪️ Next **2️⃣ Conduct Technical Discovery**](../02-conduct-technical-discovery/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
