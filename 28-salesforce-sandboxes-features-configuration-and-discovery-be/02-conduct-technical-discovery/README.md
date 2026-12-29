# Conduct Technical Discovery

> [!NOTE]
>
> Section 2 of 2 · Module [Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices) · original page: [Conduct Technical Discovery](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices/conduct-technical-discovery-for-salesforce-sandbox)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to run technical discovery for Salesforce Sandbox. You learn who the key customer personas are (CIO, IT and developer leaders, admin leaders) and what motivates each one. You then work through eight sandbox use cases: Agentforce and AI, Data 360, Industry apps, Revenue Cloud and Field Service Cloud, new features and upgrades, M&A and divestitures, integrations and automations, and security and compliance. For each use case you get the discovery questions to ask and the answers to common objections. The central message is that the right sandbox is not an added cost. It is an insurance policy for innovation. The unit ends with two deal-win stories: an accounts payable software company that merged orgs with a Full Copy Sandbox, and Salesforce's own Agentforce build.

---
---

[↩️ Back to **Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Configuration Best Practices**](../01-articulate-features-and-configuration-best-practices/README.md)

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

### 1. Know your sandbox customer (personas)

- Good sandbox fits are organizations where innovation and stability are business imperatives, not nice-to-haves.
- CIO: sees a sandbox as a safeguard. It prevents IT downtime and protects against data loss from building and testing directly in live production. It is a technical way to mitigate major business risk.
- IT leaders and managers: they execute the organization's AI vision. They need secure environments to build and test AI, automations and integrations before they touch live customer data.
- Developer leaders: they rely on sandboxes to code and test new features. Offer Developer Pro or Full Copy Sandboxes to boost productivity and agility and reduce version control errors.
- Admin leader: uses sandboxes as staging environments for everything from new page layouts to Agentforce updates, so work is polished before it goes live.
- Focusing on these personas helps customers build with confidence and maximize ROI through faster, lower-risk innovation.

### 2. Agentforce and AI app testing

- AI is not set-it-and-forget-it. Agentforce interacts with CRM data and automated actions, so testing in production is very risky.
- In a sandbox, teams can build actions against CRM and Data 360 data, test utterances in a safe UAT environment with Agentforce Testing Center, monitor user behavior, simulate threats to test security guardrails, and run scale tests.
- Discovery questions cover iterative development and continuous improvement (need isolated workspaces), safe AI training (UAT with masked data), handling sensitive data in AI testing (Data Mask & Seed plus Full Copy), and validating consistency and accuracy across data sets (high-volume realistic data to prevent hallucinations).
- Objection: AI is too complex to test with regular updates. Response: a dedicated sandbox isolates AI testing from production so you can monitor usage and spot patterns without risking user experience.
- Objection: how do we get accurate AI without real data? Response: use a Full Copy Sandbox for relevant data, add Data Mask & Seed to protect sensitive information, and audit AI prompts and responses in Data 360.

### 3. Data 360 testing and customization

- Data 360 aggregates large amounts of data to power insights and automation, so it must be tested against existing Salesforce data and workflows.
- A dedicated sandbox verifies data isolation, enables parallel development streams, and gives a safe space to test configurations such as dynamic grounding and the Trust Layer.
- Discovery: how do you plan to navigate your Data 360 implementation? (strategy, and whether specialized Data 360 sandbox credits are needed for its ingestion and processing). Will this need multiple development streams? (multiple environments avoid versioning conflicts between teams such as data architects and admins).
- Objection: build it in production, since it is only data mapping. Response: a sandbox isolates the build so new data mappings do not disrupt live workflows.
- Objection: how do we test without exposing the whole customer database? Response: use Data 360 Sandbox credits to spin up Partial Copy Sandboxes for initial testing and Full Copy Sandboxes for complete metadata testing, with Data Mask & Seed for privacy.

### 4. Industry app configuration

