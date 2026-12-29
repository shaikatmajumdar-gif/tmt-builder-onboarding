# Create a Prompt Template for an Engagement Email

> [!NOTE]
>
> Section 4 of 4 · Superbadge [Superbadge: Prompt Builder Templates](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu) · original page: [Create a Prompt Template for an Engagement Email](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_3)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on superbadge challenge. You build a Prompt Builder template named Program Recommendation Email for the fictional company Tranquil Trails. The template drafts personalized sales emails for wellness coaches. It recommends up to two programs based on a client's fitness interests (Goals) and the list of active programs. The programs come from an Apex class. You then confirm that the coach Victoria Bryant can use the Draft with AI feature in the native email activity. Finally, you test the feature by sending an email to the contact Robinette Bullman. This is not a step-by-step challenge. You need to apply what you already know about Prompt Builder, merge fields, related lists and Apex invocable actions. The unit takes about 25 minutes and is worth 500 points.

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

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

### 1. Business scenario and goal

- Tranquil Trails already has prompt templates and automations that summarize and translate client information.
- The new goal is to help wellness coaches create engaging, personalized emails that encourage clients to keep working toward their wellness goals.
- The system compares client information with available programs to suggest activities that match client interests. This saves coaches from manually sorting interest and program records.

### 2. Template setup requirements

- Create a prompt template named `Program Recommendation Email` with API name `Program_Recommendation_Email`.
- The description can be any text that reflects the template's purpose.
- Set the Recipient object to Contact.
- Do not configure a Related Object.
- The template references the client's interests and preferences (Fitness records related to the contact) to generate a personalized email.
- The template also references an existing Apex class named `Program_Recommendation` with API name `Prompt_Program_Recommendation_Invocable`. It uses a few lines of code to generate program suggestions dynamically from a client's fitness interests.

### 3. Prompt instructions content

- Use the provided instructions in the Prompt Template Workspace. Include full names where specified: the sender's full name and the recipient's full name are merge fields.
- The persona is a wellness specialist from Tranquil Trails who is the sender of the email, writing to an individual client.
- Style rules: don't add information not provided. Avoid well-wishes such as 'I hope this email finds you well'. Use clear, concise, active-voice language with no filler.
- Email requirements: generate a subject line that can increase open rate. The salutation contains only the recipient's first name. Use the singular voice ('I', not 'we'). Convey that you are checking in to follow up and encourage progress. Evoke enthusiasm with intensifiers but limit exclamation points. Keep a casual tone with contractions and no discourse markers.
- The prompt supplies two reference sets. Goals is the related list of all Fitness records for the contact. Programs is the JSON list of current active programs returned by the Apex class. The email recommends a maximum of two programs.
- Under the heading ### Goals, insert the related list of all Fitness records for the contact. Under ### Programs, call the Apex class `Program_Recommendation` (resource `Prompt_Program_Recommendation_Invocable`).

### 4. Testing and making it available to coaches

- Preview the response in Prompt Builder to confirm the model runs as expected and the template is ready for use.
- Make sure wellness coach Victoria Bryant can select the Draft with AI feature in the native email activity.
- Test it as a user would: send an email to Robinette Bullman using the Program Recommendation Email template. You don't need to log in as Victoria.
- After a successful test, share the results with the marketing and sales teams to demonstrate what Prompt Builder offers.

### 5. Superbadge notes

- Superbadges are hands-on assessments in your own org. They aren't step-by-step and require a higher level of skill.
- The unit offers Prompt Builder and Flow Builder resources and the Salesforce Help page Prompt Builder Templates Superbadge: Trailhead Challenge Help.
- Following the superbadge redesign, a Get Ready for Superbadge unit was added. Earlier completed challenges are honored, but the superbadge may look incomplete until that unit is finished.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt Builder | The Salesforce tool for creating, testing and managing prompt templates that ground generative AI output in CRM data. |
| Prompt template | A reusable set of instructions and merged data that is sent to a large language model to generate a response, such as an email draft. |
| Recipient object | The object (here Contact) that the template is built around and that supplies recipient merge fields. |
| Related Object | An optional additional object for a template. This challenge says not to configure one. |
| Apex invocable resource | An Apex class exposed to a prompt template to return dynamic data. Here it is `Prompt_Program_Recommendation_Invocable`, which returns program suggestions. |
| Draft with AI | A feature in the native email activity composer that lets users generate an email from a prompt template. |
| Goals | In this prompt, the recipient's interests, taken from the related list of Fitness records for the contact. |
| Programs | In this prompt, the JSON list of current active programs returned by the Apex class. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which API name must you give the new prompt template?

