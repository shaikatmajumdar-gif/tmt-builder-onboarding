# Build a Flex Prompt Template

> [!NOTE]
>
> Section 1 of 2 · Project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · original page: [Build a Flex Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/build-a-flex-prompt-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through building a Flex prompt template in Prompt Builder for a Coral Cloud Resorts guest newsletter. You set up a custom playground with Einstein AI, turn on Einstein, create two Experience test records, create a Flex template with two object inputs (`Reservation` and `Experience`), write the prompt, replace the placeholders with merge fields, pick a model, and test with Preview. Flex templates have no predefined entry points, so you can use any object and apply the finished prompt through Apex, Flow, REST API or Agentforce. The preview returns only one event, so a template-triggered prompt flow is the next step for adding more experiences. The project's learning objectives also mention creating that flow. This unit covers the Flex template build and test.

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [↪️ Next **2️⃣ Add a Flow to Your Prompt Template**](../02-add-a-flow-to-your-prompt-template/README.md)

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

### 1. What Flex prompt templates are

- Flex prompt templates in Prompt Builder automate text for PDFs, social media posts, newsletters, emails, record fields and more using Einstein generative AI and an LLM.
- Unlike Sales Email or Field Generation templates, Flex templates have no predefined entry points. You can choose any object in your org and apply the finished prompt where you like.
- Flex templates work with Apex, Flow, REST API or Agentforce.
- Choose API names carefully, because Apex and Flow templates use them.
- Recommended prerequisites: Prompt Fundamentals, Prompt Builder Basics and Flow Builder Basics.

### 2. Environment setup

- The project needs a special, limited-time custom playground (Prompt Builder-Copilot-AI Service Playground) with Einstein AI and sample data. Click Create Playground. Note the expiration date, because if the org expires before you finish, you lose your work and must start over.
- Enable Einstein: in Setup, search Einstein Setup and make sure Turn on Einstein is On. Then refresh the browser to reveal new admin settings.
- Add test data: in the App Launcher open Experiences and click New to create two records.
- Family Karaoke Night: Activity Level Low, Capacity 50, Default Start Time 6:00 PM, Duration 2, Location Melody Lounge, Type Family & Kids' Activities, plus a description. Use Save & New.
- Sunrise Yoga: Activity Level Medium, Capacity 35, Default Start Time 7:00 AM, Duration 1, Location Cocoa Shore, Type Fitness & Exercise, plus a description. Use Save.

### 3. Creating the Flex template

- In Setup, search for prompt, open Prompt Builder and click New Prompt Template.
- Prompt Template Type: Flex. Name: New Guest Newsletter. API Name: `New_Guest_Newsletter`. Description: Newsletter for incoming resort guests.
- First input: Name `Reservation`, API Name `Reservation`, Source Type Object, Object External Reservation.
- Second input: Name `Experience`, API Name `Experience`, Source Type Object, Object Experience.
- Click Next to open the Prompt workspace.

### 4. Writing the prompt and adding merge fields

- The prompt casts the model as the Director of Fun at Coral Cloud Resorts writing a welcome newsletter. It tells the model to follow the instructions strictly: an introduction of no more than three paragraphs, the reservation details, a bulleted list of experiences with descriptions and locations, clear active-voice conversational language with no filler, no negative traits, and a closing call to action to visit the website.
- Merge fields are the placeholders in curly braces. You delete each placeholder and use Insert Resource to add the real field. Resources can come from CRM, Data 360 or external sources via Data 360.
- `{the new guest}` becomes Reservation > External Guest > First Name (`Input:Reservation.External_Guest__r.First_Name__c`).
- `{Check-in Date}` becomes Reservation > Check-in Date (`Input:Reservation.Check_in_Date__c`).
- `{Check-out Date}` becomes Reservation > Check-out Date (`Input:Reservation.Check_out_Date__c`).
- `{Room Type}` becomes Reservation > Room Type (`Input:Reservation.Room_Type__c`).
- `{Experience Name}` becomes Experience > Experience Name (`Input:Experience.Name`).
- `{Experience Location}` becomes Experience > Location (`Input:Experience.Location__c`).
- `{Experience Details}` becomes Experience > Description (`Input:Experience.Description__c`).
- Under Models select OpenAI GPT 4 Omni Mini, then click Save.

### 5. Testing with Preview

- Click Preview to open Preview Settings. Choose test data for Reservation (type er and select any reservation) and Experience (type Sun and select Sunrise Yoga). Click Preview.
- The Generated Response shows the newsletter personalized with the reservation and experience data.
- The output covers only one event, but the resort has several. The next step is a template-triggered prompt flow that adds more experiences and handles large data sets.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Flex prompt template | A Prompt Builder template type with no predefined entry points. You choose any objects as inputs and use the prompt via Apex, Flow, REST API or Agentforce. |
| Merge field | A placeholder in a prompt, for example `Input:Reservation.Check_in_Date__c`, that is replaced with record data when the prompt runs. |
| Insert Resource | The Prompt Builder control used to pick a field or other resource to insert as a merge field. |
| Preview | A Prompt Builder function that lets you select test records and view a generated response before using the template. |
| Template-Triggered Prompt Flow | A flow used with a Flex template to supply additional data, such as more experiences, to improve responses and handle large data sets. |
| Custom playground | A limited-time org with Einstein AI and sample data required for this project. You lose your work if it expires before you finish. |
| OpenAI GPT 4 Omni Mini | The model selected for the prompt template in this project. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Flex templates differ from Sales Email and Field Generation templates.
- [ ] Turn on Einstein in Einstein Setup and refresh.
- [ ] Create the Family Karaoke Night and Sunrise Yoga Experience records.
- [ ] Create the template with type Flex, API name `New_Guest_Newsletter` and inputs `Reservation` and `Experience`.
- [ ] Replace each curly-brace placeholder with the right merge field using Insert Resource.
- [ ] Select OpenAI GPT 4 Omni Mini and save.
- [ ] Use Preview with a reservation and Sunrise Yoga, and explain why a flow is needed for multiple events.
- [ ] Remember the playground expires, so finish before then.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What distinguishes a Flex prompt template from Sales Email or Field Generation templates?

- [x] **A. Flex templates have no predefined entry points, so you can use any object** ✅
- [ ] B. Flex templates can only be used with Sales objects
- [ ] C. Flex templates cannot use merge fields
- [ ] D. Flex templates can only be run from Apex

**Answer:** A

> [!TIP]
>
> **Why:** Flex templates are not tied to a predefined entry point, so you can select any object and apply the prompt through Apex, Flow, REST API or Agentforce. The other options are false.

### Question 2

Which objects are the two inputs for the New Guest Newsletter template?

- [ ] A. Contact and Account
- [x] **B. External Reservation and Experience** ✅
- [ ] C. Lead and Opportunity
- [ ] D. Case and Experience

**Answer:** B

> [!TIP]
>
> **Why:** The template defines `Reservation` (object External Reservation) and `Experience` (object Experience).

### Question 3

What is the API Name of the template created in this project?

- [ ] A. New Guest Newsletter
- [ ] B. NewGuestNewsletter__c
- [x] **C. New_Guest_Newsletter** ✅
- [ ] D. Flex_Newsletter

**Answer:** C

> [!TIP]
>
> **Why:** The API Name is `New_Guest_Newsletter`. The API name matters because Apex and Flow use it.

### Question 4

Which setup step is needed before the new Einstein admin settings appear?

- [x] **A. Turn on Einstein in Einstein Setup, then refresh the browser** ✅
- [ ] B. Install a managed package
- [ ] C. Create a permission set only
- [ ] D. Deploy a Lightning app

**Answer:** A

> [!TIP]
>
> **Why:** Make sure the Turn on Einstein toggle is On, then refresh the browser to reveal the new admin settings.

### Question 5

Which resource replaces the `{the new guest}` placeholder?

- [ ] A. Reservation > Room Type
- [ ] B. Experience > Name
- [x] **C. Reservation > External Guest > First Name** ✅
- [ ] D. Reservation > Check-in Date

**Answer:** C

> [!TIP]
>
> **Why:** The guest's first name comes from Reservation > External Guest > First Name, which is `Input:Reservation.External_Guest__r.First_Name__c`.

### Question 6

Which Experience field supplies the 'Experience Details' in the prompt?

- [x] **A. Description** ✅
- [ ] B. Location
- [ ] C. Type
- [ ] D. Name

**Answer:** A

> [!TIP]
>
> **Why:** `{Experience Details}` is replaced with Experience > Description (`Input:Experience.Description__c`). Location is used for the location, and Name for the experience name.

### Question 7

Which are true of the Preview step? Select all that apply.

- [x] **A. You select a Reservation record and an Experience record as test data** ✅
- [x] **B. Preview shows a generated response using the selected data** ✅
- [ ] C. The preview automatically includes every Experience record in the org
- [x] **D. You chose Sunrise Yoga as the experience** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Preview uses the test records you select (any reservation and Sunrise Yoga) and shows the generated response. It uses only one Experience, which is why a flow is needed to add more.

### Question 8

Why does the preview newsletter mention only one event, and what is the proposed fix?

- [ ] A. The model is too small. Switch to another model.
- [x] **B. The Experience input holds one record. Use a flow to supply additional experiences.** ✅
- [ ] C. The prompt forbids multiple events. Delete that instruction.
- [ ] D. Einstein is off. Turn it on.

**Answer:** B

> [!TIP]
>
> **Why:** The template input is a single Experience record. The project then uses a template-triggered prompt flow to add more guest experiences and handle large data sets.

### Question 9

Which model is selected for the prompt template?

- [x] **A. OpenAI GPT 4 Omni Mini** ✅
- [ ] B. Anthropic Claude
- [ ] C. Gemini Pro
- [ ] D. Einstein Discovery

**Answer:** A

> [!TIP]
>
> **Why:** Under Models, the project selects OpenAI GPT 4 Omni Mini before saving.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | C |
| 6 | A |
| 7 | A, B, D |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Flex Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/build-a-flex-prompt-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [↪️ Next **2️⃣ Add a Flow to Your Prompt Template**](../02-add-a-flow-to-your-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