- Industry Cloud solutions, whether managed packages or built on Core, bring pre-built data models, processes and custom UI components. Many customers upgrade existing orgs, so integrating existing data is complex.
- A sandbox helps resolve version conflicts with Sales Cloud or Service Cloud, refine data migration, and build reusable components. It also confirms that a managed package's namespace boundaries respect the org's custom triggers and workflows. It provides a fail-safe backup of org configurations that helps resolve production issues.
- Discovery: are you using other installed packages? (compatibility of package namespaces and code with custom fields, triggers and workflows). What customizations do you plan? (isolated environments for data models and migration without disrupting parallel streams).
- Objection: why not test the managed package in a smaller Developer Sandbox? Response: industry apps are complex and run alongside other projects. A dedicated sandbox isolates package testing so other work does not cause versioning conflicts.
- Objection: strict data privacy rules. Response: for regulations such as HIPAA or SOX, use a Full Copy Sandbox for accurate performance testing and Data Mask & Seed to protect sensitive information.

### 5. Revenue Cloud and Field Service Cloud

- These are complex, multi-month implementations touching many objects, workflows and automations. They are primarily data-driven rather than metadata-driven. For example, CPQ and Revenue Cloud pricing rules are dictated by static data.
- Deployments need consistent fine-tuning in the first year, so a dedicated environment is essential. Testing against a full data set validates complex rules and dispatch schedules.
- Discovery: which environment will you dedicate to the implementation? (long-term iteration and stability). Will you put other projects on hold? (project velocity, so long-term testing runs in parallel without stalling other initiatives).
- Objection: a dedicated sandbox adds time and complexity. Response: it speeds up release cycles by isolating testing, keeps you audit-ready, prepares you for automatic upgrades, and lets you improve processes without stalling other projects.
- Objection: why Full Copy rather than Developer Pro? Response: CPQ, Revenue Cloud and Field Service Cloud use data, not just code, to run their rules. Full Copy is the only environment that mirrors that data. Data Mask & Seed keeps sensitive data private while third-party SI partners help deliver.

### 6. New features and upgrades

- A dedicated sandbox gives early access to release features before production, such as the transition from a managed package like CPQ to Core solutions like Revenue Cloud.
- It is used to find regression issues, run thorough UAT, write documentation, and train employees early, which builds confidence and reduces resistance to change.
- Discovery: how long does it take to release a feature or upgrade? (exposes pipeline inefficiency, since documentation and testing can run in parallel with development). How do you ensure features are tested, users trained and adoption smooth? (realistic training environments).
- Objection: we already have a development sandbox. Response: a dedicated release sandbox is a clean room, not interrupted by other projects or code changes, so regression issues are spotted before production.
- Objection: why Full Copy just for training and upgrades? Response: it mirrors completed production data, so teams see how their real data behaves with new features, which is best for UAT and training.
- Note: Data Mask & Seed is a standard security recommendation, but it is less relevant when the sandbox users are the same production users who already have access to that data.

### 7. Mergers, acquisitions and divestitures

- M&A projects often unify disparate orgs, such as a legacy Sales Cloud org with a newer Health Cloud org. They involve high-stakes data migrations.
- A dedicated sandbox simulates migrating data from multiple companies, tests the effect on existing schema, makes sure no data is overwritten or lost, lets multiple teams work concurrently, tests performance, and trains users without bloating or breaking the live org.
- Discovery: what major risks do you want to mitigate? (data loss, overwritten automations, downtime). How will you ensure the final system meets the new organizational structure's needs? (UAT and feedback loops before go-live).
- Objection: share a sandbox with other dev teams. Response: M&A needs a dedicated team with different skills, and heavy migration testing should not interfere with other projects or halt the main pipeline.
- Objection: how do we keep sensitive financial and customer data safe? Response: Full Copy is the only environment with the complete data set and metadata, and Data Mask & Seed keeps sensitive data secure and compliant.

### 8. Integrations and automations

- Salesforce Flow and enterprise integrations such as MuleSoft have trickle-down effects on schema, objects and processes.
- A sandbox lets you build and test flows incrementally (agile), with robust error handling. For MuleSoft it shows how integrations scale with data volume and user load, and it lets you resolve conflicts with existing customizations before production.
- Discovery: what integrations or automations do you plan? (complexity, intersecting flows, MuleSoft activations). How many developers and admins will work on it? (lifecycle management, multiple sandboxes, version control, rollback without affecting teammates).
- Objection: MuleSoft is external, so why a Salesforce sandbox? Response: how it interacts with Salesforce triggers and workflows is complex, and the integration team needs a safe space to resolve conflicts and test high data volumes.
- Objection: can we use Partial Copy? Response: for a multi-month MuleSoft project, Partial Copy may not give enough data to validate QA and could delay go-live. Full Copy plus Data Mask & Seed protects items such as credit card numbers while third-party SI partners build.

