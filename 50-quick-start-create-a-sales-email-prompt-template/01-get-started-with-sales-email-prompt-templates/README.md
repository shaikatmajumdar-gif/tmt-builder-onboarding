# Get Started with Sales Email Prompt Templates

> [!NOTE]
>
> Section 1 of 1 · Project [Quick Start: Create a Sales Email Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template) · original page: [Get Started with Sales Email Prompt Templates](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template/get-started-with-sales-email-prompt-templates)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you build and distribute a Sales Email prompt template in Prompt Builder for the fictional Coral Cloud Resorts. You work in a custom Prompt Builder-Copilot-AI Service Playground. First you enable Einstein and Einstein for Sales. Then you add a lookup from Guest Event to External Reservation, so reservation fields can be merged into the prompt. Next you create, preview and activate a template named Welcome Guest. Finally you use it from a Contact record (Sofia Rodriguez) to draft and send a welcome email with Einstein. A prompt template is a reusable prompt that combines instructions with existing data, keeps data secure while talking to a large language model (LLM), and sends a request to the LLM, which returns a response.

---
---

[↩️ Back to **Quick Start: Create a Sales Email Prompt Template**](../README.md)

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

### 1. Learning objectives and core concepts

- You create a draft sales email using Prompt Builder and distribute the sales email prompt template.
- A prompt template is a reusable prompt that keeps data secure while communicating with an LLM. You combine existing data with instructions to build it.
- The flow is: the template creates a request, the request goes to an LLM to generate content, and the LLM sends back a response.
- One template can be reused across many products, customers and sales users, which saves time.

### 2. Playground setup

- The project needs a special, limited-time custom Prompt Builder-Copilot-AI Service Playground that contains Einstein AI and sample data. Click Create Playground and note the expiration date.
- If the org expires before you finish, you lose your work and must start over.
- This org may not work for other badges. You can also use it for Quick Start: Prompt Builder, Quick Start: Agentforce and Quick Start: Create a Prompt Builder Flex Template, which are part of the Drive Productivity with Salesforce AI Trail.
- If you open the org from the Challenge section, make sure the new demo org is listed before you click Launch.

### 3. Enable Einstein and Einstein for Sales

- In Setup, search Quick Find for Einstein Setup and make sure the Turn on Einstein toggle is On. It may already be on if you did Quick Start: Agentforce.
- Refresh the browser so the new admin settings appear.
- In Setup, search for Einstein for Sales and turn on Sales Emails with the toggle.

### 4. Connect Guest Event to External Reservation

- Before drafting the template, create a lookup field on Guest Event that looks up a reservation. This lets the reservation's fields be pulled into the email.
- Path: Setup > Object Manager > Guest Event > Fields & Relationships > New > Lookup Relationship > Next. Set Related To to External Reservation, then click Next four more times and Save. The detail screens stay at their defaults.
- Create a new External Reservation from the External Reservations tab in the Sales app. Set Check-in Date to today, Check-out Date to 5 days later, and Room Type to `Suite`, then Save.
- Open Guest Events > All Guest Events list view > `GE-00000001`. Edit the External Reservation field, select `ER-00000004`, and Save.

### 5. Create the Welcome Guest template

- In Setup, open Prompt Builder and click New Prompt Template.
- Settings: Prompt Template Type = Sales Email. Name = `Welcome Guest`. API Name = `Welcome_Guest`. Description = 'This template is used to craft a welcome email for guests, sent once they check in.' Recipient = Contact. Related Object = Guest Event.
- Paste in the prompt text. It sets a persona (a receptionist for Coral Cloud Resorts), uses sender merge fields (`{!$Input:Sender.Name}`, `Sender.Phone`, `Sender.Email`), and uses the recipient merge field `{!$Input:Recipient.Name}`.
- The instructions ask for clear, concise, active-voice language, a subject line meant to increase open rate, and a body format. The body has a title welcoming the guest, a reservation paragraph, breakfast information (6 to 10 AM, and whether the reservation includes it), the wifi network `Coral_Cloud_Guests` (password prompts for surname and room number), and a closing that invites the guest to make inquiries.
- Select the model GPT 4 Omni Mini.
- Replace the placeholders `Check_in_Date__c`, `Check_out_Date__c` and `Room_Type__c` with real merge fields. Delete each placeholder, leave the cursor there, click +Insert Resource, and choose Guest Event > External Reservation > Check-In Date, Check-Out Date or Room Type. The result looks like `Input:Guest_Event__c.External_Reservation__r.Check_in_Date__c`.
- Click Save. The template merges data from the contact, the sender (User) and external reservations. Contact and user data live in Salesforce CRM. Reservations are a related list exposed in the CRM through Data 360 enrichment.
- Writing prompts is a skill that improves with practice.

