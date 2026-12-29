# Claude Code for Building Agentforce Agents

> [!NOTE]
>
> Study guide for the Trailhead module [Claude Code for Building Agentforce Agents](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents) · 3 sections · 29 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣7️⃣ Data Graphs in Data 360**](../47-data-graphs-in-data-360/README.md) · [↪️ Next **4️⃣9️⃣ Quick Start: Create a Prompt Builder Flex Template**](../49-quick-start-create-a-prompt-builder-flex-template/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Install and Run Claude Code for the First Time](01-install-and-run-claude-code-for-the-first-time/README.md) · 9 questions
   - This unit introduces Claude Code as used in the Agentforce vibe-coding series. It explains that "Claude Code" here means the command line interface (CLI), also called Claude Code CLI or Terminal CLI. It then shows how to choose the right install guide for your part of the company and how to start Claude Code safely for the first time, from a project-specific folder. The unit assumes you finished the Demo Org Configuration for Vibe Coding badge and that you have little software development experience. It takes about 5 minutes.
2. [2️⃣ Configure Claude Code for Salesforce Development](02-configure-claude-code-for-salesforce-development/README.md) · 10 questions
   - This unit explains how to prepare Claude Code for building on the Salesforce Platform. You learn what Claude Code skills are (reusable sets of instructions, kept in markdown files, that teach Claude how to do a specific task). You then learn how the hierarchical `settings.json` configuration works at user, project and local project levels. Finally, you install the ADLC and Salesforce skills, including the ones starting with `sf-`, and ask Claude to explain the difference between two Agentforce-related skills. The unit takes about 75 minutes and ends with a challenge worth 100 points.
3. [3️⃣ Build an Agentforce Agent with Claude Code](03-build-an-agentforce-agent-with-claude-code/README.md) · 10 questions
   - This unit shows how to use Claude Code to build a Salesforce Agentforce Service Agent end to end for a fictional company, Pronto Food Delivery. You work in three stages. First, Claude Code writes a product requirements document (PRD) as a Markdown file. Second, you have it save a plan and build, deploy and activate the solution from the PRD. Third, you have Claude Code test the agent with 10-15 utterances, fix bugs and recommend improvements. The unit ends with a few other useful skills. It takes about 5 minutes and has a +100 point challenge. The main ideas are to plan before building, to save checkpoints, and to let Claude also test the agent. The prompts use a broad "allow all Bash commands" permission only to speed things up. The unit says this is not a best practice.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Install and Run Claude Code for the First Time

- [ ] Explain that 'Claude Code' in this unit means the CLI (Terminal CLI).
- [ ] Describe Claude Code as a terminal AI coding assistant with file, search, execution and web tools.
- [ ] Name the four install guides by role (SE, FDE, T&P, Non-T&P).
- [ ] Open PowerShell (Windows) or Terminal (Mac).
- [ ] Create and change into `claude-projects` and `pronto-demo-org`.
- [ ] Start Claude with `claude` and resume a conversation with `/resume`.
- [ ] State why you run Claude Code from a project-specific folder.

### Configure Claude Code for Salesforce Development

- [ ] I can define a Claude Code skill and explain why skills reduce prompt bloat and inconsistency.
- [ ] I can list the best practices: micro-skills, short skill files, and hand-editing AI-generated drafts.
- [ ] I can name the three `settings.json` levels, their paths and who they apply to.
- [ ] I know which settings file is git-ignored and why.
- [ ] I can describe how to make Claude open the sandbox login at startup with `sf org login web`.
- [ ] I know `sf org display` checks the connected org.
- [ ] I know where installed skills and plugins live and how to update them with `npx skills upgrade`.
- [ ] I can recognize `sf-` skills and know to ask Claude to explain `sf-ai-agentforce` versus `agentforce-adlc:agentforce-generate`.

### Build an Agentforce Agent with Claude Code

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

## 🔗 Source

- [Claude Code for Building Agentforce Agents](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣7️⃣ Data Graphs in Data 360**](../47-data-graphs-in-data-360/README.md) · [↪️ Next **4️⃣9️⃣ Quick Start: Create a Prompt Builder Flex Template**](../49-quick-start-create-a-prompt-builder-flex-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