### 9. Security and compliance

- Sandboxes let developers and third-party partners build and test in isolation instead of production, where accidental changes could be catastrophic.
- Separating development, testing and operational environments helps validate systems against standards such as ISO and regulations such as the EU AI Act. It also supports secure transfer of only relevant data during M&A and compliance with GDPR, CCPA and mandates such as CMMC.
- Discovery: which regulations matter most (GDPR, HIPAA, FINRA)? How do you test updates for compliance (sandbox as a safe zone)? How do you handle sensitive data in testing (anonymization with Data Mask & Seed)? Do you need detailed logs for audits (SOX and ISO change tracking and documentation)?
- Objection: why a dedicated security sandbox instead of existing dev environments? Response: security testing needs a clean room so sensitive data does not leak, with strict access controls and audit trails.
- Objection: cost of extra security layers. Response: a data breach or failed audit costs far more. Partial and Full Copy Sandboxes support the change tracking needed for SOX and ISO. Data Mask & Seed anonymizes data for HIPAA and PCI DSS. Shield and Privacy Center add further control.

### 10. Matching sandbox type to need

- Ask what projects are planned around the org to determine the scale and duration of the environment. A major multi-month integration needs the stability of a Full Copy Sandbox. A quick UI tweak needs only a Developer Sandbox.
- Follow up on business impact. Mission-critical data or high-revenue processes justify higher-tier sandboxes, which give rigorous testing and performance mirroring.
- Discovery often surfaces concerns about budget, complexity or perceived necessity. Pivot from discovery to advocacy by linking sandbox products to business goals.

### 11. Deal wins

- Accounts payable automation software company: after a late-2025 private equity acquisition it needed to consolidate Salesforce orgs but had too few sandboxes and no environment parity. Partial Copy data subsets could not handle mapping of relationships and unique IDs across orgs.
- Journey: a June 2025 ALM and DevOps optimization workshop led by a technical architect, plus the DevOps partner Gearset stressing environment parity. They timed the purchase with the November renewal, locking in preferred pricing and capping the annual license uplift at 2%.
- Solution: a Full Copy Sandbox, a 1:1 production replica used as a dress rehearsal to catch metadata conflicts and deployment errors.
- Salesforce on Salesforce (Customer Zero): the IT team, led by Harini Woopalanchi, director of IT for product management, built Agentforce in Full Copy Sandboxes with an exact production replica, including the full knowledge base and millions of records. They used Agentforce Testing Center for negative testing (bad data) and stress tests.
- Results: Agentforce handles over 2 million conversations on help.salesforce.com, nurtures more than 10,000 leads per week, and resolves 75% of queries without human intervention.
- The customer deal-win story is internal only. Use the Platform Customer Stories deck for externally approved stories.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Full Copy Sandbox | A sandbox that mirrors production data and metadata. It is recommended for performance testing, UAT, M&A, Revenue Cloud, Field Service Cloud, MuleSoft and AI testing. |
| Developer Sandbox | A smaller sandbox suited to quick, small work such as a UI tweak. |
| Data Mask & Seed | A tool that anonymizes sensitive data in a sandbox so realistic testing does not expose private information to developers or third-party integrators. |
| Agentforce Testing Center | A tool used in a sandbox to test AI agent utterances and responses, including negative and stress testing. |
| Data 360 Sandbox credits | Specialized sandbox credits used to spin up Partial Copy and Full Copy Sandboxes for Data 360's data ingestion and processing needs. |
| UAT | User acceptance testing, done in a safe environment to validate features and gather user feedback before go-live. |
| Environment parity | Having non-production environments that match production, so deployments behave the same way when they reach production. |
| Clean room | An isolated dedicated sandbox that other projects or code changes cannot interfere with. |
| Data-driven vs metadata-driven | CPQ, Revenue Cloud and Field Service Cloud run their rules on data, such as pricing rules. This is why they need a sandbox with a full copy of the data. |
| Customer Zero | Salesforce using its own technology to run its business, for example building Agentforce in Full Copy Sandboxes. |
| Shield and Privacy Center | Add-ons that give the highest level of security and privacy control for sandbox and compliance needs. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the CIO, IT and developer leader, and admin leader personas and what drives each.
- [ ] I can list the eight sandbox use cases.
- [ ] I can ask at least two discovery questions for each use case and explain what each one uncovers.
- [ ] I can explain why Revenue Cloud, CPQ and Field Service Cloud need Full Copy (data-driven rather than metadata-driven).
- [ ] I know when to recommend Data Mask & Seed, and when it is less relevant.
- [ ] I can respond to the Partial Copy, Developer Sandbox and shared-sandbox objections.
- [ ] I can match a project's scale and duration to a sandbox type (Developer for a UI tweak, Full Copy for a multi-month integration).
- [ ] I can summarize both deal-win stories and their results.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which business persona is primarily motivated to use a sandbox as a safeguard against IT downtime and to protect against data loss while testing new features?