### 6. Preview and activate

- Click Preview Settings. Set Recipient to Sofia Rodriguez and Related Record to `GE-00000001`, then click Preview.
- Click View Rendered Response to review the Resolution (the prompt with merge fields filled in) and the Response (the LLM-generated email).
- Placeholders such as the sender's name may remain in the preview because they are not resolved for the preview user. Examples are `[Your Name]` and the phone placeholder.
- Click Activate. Activation is required before users can use the template in the org.

### 7. Distribute and use the template

- Open Contacts and find Sofia Rodriguez. In the Activity section, click the arrow next to Email (the envelope icon) and select her email address.
- In the email draft, click Draft with AI. In the 'Use pre-made instructions…' box select the Welcome Guest template, then select the `GE-00000001` guest event and click Continue.
- After Einstein drafts the message, click Done and then Send. The welcome email goes to Sofia.
- Finish by clicking Verify step in the Challenge section (+100 points).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Prompt template | A reusable prompt that combines instructions with existing data, keeps data secure while communicating with an LLM, and is used to generate content. |
| Prompt Builder | The Setup tool for creating, previewing, activating and managing prompt templates. |
| LLM (large language model) | The generative AI model that receives the request built from the template and returns a response. |
| Sales Email template type | A Prompt Template Type used to draft sales emails to a recipient such as a Contact. It appears in Draft with AI in the email composer. |
| Merge field / resource | A placeholder inserted with +Insert Resource that pulls record data into the prompt, such as `{!$Input:Recipient.Name}` or the External Reservation's check-in date. |
| Related Object | The object whose record and related fields are available to the template. Here it is Guest Event. |
| Lookup relationship | A field linking one record to another. Here Guest Event looks up External Reservation. |
| Resolution | The preview view showing the prompt after merge fields are replaced with real data. |
| Response | The preview view showing the content the LLM generated. |
| Draft with AI | The button in the email composer that lets a user pick an active prompt template and have Einstein draft the email. |
| Data 360 enrichment | The mechanism that exposes the reservations related list in the CRM, so the template can use it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Welcome Guest prompt text (excerpt)

