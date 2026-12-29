# Translate Text with a Prompt Template and Record-Triggered Flow

> [!NOTE]
>
> Section 2 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Translate Text with a Prompt Template and Record-Triggered Flow](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge for Tranquil Trails. Clients submit a Goals and Interests survey in a portal, and each submission creates a record in the custom object `Fitness__c`. The `Survey Input` field holds comments in many languages. English-only managers need to read those comments, so you build a multi-object prompt template named Translate Survey Input in Prompt Builder. Then you call it from the partially built record-triggered flow Translate Fitness Survey Input. The flow writes the AI translation into the `Translated Survey Input` field. Finally, you test the whole thing with a Fitness record for Latisha Bryce, an Italian client. This is not a step-by-step challenge, so you need to remember the exact names, API names, inputs and settings the challenge checks.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Prompt Builder Templates**](../01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · [↪️ Next **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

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

### 1. Business scenario

- Tranquil Trails runs a Goals and Interests survey in a client portal. Clients complete a first survey before working with a coach and can submit several over time.
- Each submission creates a new record in the custom object Fitness (`Fitness__c`).
- The `Survey Input` field captures comments in a variety of languages.
- Some managers only speak English, so the comments must be translated into English automatically.
- The translation is stored in a field called `Translated Survey Input`.

### 2. Create the prompt template

- Create a new prompt template that can work with multiple objects. Name it Translate Survey Input and give it the API name `Translate_Survey_Input`. Add a description.
- Add three template inputs (source objects): Account with API name `Account`, Contact with API name `Contact`, and Fitness with API name `Fitness`.
- Use the provided prompt text. Replace the bracketed placeholder [Survey Input field] with the appropriate resource, which is the Survey Input field of the Fitness input. Remove any placeholder text.
- The prompt role is a wellness specialist from Tranquil Trails. It tells the model to translate non-English content into English without copying the original-language text, not to explain what it is doing, not to add information that wasn't provided, and to limit the response to fewer than 255 characters.
- The specific model isn't checked. Test the template and experiment with models, then choose one whose response fits within the number of characters the field can hold.
- The recommended preview in the Prompt Template Workspace uses Kyrstin Strong's account and contact records and Fitness record Interest-0906. This preview isn't checked.

### 3. Configure the flow

- The existing record-triggered flow Translate Fitness Survey Input already has a Start element and two Get Records elements (`Get_Account` and `Get_Contact`). It must run whenever a new Fitness record is created.
- Add an Action element immediately after the two Get Records elements. It calls the Translate Survey Input prompt template. Label it Translate Survey Input with API name `Translate_Survey_Input`, and add any description.
- Action inputs: Account = `{!Get_Account}`, Contact = `{!Get_Contact}`, and Fitness = Triggering Fitness__c, which is `{!$Record}`.
- Do not manually assign variables for the output. Let the system automatically store the action's response.
- After the action, add an Update Records element labeled Update Translated Survey Input. It updates the record that started the flow (the triggering Fitness record). Set `Translated Survey Input` to the prompt response output of the Translate Survey Input action.

### 4. Test and known issue

- Create a Fitness record manually from Latisha Bryce's contact record. She is an Italian client. Set Survey Input to `Ho sempre desiderato correre una maratona` and Interest Type to Running. Other details are optional.
- After saving, review `Translated Survey Input` to confirm the text is translated into English, meaning she has always wanted to run a marathon.
- Known issue: a recent change to prompt templates can cause an error when a prompt template is used to update a record in a record-triggered flow. If saving the Fitness record errors, configure the flow to run asynchronously as a workaround. The steps are in the Salesforce Help article Prompt Builder Templates Superbadge: Trailhead Challenge Help.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool for creating, testing and managing prompt templates that send instructions and merged record data to a large language model. |
| Prompt template | A reusable set of instructions with merge fields or resources that is sent to an LLM to generate a response. |
| Record-triggered flow | A flow that starts automatically when a record is created, updated or deleted. In this unit it runs when a Fitness record is created. |
| `{!$Record}` | The global variable in a record-triggered flow that holds the record that triggered the flow. Here it is the Triggering `Fitness__c`. |
| Get Records element | A flow element that looks up records. Here `Get_Account` and `Get_Contact` supply the Account and Contact for the prompt template. |
| Update Records element | A flow element that updates record field values. Here it writes the translation into `Translated Survey Input` on the triggering record. |
| Asynchronous path | A flow path that runs after the triggering transaction commits. It is the workaround for the prompt template error when updating a record in a record-triggered flow. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What name and API name must the prompt template have?

- [x] **A. Translate Survey Input / `Translate_Survey_Input`** ✅
- [ ] B. Translate Fitness Survey Input / `Translate_Fitness_Survey_Input`
- [ ] C. Survey Translator / `Survey_Translator`
- [ ] D. Translate Text / `Translate_Text`

**Answer:** A

> [!TIP]
>
> **Why:** The challenge requires the template named Translate Survey Input with API name `Translate_Survey_Input`. Translate Fitness Survey Input is the name of the flow, not the template.

### Question 2

Which three template inputs (objects) must the prompt template include?

- [x] **A. Account, Contact, Fitness** ✅
- [ ] B. Account, Lead, Fitness
- [ ] C. Contact, Case, Fitness
- [ ] D. Account, Contact, User

**Answer:** A

> [!TIP]
>
> **Why:** The managers want the translation to use Account, Contact and Fitness, with API names `Account`, `Contact` and `Fitness`.

### Question 3

Which maximum response length does the prompt text enforce, and why does model choice matter?

- [x] **A. Fewer than 255 characters, so the response fits the field** ✅
- [ ] B. Fewer than 1,000 characters, so the response is detailed
- [ ] C. No limit, because any model works
- [ ] D. Exactly 255 words

**Answer:** A

> [!TIP]
>
> **Why:** The prompt says to strictly limit the characters to fewer than 255. You should pick a model whose response fits what the field can hold.

### Question 4

Where does the new Action element go in the Translate Fitness Survey Input flow?

- [x] **A. Immediately after the two Get Records elements** ✅
- [ ] B. Before the Start element
- [ ] C. After the Update Records element
- [ ] D. In a separate flow

**Answer:** A

> [!TIP]
>
> **Why:** The action needs the Account and Contact records from the Get Records elements, so it comes right after them, and the Update Records element follows it.

### Question 5

Which are the correct input values for the Translate Survey Input action? Select all that apply.

- [x] **A. Account = `{!Get_Account}`** ✅
- [x] **B. Contact = `{!Get_Contact}`** ✅
- [x] **C. Fitness = `{!$Record}`** ✅
- [ ] D. Fitness = `{!Get_Account}`

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Account and Contact come from the Get Records elements, and Fitness is the triggering record `{!$Record}`. Fitness is not an Account.

### Question 6

How should the action's output be stored?

- [x] **A. Let the system automatically store the response, without manually assigning variables** ✅
- [ ] B. Create a text variable and assign it with an Assignment element
- [ ] C. Store it in a screen component
- [ ] D. Write it to a custom setting

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says not to manually assign variables. The Update Records element then uses the prompt response output of the action.

### Question 7

What does the Update Translated Survey Input element do?

- [x] **A. Updates the triggering Fitness record, setting `Translated Survey Input` to the action's prompt response** ✅
- [ ] B. Creates a new Contact record
- [ ] C. Updates the Account's description
- [ ] D. Deletes the Fitness record

**Answer:** A

> [!TIP]
>
> **Why:** It updates the record that started the flow (the Fitness record) and sets the Translated Survey Input field to the output of the prior action.

### Question 8

The flow fails with an error when saving Latisha Bryce's Fitness record because a prompt template updates a record in a record-triggered flow. What is the recommended workaround?

- [x] **A. Configure the flow to run asynchronously** ✅
- [ ] B. Delete the Survey Input value
- [ ] C. Change the template to use only the Account input
- [ ] D. Convert the flow to a screen flow

**Answer:** A

> [!TIP]
>
> **Why:** The unit's note says a recent change to prompt templates can cause this error, and that running the flow asynchronously is the workaround.

### Question 9

What test data should the Fitness record for Latisha Bryce contain, and what should you see?

- [x] **A. Survey Input `Ho sempre desiderato correre una maratona` and Interest Type Running; an English translation about running a marathon** ✅
- [ ] B. Survey Input in English and Interest Type Swimming; no change
- [ ] C. A blank Survey Input; a translation of the Account name
- [ ] D. Interest Type Running only; a Spanish translation

**Answer:** A

> [!TIP]
>
> **Why:** Latisha is an Italian client, and the Italian sentence means she has always wanted to run a marathon. The `Translated Survey Input` field should show that in English.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A, B, C |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Translate Text with a Prompt Template and Record-Triggered Flow](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **1️⃣ Get Ready for the Superbadge: Prompt Builder Templates**](../01-get-ready-for-the-superbadge-prompt-builder-templates/README.md) · [↪️ Next **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
