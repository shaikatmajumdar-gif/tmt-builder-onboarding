# Superbadge: Prompt Builder Templates

> [!NOTE]
>
> Study guide for the Trailhead superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · 4 sections · 37 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣0️⃣ Quick Start: Create a Sales Email Prompt Template**](../50-quick-start-create-a-sales-email-prompt-template/README.md) · [↪️ Next **5️⃣2️⃣ Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../52-hands-on-workshop-next-generation-agentforce-builder-with-ag/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Ready for the Superbadge: Prompt Builder Templates](01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · 9 questions
   - This unit prepares you for the Prompt Builder Templates superbadge. It explains what a superbadge is, the three assessment objectives (configure Flex, Field Generation and Sales Email prompt templates in Prompt Template Workspace, adjust an existing flow to use a prompt template, and send an email with an email prompt template), the recommended learning, and the prework: a special Developer Edition org connected to Trailhead. It also introduces the Tranquil Trails Wellness Co. use case. The unit has about 25 minutes of reading and a +500 point challenge. The challenge only checks that you have connected the right org. It doesn't build anything.
2. [2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow](02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · 9 questions
   - This unit is a hands-on superbadge challenge for Tranquil Trails. Clients submit a Goals and Interests survey in a portal, and each submission creates a record in the custom object `Fitness__c`. The `Survey Input` field holds comments in many languages. English-only managers need to read those comments, so you build a multi-object prompt template named Translate Survey Input in Prompt Builder. Then you call it from the partially built record-triggered flow Translate Fitness Survey Input. The flow writes the AI translation into the `Translated Survey Input` field. Finally, you test the whole thing with a Fitness record for Latisha Bryce, an Italian client. This is not a step-by-step challenge, so you need to remember the exact names, API names, inputs and settings the challenge checks.
3. [3️⃣ Build an AI-Generated Summary of Related Records](03-build-an-ai-generated-summary-of-related-records/README.md) · 10 questions
   - This unit is a hands-on superbadge challenge. The Tranquil Trails marketing team wants wellness coaches to see an AI-generated overview of a client's survey results inside a field on the Contact record. Each survey submission creates a Fitness record related to a Contact, so one client can have many Fitness records. You build a rich text custom field on Contact called Interest Summary (`Interest_Summary__c`) and a field-generation prompt template called Summarize Client Goals (`Summarize_Client_Goals`). You ground the template with the Contact's first name and the related list of Fitness records. You preview the response and expose the prompt on the Contact Lightning Record Page for the Tranquil Trails app. Finally, you test it on the Robinette Bullman Contact record. This is not a step-by-step challenge, so you need to know which pieces fit together and why. Estimated time is about 25 minutes, and the challenge is worth 500 points.
4. [4️⃣ Create a Prompt Template for an Engagement Email](04-create-a-prompt-template-for-an-engagement-email/README.md) · 9 questions
   - This unit is a hands-on superbadge challenge. You build a Prompt Builder template named Program Recommendation Email for the fictional company Tranquil Trails. The template drafts personalized sales emails for wellness coaches. It recommends up to two programs based on a client's fitness interests (Goals) and the list of active programs. The programs come from an Apex class. You then confirm that the coach Victoria Bryant can use the Draft with AI feature in the native email activity. Finally, you test the feature by sending an email to the contact Robinette Bullman. This is not a step-by-step challenge. You need to apply what you already know about Prompt Builder, merge fields, related lists and Apex invocable actions. The unit takes about 25 minutes and is worth 500 points.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Ready for the Superbadge: Prompt Builder Templates

- [ ] Name the three assessment objectives.
- [ ] List the three recommended learning items.
- [ ] Explain why a special Developer Edition org is needed and that it lacks Data 360.
- [ ] Remember to set the language to English in My Personal Information.
- [ ] Know the steps to connect the org to Trailhead.
- [ ] Remember the 30-day login rule for the org.
- [ ] Review the Trailhead Challenge Help article, including its accessibility section, before starting.
- [ ] Summarize the Tranquil Trails use case.

### Translate Text with a Prompt Template and Record-Triggered Flow

- [ ] Template: name Translate Survey Input, API name `Translate_Survey_Input`, with a description.
- [ ] Inputs: Account (`Account`), Contact (`Contact`), Fitness (`Fitness`).
- [ ] Replace the bracketed placeholder with the Survey Input field resource, and remove any placeholder text.
- [ ] Test the template and choose a model whose response stays under 255 characters.
- [ ] Flow: Translate Fitness Survey Input, triggered on new Fitness record creation.
- [ ] Add the action right after the two Get Records elements, labeled Translate Survey Input with API name `Translate_Survey_Input`.
- [ ] Action inputs: `{!Get_Account}`, `{!Get_Contact}`, `{!$Record}`. Don't assign variables manually.
- [ ] Add an Update Records element named Update Translated Survey Input that sets `Translated Survey Input` to the action's prompt response.
- [ ] Test with Latisha Bryce: Survey Input `Ho sempre desiderato correre una maratona`, Interest Type Running.
- [ ] If an error occurs, configure the flow to run asynchronously.

### Build an AI-Generated Summary of Related Records

- [ ] Create the rich text Contact field Interest Summary with API name `Interest_Summary__c`.
- [ ] Create a field-generation prompt template for Contact named Summarize Client Goals with API name `Summarize_Client_Goals`, connectable to the Interest Summary field.
- [ ] Paste the marketing text and replace both bracketed placeholders with dynamic resources, the related list of Fitness records and the Contact's first name.
- [ ] Remove all leftover placeholder text.
- [ ] Pick any LLM model and preview the response.
- [ ] Update the Contact Lightning Record Page for the Tranquil Trails app so the prompt can be run from the Interest Summary field.
- [ ] Run the prompt on Robinette Bullman's Contact record and confirm that Interest Summary is populated.
- [ ] Recall the output rules: intro sentence, emoji bullets, closing sentence, at most 7 sentences, and the stress scale (1 to 6 and 7 to 10).

### Create a Prompt Template for an Engagement Email

- [ ] Name the template Program Recommendation Email with API name `Program_Recommendation_Email`.
- [ ] Set the Recipient to Contact and leave Related Object unset.
- [ ] Paste the full provided instructions into the Prompt Template Workspace.
- [ ] Insert the related list of Fitness records under Goals.
- [ ] Call the Apex class `Program_Recommendation` (`Prompt_Program_Recommendation_Invocable`) under Programs.
- [ ] Use the sender's and recipient's full names merge fields where specified.
- [ ] Preview the response to confirm the template works.
- [ ] Ensure Victoria Bryant can use Draft with AI in the email activity.
- [ ] Send a test email to Robinette Bullman with the template.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣0️⃣ Quick Start: Create a Sales Email Prompt Template**](../50-quick-start-create-a-sales-email-prompt-template/README.md) · [↪️ Next **5️⃣2️⃣ Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../52-hands-on-workshop-next-generation-agentforce-builder-with-ag/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