```text
You’re a receptionist for the Coral Cloud Resorts hotel.
Your name is {!$Input:Sender.Name}, with phone {!$Input:Sender.Phone} and email {!$Input:Sender.Email}.
A guest has just checked-in, and you want to send them a welcome email.
- First add a title that includes the name of the guest and welcomes them: {!$Input:Recipient.Name}.
- Add a paragraph explaining the characteristics of the reservation, including its Input:Guest_Event__c.External_Reservation__r.Check_in_Date__c, Input:Guest_Event__c.External_Reservation__r.Check_out_Date__c, and Input:Guest_Event__c.External_Reservation__r.Room_Type__c.
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a prompt template is and the request, LLM, response flow.
- [ ] Create a custom Prompt Builder-Copilot-AI Service Playground and note its expiration date.
- [ ] Turn on Einstein in Einstein Setup and Sales Emails in Einstein for Sales.
- [ ] Create a lookup from Guest Event to External Reservation and link `ER-00000004` to `GE-00000001`.
- [ ] Create the Welcome Guest template with type Sales Email, API name `Welcome_Guest`, recipient Contact and related object Guest Event.
- [ ] Insert the External Reservation merge fields for check-in date, check-out date and room type.
- [ ] Select GPT 4 Omni Mini, then save and preview with Sofia Rodriguez and `GE-00000001`.
- [ ] Tell Resolution and Response apart, then activate the template.
- [ ] Use Draft with AI on Sofia's Contact record to send the email.
- [ ] Click Verify step in the Challenge section.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a prompt template?

- [x] **A. A reusable prompt that combines instructions with existing data and keeps data secure when talking to an LLM** ✅
- [ ] B. A Flow that updates records automatically
- [ ] C. A report type for AI usage
- [ ] D. A page layout for emails

**Answer:** A

> [!TIP]
>
> **Why:** A prompt template is a reusable prompt that combines instructions with data. It creates a request for the LLM, and the LLM sends back a response. The other options describe different features.

### Question 2

Which Prompt Template Type do you select for the Welcome Guest template?

- [ ] A. Flex
- [x] **B. Sales Email** ✅
- [ ] C. Field Generation
- [ ] D. Record Summary

**Answer:** B

> [!TIP]
>
> **Why:** The project creates a Sales Email template so it appears in Draft with AI in the email composer. The Related Object is Guest Event and the recipient is Contact.

### Question 3

Why do you create a lookup field from Guest Event to External Reservation before drafting the template?

- [x] **A. To let the template pull the reservation's fields, such as check-in date, check-out date and room type, into the email** ✅
- [ ] B. To change the LLM model
- [ ] C. To enable Einstein Setup
- [ ] D. To make the template active

**Answer:** A

> [!TIP]
>
> **Why:** The lookup lets the template reach the External Reservation data through Guest Event, for example `Guest_Event__c.External_Reservation__r.Room_Type__c`.

### Question 4

What must you do for users to be able to use the template in the org?

- [ ] A. Save it only
- [x] **B. Activate it** ✅
- [ ] C. Preview it only
- [ ] D. Rename the API name

**Answer:** B

> [!TIP]
>
> **Why:** Activation is an important final step in Prompt Builder. Saving and previewing alone don't make the template available to users.

### Question 5

Which are required steps in Setup before creating the template? Select all that apply.

- [x] **A. Turn on Einstein with the Turn on Einstein toggle in Einstein Setup** ✅
- [x] **B. Turn on Sales Emails in Einstein for Sales** ✅
- [ ] C. Deploy a custom Apex class
- [x] **D. Create a lookup from Guest Event to External Reservation** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The project enables Einstein, enables Sales Emails under Einstein for Sales, and creates the lookup relationship. No Apex is needed.

### Question 6

In the preview, what does the Resolution show, compared with the Response?

- [ ] A. Resolution is the final LLM email, and Response is the prompt text
- [x] **B. Resolution is the prompt with merge fields replaced by real data, and Response is the LLM-generated output** ✅
- [ ] C. They are identical
- [ ] D. Resolution is the error log

**Answer:** B

> [!TIP]
>
> **Why:** Resolution shows the prompt after merge fields are filled in (for example Sofia Rodriguez and the dates). Response shows what the LLM generated.

### Question 7

How do you replace the `Check_in_Date__c` placeholder with real data?

- [ ] A. Type the field label over it
- [x] **B. Delete the placeholder, then use +Insert Resource and choose Guest Event > External Reservation > Check-In Date** ✅
- [ ] C. Change the API name of the template
- [ ] D. Edit the Guest Event page layout

**Answer:** B

> [!TIP]
>
> **Why:** You delete the placeholder, leave the cursor in place, and insert the resource. This creates a merge field that resolves for the chosen record.

### Question 8

Where does a user start to send the welcome email to Sofia Rodriguez with the template?

- [x] **A. From the Contact record, in the Activity section's Email action, by clicking Draft with AI** ✅
- [ ] B. From the Guest Event list view's Delete action
- [ ] C. From Einstein Setup
- [ ] D. From Object Manager

**Answer:** A

> [!TIP]
>
> **Why:** On Sofia's Contact record, open the Email action in Activity, click Draft with AI, select Welcome Guest and the `GE-00000001` guest event, then Continue. After that click Done and Send.

### Question 9

What happens if your custom playground expires before you finish the badge?

- [ ] A. Your work is kept for a year
- [x] **B. You lose access to your work and must start over** ✅
- [ ] C. The badge is awarded automatically
- [ ] D. You are moved to another org

**Answer:** B

> [!TIP]
>
> **Why:** The playground is time-limited. After it expires and a short grace period passes, the org is removed and you must start over.

### Question 10

Which model is selected for the Welcome Guest template?

- [x] **A. GPT 4 Omni Mini** ✅
- [ ] B. Claude
- [ ] C. Gemini
- [ ] D. Einstein Discovery

**Answer:** A

> [!TIP]
>
> **Why:** The project instructs you to select GPT 4 Omni Mini under Models.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Sales Email Prompt Templates](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-a-sales-email-prompt-template/get-started-with-sales-email-prompt-templates)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Sales Email Prompt Template**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