- [ ] A. `Program_Recommendation`
- [x] **B. `Program_Recommendation_Email`** ✅
- [ ] C. `Prompt_Program_Recommendation_Invocable`
- [ ] D. `Engagement_Email`

**Answer:** B

> [!TIP]
>
> **Why:** The template is named Program Recommendation Email with API name `Program_Recommendation_Email`. The other options are the Apex class names or invented names.

### Question 2

What should you set for the template's Recipient and Related Object?

- [x] **A. Recipient: Contact; Related Object: none** ✅
- [ ] B. Recipient: Contact; Related Object: Account
- [ ] C. Recipient: Lead; Related Object: Contact
- [ ] D. Recipient: User; Related Object: Fitness

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says to specify the Contact object for the Recipient and not to configure a Related Object.

### Question 3

What data should be inserted under the ### Goals heading?

- [ ] A. The Apex class output
- [x] **B. The related list of all Fitness records for the contact** ✅
- [ ] C. The sender's profile
- [ ] D. A list of Accounts

**Answer:** B

> [!TIP]
>
> **Why:** Goals are the client's interests, taken from the related list of all Fitness records for the contact.

### Question 4

How do the available programs get into the prompt?

- [x] **A. By calling the Apex class `Program_Recommendation` (`Prompt_Program_Recommendation_Invocable`)** ✅
- [ ] B. By typing them manually
- [ ] C. Through a Flow screen
- [ ] D. By a SOQL query in the email body

**Answer:** A

> [!TIP]
>
> **Why:** The Programs section calls the existing Apex class, which dynamically returns the active programs as JSON.

### Question 5

What is the maximum number of programs the email should recommend?

- [ ] A. One
- [x] **B. Two** ✅
- [ ] C. Three
- [ ] D. All active programs

**Answer:** B

> [!TIP]
>
> **Why:** The instructions say to identify a maximum of two programs based on the Goals and Programs.

### Question 6

Which statements match the tone and style rules in the prompt? Select all that apply.

- [x] **A. Use the singular voice, such as 'I', not 'we'** ✅
- [x] **B. The salutation contains only the recipient's first name** ✅
- [ ] C. Open with 'I hope this email finds you well'
- [x] **D. Use contractions and avoid discourse markers** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Well-wishes such as 'I hope this email finds you well' are explicitly forbidden. The other rules are in the instructions.

### Question 7

Which feature must Victoria Bryant be able to select in the native email activity?

- [ ] A. Einstein Reply
- [x] **B. Draft with AI** ✅
- [ ] C. Generate Summary
- [ ] D. Auto-Send

**Answer:** B

> [!TIP]
>
> **Why:** The challenge requires that wellness coach Victoria Bryant can select the Draft with AI feature.

### Question 8

To whom should you send the test email, and do you need to log in as Victoria?

- [x] **A. Robinette Bullman; no, you don't need to log in as Victoria** ✅
- [ ] B. Victoria Bryant; yes
- [ ] C. Robinette Bullman; yes
- [ ] D. Any lead; no

**Answer:** A

> [!TIP]
>
> **Why:** Test as a user would by sending an email to Robinette Bullman using the template. You don't need to log in as Victoria.

### Question 9

What is the purpose of previewing the response in Prompt Builder?

- [x] **A. To confirm the model runs as expected and the template is ready for use** ✅
- [ ] B. To deploy the Apex class
- [ ] C. To delete old templates
- [ ] D. To create the Fitness records

**Answer:** A

> [!TIP]
>
> **Why:** Previewing confirms that the model runs as expected and the template is ready for use in the system.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A, B, D |
| 7 | B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Prompt Template for an Engagement Email](https://trailhead.salesforce.com/content/learn/superbadges/superbadge_prompt_builder_templates_sbu/superbadge_prompt_builder_sbu_3)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Superbadge: Prompt Builder Templates**](../README.md) · [⬅️ Previous **3️⃣ Build an AI-Generated Summary of Related Records**](../03-build-an-ai-generated-summary-of-related-records/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
