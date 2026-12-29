# Build an AI-Generated Summary of Related Records

> [!NOTE]
>
> Section 3 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Build an AI-Generated Summary of Related Records](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_2)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge. The Tranquil Trails marketing team wants wellness coaches to see an AI-generated overview of a client's survey results inside a field on the Contact record. Each survey submission creates a Fitness record related to a Contact, so one client can have many Fitness records. You build a rich text custom field on Contact called Interest Summary (`Interest_Summary__c`) and a field-generation prompt template called Summarize Client Goals (`Summarize_Client_Goals`). You ground the template with the Contact's first name and the related list of Fitness records. You preview the response and expose the prompt on the Contact Lightning Record Page for the Tranquil Trails app. Finally, you test it on the Robinette Bullman Contact record. This is not a step-by-step challenge, so you need to know which pieces fit together and why. Estimated time is about 25 minutes, and the challenge is worth 500 points.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · [↪️ Next **4️⃣ Create a Prompt Template for an Engagement Email**](../04-create-a-prompt-template-for-an-engagement-email/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Business scenario and strategy

- Each client survey submission creates a Fitness record related to the client's Contact record. Over time a Contact has several related Fitness records.
- Coaches do not want to open each Fitness record. They want one overview of all submissions inside a field on the Contact.
- The strategy is to store the AI-generated content in a custom field on Contact. A prompt template connected to that field generates the content.
- Tools involved are Prompt Builder (prompt template workspace), Object Manager (custom field), and Lightning App Builder (Contact record page).

### 2. Create the custom field

- Create a custom field on the Contact object with the field type Text Area (Rich). The challenge calls for a rich text field.
- Field label: `Interest Summary`. API name: `Interest_Summary__c`. The description can be anything.
- A rich text field is used because the prompt asks for bullet points with emoji, which the field can display as formatted text.
- The prompt template can only be connected to this field after the field exists, so create the field first.

### 3. Create the prompt template

- Create a new prompt template in Prompt Builder named `Summarize Client Goals` with API name `Summarize_Client_Goals`.
- The template must generate content for a specific field, so choose the field-generation template type. Set the object to Contact so that it can be connected to `Interest_Summary__c`.
- Enter the marketing team's text in the prompt workspace. Replace the bracketed text with dynamic resources and remove any placeholder text.
- Replace `[Related list of all Fitness records]` by inserting the Contact's related list of Fitness records as a resource.
- Replace `[Input the contact's first name]` by inserting the Contact's First Name field as a resource.
- Any available LLM model is acceptable for the challenge.

### 4. What the prompt instructs the model to do

- Role: a wellness coach at Tranquil Trails reviewing a client's fitness records.
- Base the summary solely on the Fitness records. Do not add information that is not in them. If data is unavailable, omit it without commentary.
- Call the Contact 'client' throughout, and use the client's first name in the opening sentence.
- Writing style: clear, direct language in the active voice, with a friendly, informal, informative tone and no filler or redundancy.
- Structure: one brief introductory sentence, several bullet points that each use a different emoji, and one brief closing sentence. Keep the whole response to at most seven sentences.
- Stress interpretation: levels 1 to 6 mean stress balance may need improvement. Levels 7 to 10 mean strong stress balance.

### 5. Preview, expose, and test

- Before using the template, preview the response in Prompt Builder to confirm the model runs as expected and uses real data. Resolve the template with a Contact record that has Fitness records.
- Update the Contact Lightning Record Page used by the Tranquil Trails app so that users can run the prompt from the new Interest Summary field. The field must be on the page.
- Test with the Contact record for Robinette Bullman. Use the feature to update the Interest Summary field with an AI-generated overview of her related Fitness records.
- The challenge checks the field, the template, the record page, and the populated result, so complete every part.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool used to create, preview, and manage prompt templates that ground an LLM with CRM data. |
| Field generation prompt template | A prompt template type that generates content for a specific field on an object, so the output can be written to that field. |
| Interest_Summary__c | The API name of the rich text custom field on Contact that stores the AI-generated summary of Fitness records. |
| Summarize_Client_Goals | The API name of the prompt template that summarizes a client's Fitness records. |
| Related list resource | A dynamic resource in a prompt template that inserts the records from an object's related list, here all of a Contact's Fitness records. |
| Grounding | Supplying the LLM with relevant CRM data, such as the first name and Fitness records, so that the output is based on real information. |
| Lightning Record Page | A page customized in Lightning App Builder. The Contact page for the Tranquil Trails app is edited so that users can run the prompt from the field. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Marketing team prompt text (brackets are replaced with dynamic resources)

```text
You are a wellness coach at Tranquil Trails reviewing a client’s fitness records.
Fitness records: [Related list of all Fitness records]
Contact first name: [Input the contact's first name]
Instructions: """
Prepare a concise summary of the client’s fitness interests based solely on the information contained in the provided Fitness records.
Refer to the Contact as “client” throughout the summary and use the client’s first name in the opening sentence.
Writing guidelines:
- Use clear, direct language in the active voice.
- Maintain a friendly, informal, and informative tone.
- Avoid filler language and redundancy.
- Do not introduce information that is not present in the Fitness records.
- If data is unavailable, omit it without commentary.
Content requirements:
- Include one brief introductory sentence.
- Include several bullet points highlighting key interests, patterns, or relevant observations.
- Use varied emoji as bullet points.
- Include one brief closing sentence.
- Limit the entire response to a maximum of seven sentences.
Stress interpretation:
If a stress level is provided, interpret it using the following scale.
- 1–6 indicates stress balance may need improvement.
- 7–10 indicates strong stress balance.
"""
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the rich text Contact field Interest Summary with API name `Interest_Summary__c`.
- [ ] Create a field-generation prompt template for Contact named Summarize Client Goals with API name `Summarize_Client_Goals`, connectable to the Interest Summary field.
- [ ] Paste the marketing text and replace both bracketed placeholders with dynamic resources, the related list of Fitness records and the Contact's first name.
- [ ] Remove all leftover placeholder text.
- [ ] Pick any LLM model and preview the response.
- [ ] Update the Contact Lightning Record Page for the Tranquil Trails app so the prompt can be run from the Interest Summary field.
- [ ] Run the prompt on Robinette Bullman's Contact record and confirm that Interest Summary is populated.
- [ ] Recall the output rules: intro sentence, emoji bullets, closing sentence, at most 7 sentences, and the stress scale (1 to 6 and 7 to 10).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which custom field must you create on the Contact object to store the AI-generated overview?

- [x] **A. A rich text field with label Interest Summary and API name `Interest_Summary__c`** ✅
- [ ] B. A long text area named `Fitness_Overview__c` on the Fitness object
- [ ] C. A formula field named `Interest_Summary__c`
- [ ] D. A picklist named Interest Summary on Contact

**Answer:** A

> [!TIP]
>
> **Why:** The challenge requires a rich text custom field on Contact labeled Interest Summary with API name `Interest_Summary__c`. The field belongs on Contact, not Fitness. A formula or picklist cannot hold generated text.

### Question 2

What is the API name of the prompt template you create?

- [x] **A. `Summarize_Client_Goals`** ✅
- [ ] B. `Client_Goals_Summary`
- [ ] C. `Interest_Summary`
- [ ] D. `Summarize_Fitness`

**Answer:** A

> [!TIP]
>
> **Why:** The template is named Summarize Client Goals with API name `Summarize_Client_Goals`.

### Question 3

Why does the template need to be a field-generation type for the Contact object?

- [x] **A. So it can be connected to a specific field, `Interest_Summary__c`, and write its output there** ✅
- [ ] B. So it can send emails to clients
- [ ] C. So it can run only in Flow Builder
- [ ] D. So it can replace the Fitness object

**Answer:** A

> [!TIP]
>
> **Why:** The requirement is a template that generates content for a specific field. That template type, set to Contact, lets it be connected to the Interest Summary field.

### Question 4

Which two bracketed placeholders in the marketing text must be replaced with dynamic resources?

- [x] **A. The related list of all Fitness records** ✅
- [x] **B. The Contact's first name** ✅
- [ ] C. The 7-sentence limit
- [ ] D. The emoji bullet instruction

**Answer:** A, B

> [!TIP]
>
> **Why:** `[Related list of all Fitness records]` and `[Input the contact's first name]` are the bracketed placeholders and become resources. The other items are plain instructions that stay as written.

### Question 5

A client's Fitness records contain no data for a particular topic. According to the prompt, what should the model do?

- [x] **A. Omit it without commentary** ✅
- [ ] B. Say that the information is unavailable
- [ ] C. Estimate a likely value
- [ ] D. Ask the coach for the data

**Answer:** A

> [!TIP]
>
> **Why:** The prompt says 'If data is unavailable, omit it without commentary' and 'Do not introduce information that is not present in the Fitness records.'

### Question 6

How should the model interpret a stress level of 8?

- [x] **A. Strong stress balance** ✅
- [ ] B. Stress balance may need improvement
- [ ] C. Unknown, since only 1 to 5 is defined
- [ ] D. Average stress balance

**Answer:** A

> [!TIP]
>
> **Why:** Levels 7 to 10 indicate strong stress balance. Levels 1 to 6 indicate that stress balance may need improvement.

### Question 7

Which of these are content requirements in the prompt's output format?

- [x] **A. One brief introductory sentence** ✅
- [x] **B. Several bullet points that each use a varied emoji** ✅
- [x] **C. One brief closing sentence** ✅
- [x] **D. A maximum of seven sentences in total** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four appear in the content requirements. The response has an intro, emoji bullets, and a closing sentence, and it is limited to seven sentences overall.

### Question 8

After building the template, what must you do so coaches can run it from the Interest Summary field?

- [x] **A. Update the Contact Lightning Record Page for the Tranquil Trails app so the prompt can be run from the field** ✅
- [ ] B. Create a validation rule on Contact
- [ ] C. Export the Fitness records to a spreadsheet
- [ ] D. Delete the Fitness object

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says to update the Contact Lightning Record Page for the Tranquil Trails app so users can run the prompt from the new custom field.

### Question 9

Which record do you use for the final test of the feature?

- [x] **A. The Contact record for Robinette Bullman** ✅
- [ ] B. Any Fitness record
- [ ] C. The Tranquil Trails account record
- [ ] D. The Prompt Builder template record

**Answer:** A

> [!TIP]
>
> **Why:** The prompt is tied to Contact, and the related Fitness records come from that Contact. The challenge asks you to test with Robinette Bullman's Contact record.

### Question 10

Which statement about the choice of LLM model is correct?

- [x] **A. Any available model is acceptable** ✅
- [ ] B. Only one specific model passes the challenge
- [ ] C. You must not select a model
- [ ] D. The model must be selected on the Fitness object

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says you can use any LLM model you'd like.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A, B |
| 5 | A |
| 6 | A |
| 7 | A, B, C, D |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an AI-Generated Summary of Related Records](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_2)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **2️⃣ Translate Text with a Prompt Template and Record-Triggered Flow**](../02-translate-text-with-a-prompt-template-and-record-triggered-f/README.md) · [↪️ Next **4️⃣ Create a Prompt Template for an Engagement Email**](../04-create-a-prompt-template-for-an-engagement-email/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
