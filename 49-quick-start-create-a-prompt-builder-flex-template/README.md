# Quick Start: Create a Prompt Builder Flex Template

> [!NOTE]
>
> Study guide for the Trailhead project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · 2 sections · 19 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣8️⃣ Claude Code for Building Agentforce Agents**](../48-claude-code-for-building-agentforce-agents/README.md) · [↪️ Next **5️⃣0️⃣ Quick Start: Create a Sales Email Prompt Template**](../50-quick-start-create-a-sales-email-prompt-template/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Build a Flex Prompt Template](01-build-a-flex-prompt-template/README.md) · 9 questions
   - This unit walks you through building a Flex prompt template in Prompt Builder for a Coral Cloud Resorts guest newsletter. You set up a custom playground with Einstein AI, turn on Einstein, create two Experience test records, create a Flex template with two object inputs (`Reservation` and `Experience`), write the prompt, replace the placeholders with merge fields, pick a model, and test with Preview. Flex templates have no predefined entry points, so you can use any object and apply the finished prompt through Apex, Flow, REST API or Agentforce. The preview returns only one event, so a template-triggered prompt flow is the next step for adding more experiences. The project's learning objectives also mention creating that flow. This unit covers the Flex template build and test.
2. [2️⃣ Add a Flow to Your Prompt Template](02-add-a-flow-to-your-prompt-template/README.md) · 10 questions
   - In this unit, you extend the `New Guest Newsletter` prompt template for Coral Cloud Resorts by adding a Template-Triggered Prompt Flow. The flow uses a Get Records element to retrieve all `Experience` records, a Loop element to step through them, and an Add Prompt Instructions element to format each experience's name, location and description and pass that text to Prompt Builder. You then activate the flow, replace the individual Experience merge fields in the prompt template with the flow resource, save a new version, preview the result with a reservation and an experience, and activate the template. The project takes about 15 minutes and must be done in a Prompt Builder-Copilot-AI Service Playground, which expires. A challenge worth 100 points checks your work.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Build a Flex Prompt Template

- [ ] Explain how Flex templates differ from Sales Email and Field Generation templates.
- [ ] Turn on Einstein in Einstein Setup and refresh.
- [ ] Create the Family Karaoke Night and Sunrise Yoga Experience records.
- [ ] Create the template with type Flex, API name `New_Guest_Newsletter` and inputs `Reservation` and `Experience`.
- [ ] Replace each curly-brace placeholder with the right merge field using Insert Resource.
- [ ] Select OpenAI GPT 4 Omni Mini and save.
- [ ] Use Preview with a reservation and Sunrise Yoga, and explain why a flow is needed for multiple events.
- [ ] Remember the playground expires, so finish before then.

### Add a Flow to Your Prompt Template

- [ ] I can create a Template-Triggered Prompt Flow with Manual Inputs.
- [ ] I can configure Get Records for the Experience object with all records and no conditions.
- [ ] I can add a Loop over Experiences from Guest Experience.
- [ ] I can add Add Prompt Instructions in the For Each path with the loop fields.
- [ ] I know to save and activate the flow.
- [ ] I can replace the Experience merge fields with the flow using Insert Resource.
- [ ] I know to save as a new version, preview with a reservation and an experience, then activate.
- [ ] I know the playground org expires, so I should finish while it is active.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **4️⃣8️⃣ Claude Code for Building Agentforce Agents**](../48-claude-code-for-building-agentforce-agents/README.md) · [↪️ Next **5️⃣0️⃣ Quick Start: Create a Sales Email Prompt Template**](../50-quick-start-create-a-sales-email-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
