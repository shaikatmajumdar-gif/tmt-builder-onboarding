# Set Up Agentforce 360 Essential Features

> [!NOTE]
>
> Study guide for the Trailhead module [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features) · 4 sections · 42 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣0️⃣ Articulate How Agentforce 360 Fits into Customer 360**](../20-articulate-how-agentforce-360-fits-into-customer-360/README.md) · [↪️ Next **2️⃣2️⃣ Agentforce Deployment Channels**](../22-agentforce-deployment-channels/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Learn Best Practices for Agentforce 360 Configuration](01-learn-best-practices-for-agentforce-360-configuration/README.md) · 11 questions
   - This unit teaches an architect's framework for configuring Agentforce 360 at enterprise scale. You first decide WHAT you are invoking (a simple prompt, an AI workflow, or an agentic process). Then you decide HOW to invoke it, using one of three patterns: A (User-Driven), B (Data-Driven) or C (External-Driven). The unit also covers the Flow vs. Apex rule, the security-first checklist, Data 360 as a foundation, the learning architecture pattern, multi-channel strategy, the three-tier consumption model, and real-world success patterns. The goal is to match the right pattern to the right business problem so solutions are powerful, scalable, maintainable and cost-aware.
2. [2️⃣ Complete the Initial Agentforce 360 Setup](02-complete-the-initial-agentforce-360-setup/README.md) · 10 questions
   - This unit gives a five-phase roadmap for the initial Agentforce setup. The phases run in order: Foundation (editions and licenses), Data 360, Einstein and the Einstein Trust Layer, Permissions, and the Build in Agentforce Studio. The message for customers is to follow a sequence, not a feature dump. If you skip a step or change the order, the implementation will fail. The unit also has an "Oh No" troubleshooting checklist and takeaways for sellers guiding customers. Note: from April 2026, agent topics are called subagents. Functionality is the same, and you may see both terms in the docs.
3. [3️⃣ Enhance End-User Experience](03-enhance-end-user-experience/README.md) · 11 questions
   - This unit explains how to move an Agentforce agent from "working" to "winning" by shaping the end-user experience (UX). It covers tailoring the agent to each channel (WhatsApp, web chat, voice, email), tuning Agentforce Voice, adding rich content such as list pickers and custom LWC, keeping the agent on-brand, handing off to a human without losing context, deploying and authenticating, and troubleshooting common UX pitfalls. It closes with a seller conversation framework: Assess, Map, Differentiate. The takeaway is that functionality makes the agent work, and UX makes the customer stay.
4. [4️⃣ Customize Agentforce Based on Customer Needs](04-customize-agentforce-based-on-customer-needs/README.md) · 10 questions
   - This unit explains how to move from the standard Agentforce top 10 use cases to solutions tailored to a customer's data, processes and culture. It covers five areas. First, a discovery framework that goes beyond requirements gathering. Second, the data and integration architecture that customization depends on. Third, examples of turning standard patterns into specific ones. Fourth, an agile three-phase lifecycle for building and rolling out customizations. Fifth, how to troubleshoot common traps. It closes with a seller's decision matrix for answering "Can it do X?" and a list of common pitfalls. The reading takes about 5 minutes.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Learn Best Practices for Agentforce 360 Configuration

- [ ] I can explain the difference between a Simple Prompt, an AI Workflow and an Agentic Process.
- [ ] I can describe Patterns A, B and C, their triggers and their metering.
- [ ] I know to use a Run Asynchronously path for agent invocation in Pattern B.
- [ ] I can distinguish stateful (conversational) from stateless (task-based) Pattern C implementations.
- [ ] I can apply 'Always use Flow, until you must use Apex' and list when Apex is needed.
- [ ] I can list the security checklist items and the reasons Data 360 is required.
- [ ] I can describe the learning architecture examples and channel-specific optimizations.
- [ ] I can recall the three consumption tiers and the Flex Credit costs per action.
- [ ] I can recommend the order of Patterns A, B and C for a customer's AI journey.

### Complete the Initial Agentforce 360 Setup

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

### Enhance End-User Experience

- [ ] I can describe the best UX approach for WhatsApp, web chat, voice, and email.
- [ ] I know that interruption handling is the #1 voice humanizing feature.
- [ ] I can recall the voice settings: Speed 0.95, Similarity 0.8, Stability 0.85, plus the pronunciation dictionary.
- [ ] I can list the rich content options, including custom LWC.
- [ ] I can explain the Sous Chef example and the tone, voice, and visuals tips.
- [ ] I can explain the No-Amnesia Promise.
- [ ] I can recall the Embedded Service path and why authentication needs early planning.
- [ ] I can name the employee deployment channels: Slack, mobile app, and BaseCamp.
- [ ] I can match the three pitfalls (inconsistency, context loss, hallucinations) to their fixes.
- [ ] I can recite the Assess, Map, Differentiate framework.

### Customize Agentforce Based on Customer Needs

- [ ] Explain why discovery must go beyond requirements gathering, and name the three business process questions (volume, friction, tech stack).
- [ ] Match each data strategy to its use: Single Org, MuleSoft, Zero Copy Federation, BYOM.
- [ ] Distinguish A2A from MuleSoft AI chain.
- [ ] Give an example of customizing a standard use case (appointment scheduling, account research).
- [ ] Recall the three lifecycle phases with timings and the four build sprints in order.
- [ ] Explain the 'It Works in Testing' trap and its fix (data parity).
- [ ] Explain the performance trap and its fix (asynchronous execution).
- [ ] Place a request in the impact/complexity matrix and say what to do with it.
- [ ] List the three common pitfalls.
- [ ] Describe the best practice for messaging channels such as WhatsApp (short, punchy responses).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣0️⃣ Articulate How Agentforce 360 Fits into Customer 360**](../20-articulate-how-agentforce-360-fits-into-customer-360/README.md) · [↪️ Next **2️⃣2️⃣ Agentforce Deployment Channels**](../22-agentforce-deployment-channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
