# Add a Flow to Your Prompt Template

> [!NOTE]
>
> Section 2 of 2 · Project [Quick Start: Create a Prompt Builder Flex Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template) · original page: [Add a Flow to Your Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/add-a-flow-to-your-prompt-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit, you extend the `New Guest Newsletter` prompt template for Coral Cloud Resorts by adding a Template-Triggered Prompt Flow. The flow uses a Get Records element to retrieve all `Experience` records, a Loop element to step through them, and an Add Prompt Instructions element to format each experience's name, location and description and pass that text to Prompt Builder. You then activate the flow, replace the individual Experience merge fields in the prompt template with the flow resource, save a new version, preview the result with a reservation and an experience, and activate the template. The project takes about 15 minutes and must be done in a Prompt Builder-Copilot-AI Service Playground, which expires. A challenge worth 100 points checks your work.

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [⬅️ Previous **1️⃣ Build a Flex Prompt Template**](../01-build-a-flex-prompt-template/README.md)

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

### 1. Create a Template-Triggered Prompt Flow

- Open the App Launcher, search for `auto`, and select Automation. In the Flows panel click New.
- In Search automations, enter `prompt` and select Template-Triggered Prompt Flow.
- Leave the input type as Manual Inputs.
- Reason for the flow: guests may have more than one event during their stay, so the flow gathers all the experiences to include in the newsletter.

### 2. Add a Get Records element

- Click Add element between Start and End, then choose Get Records to retrieve experiences and store them in a collection.
- Label: `Guest Experience`. API Name: `Guest_Experience`. Description: `Get all experience data`.
- Object: `Experience`.
- Condition Requirements: None - Get All Experience Records.
- Sort Order: Not Sorted. How Many Records to Store: All records.
- Save the flow with Flow Label `Get Experience Newsletter Data`, API Name `Get_Experience_Newsletter_Data` and Description `Filter all guest experience data to return to guests.`

### 3. Add a Loop element

- All experiences are stored in a collection, so add a Loop element after Get Records to look at each item individually.
- Label: `Loop Experiences`. API Name: `Loop_Experiences`. Description: `Loop through the collection of guest experiences`.
- Collection Variable: Experiences from Guest Experience. Then click Save.

### 4. Add Prompt Instructions and activate

- Template-triggered flows can create prompt instructions. These gather data and text in Flow Builder and pass them to Prompt Builder.
- Add the Add Prompt Instructions element in the For Each path of the Loop element.
- Label: `Send Experience Details to the Prompt Template`. API Name: `Send_Experience_Details_to_the_Prompt_Template`. Description: `Add all qualifying experience details to the prompt instructions`.
- The Prompt Instructions text uses the loop variable fields `Name`, `Location__c` and `Description__c`. See the code example.
- Click Save, then Activate. The flow must be active to be used in Prompt Builder.

### 5. Add the flow to the prompt template

- Exit Flow Builder, go to Setup, enter `prompt` in Quick Find and click Prompt Builder. Open the `New Guest Newsletter` template. Refresh the page if Prompt Builder was already open.
- Delete the old merge-field text for Experience Name, Experience Location and Experience Details (`Input:Experience.Name`, `Input:Experience.Location__c`, `Input:Experience.Description__c`).
- Click Insert Resource and select Flows > Get Experience Newsletter Data. This inserts `Flow:Get_Experience_Newsletter_Data` after the line introducing the experiences.
- Click Save As, then Save as a New Version.
- The prompt still uses reservation merge fields such as `Input:Reservation.External_Guest__r.First_Name__c`, `Input:Reservation.Check_in_Date__c`, `Input:Reservation.Check_out_Date__c` and `Input:Reservation.Room_Type__c`.

### 6. Test the prompt

- In the Reservation field, type `er` and select any reservation.
- In the Experience field, type `Family` and select Family Karaoke Night.
- Click Preview. The output now includes the yoga experience as well as the karaoke night, because the flow returns all experiences.
- Click Activate to activate the prompt template version.
- Resource: Salesforce Help, How Users Work with a Prompt Template.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Template-Triggered Prompt Flow | A flow type in Flow Builder that a prompt template can call. It can build prompt instructions to send data and text to Prompt Builder. |
| Get Records | A flow element that retrieves records of an object and stores them in a collection variable. |
| Loop | A flow element that goes through each item of a collection one at a time via its For Each path. |
| Add Prompt Instructions | A flow element, available in template-triggered flows, that formats text and data and passes it to the prompt template. |
| Insert Resource | The Prompt Builder button used to insert merge fields, flows and other resources into a prompt template. |
| Save as a New Version | A Prompt Builder option that saves your template changes as a new version of the template. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Prompt Instructions text in the flow

```text
(Experience Name: {!Loop_Experiences.Name},
 Experience Location:{!Loop_Experiences.Location__c} ,
 Experience Details: {!Loop_Experiences.Description__c})
```

### Flow resource in the prompt template

```text
Include a bulleted list of the experiences available during the guests stay, including the description and the locations. The experiences are as follows:

Flow:Get_Experience_Newsletter_Data
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which flow type do you create to supply data to a prompt template in this project?

- [ ] A. Screen Flow
- [x] **B. Template-Triggered Prompt Flow** ✅
- [ ] C. Record-Triggered Flow
- [ ] D. Schedule-Triggered Flow

**Answer:** B

> [!TIP]
>
> **Why:** A Template-Triggered Prompt Flow can be called from a prompt template and can use the Add Prompt Instructions element. The other types don't integrate with Prompt Builder this way.

### Question 2

Which element retrieves all Experience records and stores them in a collection?

- [x] **A. Get Records** ✅
- [ ] B. Loop
- [ ] C. Add Prompt Instructions
- [ ] D. Assignment

**Answer:** A

> [!TIP]
>
> **Why:** Get Records, with Object set to Experience and all records stored, creates the collection. Loop only iterates over it.

### Question 3

Which Get Records Condition Requirements setting is used?

- [ ] A. All Conditions Are Met (AND)
- [ ] B. Any Condition Is Met (OR)
- [x] **C. None - Get All Experience Records** ✅
- [ ] D. Custom Condition Logic Is Met

**Answer:** C

> [!TIP]
>
> **Why:** The newsletter uses every experience, so no filter condition is applied.

### Question 4

What is the Collection Variable for the Loop element?

- [ ] A. Reservation from Start
- [x] **B. Experiences from Guest Experience** ✅
- [ ] C. Loop_Experiences
- [ ] D. Experience Name

**Answer:** B

> [!TIP]
>
> **Why:** The Loop iterates over the collection output by the Get Records element `Guest_Experience`.

### Question 5

Where do you add the Add Prompt Instructions element?

- [ ] A. Between Start and the Get Records element
- [ ] B. After the End element
- [x] **C. In the For Each path of the Loop element** ✅
- [ ] D. In the Prompt Builder editor

**Answer:** C

> [!TIP]
>
> **Why:** It must run once per experience, so it goes in the For Each path of the Loop.

### Question 6

Which steps are required before the flow can be used in Prompt Builder?

- [x] **A. Save the flow** ✅
- [x] **B. Activate the flow** ✅
- [ ] C. Delete the Loop element
- [ ] D. Create a new Experience object

**Answer:** A, B

> [!TIP]
>
> **Why:** Click Save, then Activate. The flow must be active to appear as a resource in Prompt Builder.

### Question 7

How do you put the flow into the prompt template?

- [ ] A. Type the flow's label into the template
- [x] **B. Click Insert Resource and select Flows > Get Experience Newsletter Data** ✅
- [ ] C. Copy the Flow ID into the Reservation field
- [ ] D. Use the Experience merge field

**Answer:** B

> [!TIP]
>
> **Why:** Insert Resource > Flows adds `Flow:Get_Experience_Newsletter_Data` to the template.

### Question 8

What text do you delete from the template before inserting the flow?

- [ ] A. The reservation check-in and check-out details
- [x] **B. The Experience Name, Location and Details merge fields** ✅
- [ ] C. The instructions about call to action
- [ ] D. The introduction of the Director of Fun

**Answer:** B

> [!TIP]
>
> **Why:** The flow replaces the single-experience merge fields (`Input:Experience.Name`, `Input:Experience.Location__c`, `Input:Experience.Description__c`).

### Question 9

After testing with Family Karaoke Night, what does the preview show?

- [ ] A. Only the karaoke night
- [ ] B. Only the yoga experience
- [x] **C. Both the yoga experience and the karaoke night** ✅
- [ ] D. No experiences

**Answer:** C

> [!TIP]
>
> **Why:** The flow returns all experiences, so the output includes more than the one selected experience.

### Question 10

After you edit the template, how do you save your changes?

- [x] **A. Save As, then Save as a New Version** ✅
- [ ] B. Delete the template and recreate it
- [ ] C. Only close the browser
- [ ] D. Export as CSV

**Answer:** A

> [!TIP]
>
> **Why:** The project uses Save As > Save as a New Version, then Activate after testing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | C |
| 6 | A, B |
| 7 | B |
| 8 | B |
| 9 | C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Add a Flow to Your Prompt Template](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-prompt-builder-flex-template/add-a-flow-to-your-prompt-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Quick Start: Create a Prompt Builder Flex Template**](../README.md) · [⬅️ Previous **1️⃣ Build a Flex Prompt Template**](../01-build-a-flex-prompt-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
