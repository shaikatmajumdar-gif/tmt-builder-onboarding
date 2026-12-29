# Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling

> [!NOTE]
>
> Study guide for the Trailhead module [Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling) · 4 sections · 43 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣5️⃣ Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../45-data-360-advanced-analytics-ai-modeling-and-unstructured-dat/README.md) · [↪️ Next **4️⃣7️⃣ Data Graphs in Data 360**](../47-data-graphs-in-data-360/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Enrich CRM with Unified Data](01-enrich-crm-with-unified-data/README.md) · 13 questions
   - This unit covers how to operationalize unified Data 360 data inside Sales Cloud and Service Cloud (CRM). You learn the enrichment types (Copy Field, Related List, Direct-DMO Related List), supported objects and data types, how copy field execution and security work, matching options, architectural and security constraints (limits, overwrite risk, merge issues, currency and Person Account restrictions), and how to embed data on Lightning pages using the Dynamic Related List - Single component and the native Data 360 Profile Related Records, Profile Insights and Profile Engagements components. Note: Data Cloud was rebranded to Data 360 on October 14, 2025, but the UI still shows Data Cloud labels such as Data Cloud Copy Field and Data Cloud Related List.
2. [2️⃣ Automate Workflows with Flow Builder](02-automate-workflows-with-flow-builder/README.md) · 10 questions
   - This unit shows how to close the insight-to-action loop by combining Data 360 with Flow Builder. You learn how to configure Data Action Targets and Data Actions, build Data Cloud-Triggered Flows that react to platform events from streaming or real-time insights, and build Activation-Triggered Flows that send an activated segment to a custom external API-based destination. It also covers the limits and multi-org access rules you need to remember: 100 Data Action Targets, 200 Data Actions, 10 filter rules per data action, 10 real-time data actions per data graph, and related attributes only two levels deep.
3. [3️⃣ Troubleshoot Common Implementation Issues](03-troubleshoot-common-implementation-issues/README.md) · 11 questions
   - This unit covers how to troubleshoot Data 360 pipelines end to end: ingestion errors and connector limits, zero-copy federation timeouts, silent failures in streaming data transforms, identity resolution ruleset limits and conflicts, sandbox connection and Journey Builder activation context errors, and credit consumption monitoring with Digital Wallet. The aim is to know which limit or behavior causes each symptom and which fix applies. The unit takes about 10 minutes.
4. [4️⃣ Validate Your Expertise](04-validate-your-expertise/README.md) · 9 questions
   - This unit is the capstone check of the Data 360 learning journey on multi-cloud activation, troubleshooting and storytelling. It tests whether you can sell the vision: translate complex architectures such as zero-copy federation and real-time data graphs into clear business outcomes for executives. You practise this with the Data 360 Objection Handling Skill in Slackbot, which plays a customer role you choose, pushes back like a skeptical executive and gives feedback on Accuracy, Conciseness and Role Appropriateness. The unit also explains how to add the skill, start and stop sessions, and use it as a learning companion. It closes by noting that you must still be comfortable building in Data 360 through the hands-on workshops and challenges.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Enrich CRM with Unified Data

- [ ] Name the three enrichment types and what each does
- [ ] List target objects for Related Lists vs Copy Fields
- [ ] Recall data type mappings (Number to Double, Date to DateOnly; Array of Floats not allowed in related lists)
- [ ] Explain 'runs via integration' (who) vs 'executes in system mode' (how)
- [ ] Describe the three copy field matching options
- [ ] Explain Controlled by Parent access
- [ ] State key limits: 10 million data graph profiles, 7 day default, 24 hour full sync, 60 to 100 million records, one Data Action and one Data Target per enrichment
- [ ] Explain why to map Copy Field to a new custom field
- [ ] Know merge, currency, Person Account, and Case restrictions
- [ ] Know Dynamic Related List - Single and its filtering use
- [ ] Distinguish Profile Related Records (Contact only, 10 fields), Profile Insights (single dimension), and Profile Engagements (up to five DMOs, 7/30/90 days)

### Automate Workflows with Flow Builder

- [ ] Explain the insight-to-action loop and the two automation patterns.
- [ ] List the three Data Action Target types and what each routes to.
- [ ] Recall the limits: 100 targets, 200 data actions, 10 filter rules per action, 10 real-time data actions per graph.
- [ ] Describe the four steps of building a Data Cloud-Triggered Flow.
- [ ] Name the events: `DataObjectDataChgEvent` and Custom Real-Time Data Graph Event.
- [ ] Explain when to use an Activation-Triggered Flow and why it needs Data 360 as the activation target.
- [ ] Remember the multi-org rules: Full Access for both flow types, activations View Only in a companion org, and related attributes two levels deep.

### Troubleshoot Common Implementation Issues

- [ ] Name which connectors produce problem records and which don't, and how to query them.
- [ ] Recall the CRM `OPERATION_TOO_LARGE` cause (over 100,000 related records) and its fix.
- [ ] Recall the SFTP limits (500 MB per file, 4.5 GB per run) and the 30-minute stagger fix for concurrent connections.
- [ ] Memorize the zero-copy limits for Redshift, Databricks, Snowflake, and BigQuery.
- [ ] Explain why type conversion failures in streaming transforms are silent.
- [ ] State the identity resolution limits: 50,000 profiles, 15 KB records, 500 characters per match rule.
- [ ] Describe identical keys and 'null' string behavior in identity resolution.
- [ ] Use Calculated Insights (Summary by Source, Outlier Unified Profiles) to diagnose rulesets.
- [ ] Remember that sandbox connections arrive inactive and must be manually activated.
- [ ] Match journey lookup context to the activated segment.
- [ ] Explain how Digital Wallet and Reportable Resource References help find consumption drains, and that sandbox usage is viewed in production.

### Validate Your Expertise

- [ ] I can explain why storytelling means translating architecture such as zero-copy federation and real-time data graphs into business outcomes.
- [ ] I can name the three Slackbot feedback areas: Accuracy, Conciseness and Role Appropriateness.
- [ ] I can add the skill to Slackbot and start a session now or later.
- [ ] I know to say 'stop this scenario.' to end a roleplay.
- [ ] I know to challenge the skill when an answer seems wrong.
- [ ] I know the hands-on workshops and challenges are still required to prove I can build in Data 360.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data 360 Multi-Cloud Activation, Troubleshooting, and Storytelling](https://trailhead.salesforce.com/content/employee/modules/data-360-multi-cloud-activation-troubleshooting-and-storytelling)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣5️⃣ Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../45-data-360-advanced-analytics-ai-modeling-and-unstructured-dat/README.md) · [↪️ Next **4️⃣7️⃣ Data Graphs in Data 360**](../47-data-graphs-in-data-360/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