- [ ] A. Head of data analytics
- [ ] B. Admin leader
- [ ] C. Developer leader
- [x] **D. Chief information officer** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The CIO sees a sandbox as a critical safeguard against IT downtime and data loss from building and testing in live production. Admin leaders use sandboxes as staging for layouts and Agentforce updates. Developer leaders use them to code and test features and reduce version control errors. Head of data analytics is not a persona named in this unit.

### Question 2

Why is a dedicated sandbox recommended when a customer is implementing complex Industry Cloud solutions or managed packages?

- [x] **A. It prevents versioning conflicts by isolating the package testing from other active development projects.** ✅
- [ ] B. It allows for the automatic migration of industry-specific data models directly into the production environment.
- [ ] C. It provides a fail-safe backup that automatically restores production configurations if an installation fails.
- [ ] D. It functions as the only environment type that allows custom triggers to interact with the managed package namespace.

**Answer:** A

> [!TIP]
>
> **Why:** Industry apps often run alongside other projects, so a dedicated sandbox isolates package testing and avoids versioning conflicts. The other options claim automatic migration, automatic restore, or exclusive trigger interaction, and the source says none of these. The sandbox offers a backup of configurations to help resolve issues, but it does not restore production automatically.

### Question 3

A customer says their CPQ rules can just be tested in a Developer Pro Sandbox. What is the best reason to recommend a Full Copy Sandbox?

- [x] **A. CPQ, Revenue Cloud and Field Service Cloud use data, not just code, to run rules, and only Full Copy mirrors that data.** ✅
- [ ] B. Developer Pro Sandboxes cannot contain metadata.
- [ ] C. Full Copy Sandboxes are the only ones that can be refreshed.
- [ ] D. CPQ cannot be installed in any other sandbox type.

**Answer:** A

> [!TIP]
>
> **Why:** These solutions are data-driven. Pricing rules are dictated by static data, so testing accurately needs a full data set, which Full Copy mirrors. The other options are not claims made in the source.

### Question 4

Which discovery question best uncovers the need for Data Mask & Seed together with Full Copy Sandboxes in an AI project?

- [x] **A. How do you handle sensitive data during AI testing?** ✅
- [ ] B. How long does it take to release a new feature?
- [ ] C. How many developers will work on the project?
- [ ] D. Are you currently using any other installed packages?

**Answer:** A

> [!TIP]
>
> **Why:** Asking about sensitive data in AI testing identifies the need to simulate real-world scenarios while protecting customer data. The other questions target upgrade pipeline efficiency, team lifecycle management, and package compatibility.

### Question 5

A customer asks why they need another sandbox for release features when they already have a development sandbox. What is the recommended response theme?

- [x] **A. A dedicated release sandbox is a clean room that other projects and code changes do not interrupt, so regression issues surface before production.** ✅
- [ ] B. Development sandboxes cannot receive release features.
- [ ] C. Release sandboxes are cheaper than development sandboxes.
- [ ] D. Development sandboxes automatically delete data.

**Answer:** A

> [!TIP]
>
> **Why:** The recommended pitch is isolation: a clean room that spots regression issues before the upgrade reaches production. The other options are invented claims.

### Question 6

Which are valid reasons given for using a dedicated sandbox for M&A or divestiture projects? Select all that apply.

- [x] **A. Simulate migrating data from multiple companies and test effects on existing schema** ✅
- [x] **B. Make sure no data is overwritten or lost** ✅
- [x] **C. Let heavy migration testing run without halting other development projects** ✅
- [ ] D. Remove the need for UAT before go-live

**Answer:** A, B, C

> [!TIP]
>
> **Why:** A dedicated sandbox supports migration simulation, protects data, and isolates the work from other teams. UAT is still needed. The discovery question about the final system explicitly points to UAT and feedback loops.

### Question 7

When is Data Mask & Seed less relevant, according to the unit?

- [x] **A. When the sandbox users are the same production users who already have access to that data** ✅
- [ ] B. When the customer uses Agentforce
- [ ] C. When the project involves HIPAA data
- [ ] D. When the customer uses a Full Copy Sandbox

**Answer:** A

> [!TIP]
>
> **Why:** The note in the new features and upgrades section says Data Mask & Seed matters less when sandbox users already have production access to the data. In the other scenarios it is recommended.

### Question 8

A customer proposes a Partial Copy Sandbox for a multi-month MuleSoft project. What risk should you highlight?

- [x] **A. It may not provide enough data to validate QA, which could delay go-live.** ✅
- [ ] B. Partial Copy cannot connect to external systems.
- [ ] C. Partial Copy sandboxes are not allowed to hold Flows.
- [ ] D. Partial Copy automatically masks all data.

**Answer:** A

> [!TIP]
>
> **Why:** The recommended response is that Partial Copy may not give enough data to validate QA and may delay go-live. A Full Copy Sandbox with Data Mask & Seed ensures a successful implementation. The other options are not in the source.

### Question 9

In the Salesforce on Salesforce story, what did the team use to build and test Agentforce?

- [x] **A. Full Copy Sandboxes with Agentforce Testing Center, including negative and stress testing** ✅
- [ ] B. Developer Sandboxes only
- [ ] C. Direct testing in production with limited users
- [ ] D. Partial Copy Sandboxes with no historical data

**Answer:** A

> [!TIP]
>
> **Why:** Developer and partial sandboxes would not suffice. The team needed an exact production replica with its knowledge base and millions of records, and used Testing Center for negative testing and stress tests.

### Question 10

Which tools does the unit suggest adding to meet HIPAA and PCI DSS standards and give the ultimate level of security and privacy? Select all that apply.

- [x] **A. Data Mask & Seed** ✅
- [x] **B. Shield** ✅
- [x] **C. Privacy Center** ✅
- [ ] D. Developer Sandbox only

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Data Mask & Seed anonymizes data for HIPAA and PCI DSS. Shield and Privacy Center add further control and privacy. A Developer Sandbox alone does not provide this.

### Question 11

In the accounts payable software company's deal win, why was a Partial Copy Sandbox insufficient?

- [x] **A. It could not support mapping intricate relationships and unique IDs across multiple orgs, because it holds only limited data subsets.** ✅
- [ ] B. It had no metadata.
- [ ] C. It could not be refreshed during renewal.
- [ ] D. It was too expensive.

**Answer:** A

> [!TIP]
>
> **Why:** Partial Copy data subsets made it impossible to map relationships and unique IDs across orgs. The company chose a Full Copy Sandbox as a 1:1 replica and dress rehearsal for the merge.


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
| 6 | A, B, C |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, C |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Conduct Technical Discovery](https://trailhead.salesforce.com/content/employee/modules/sandbox-features-configuration-and-discovery-best-practices/conduct-technical-discovery-for-salesforce-sandbox)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Sandboxes: Features, Configuration, and Discovery Best Practices**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Configuration Best Practices**](../01-articulate-features-and-configuration-best-practices/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
