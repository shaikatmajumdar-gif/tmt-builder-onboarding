# Enhance End-User Experience

> [!NOTE]
>
> Section 3 of 4 · Module [Set Up Agentforce 360 Essential Features](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features) · original page: [Enhance End-User Experience](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/enhance-end-user-experience)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to move an Agentforce agent from "working" to "winning" by shaping the end-user experience (UX). It covers tailoring the agent to each channel (WhatsApp, web chat, voice, email), tuning Agentforce Voice, adding rich content such as list pickers and custom LWC, keeping the agent on-brand, handing off to a human without losing context, deploying and authenticating, and troubleshooting common UX pitfalls. It closes with a seller conversation framework: Assess, Map, Differentiate. The takeaway is that functionality makes the agent work, and UX makes the customer stay.

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **2️⃣ Complete the Initial Agentforce 360 Setup**](../02-complete-the-initial-agentforce-360-setup/README.md) · [↪️ Next **4️⃣ Customize Agentforce Based on Customer Needs**](../04-customize-agentforce-based-on-customer-needs/README.md)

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

### 1. Channel strategy: meet users where they are

- Agents behave differently depending on the channel. You can't copy-paste a web strategy to WhatsApp.
- WhatsApp: mobile-first, with short, punchy responses and no long paragraphs.
- Web chat: rich media. Use images, carousels, and interactive buttons.
- Voice: natural flow, with a focus on interruption handling (the agent stops speaking when the customer interrupts).
- Email: structured, professional tone with clear calls to action.

### 2. Voice excellence

- Agentforce Voice (now GA) is a conversation, not just text-to-speech.
- The #1 feature that makes a voice agent feel human is interruption handling. If a customer says "Wait, stop," the agent stops immediately.
- Speed 0.95 is recommended for clarity.
- Similarity 0.8 maintains brand voice consistency.
- Stability 0.85 prevents robotic variation.
- A pronunciation dictionary teaches the agent to say unique product names correctly.

### 3. Rich content in digital chat

- Agentforce enhances digital chat with Custom Lightning Components.
- List pickers make selecting options easy.
- Buttons and quick replies speed up navigation.
- Images and videos support troubleshooting or product showcases.
- Custom LWC can surface entire interactive apps, such as a seat selector or loan calculator, directly in the chat.

### 4. Brand consistency (the Sous Chef effect)

- The agent is an extension of the brand.
- Williams-Sonoma's Sous Chef agent uses a specific tone, rich images of cookware, and dynamic forms to guide the user, so it feels like Williams-Sonoma and not a robot.
- Tone: match your marketing voice (professional or playful).
- Voice selection: choose a voice that fits the customer's brand personality.
- Visuals: make sure all rich content aligns with brand color palettes.

### 5. Multi-modal handoff

- The most critical UX moment is the transfer to a human.
- No-Amnesia Promise: when an agent escalates, the rep receives the full transcript.
- Bad UX: "Please repeat your problem."
- Agentforce UX: "I see you've been discussing a refund for order #123. Let me help you finish that."

### 6. Deployment and authentication

- Web deployment (Embedded Service): in Setup, search for and select Service, then Messaging, then Messaging for In-App and Web. Publish via Experience Cloud.
- Plan authentication early. Guest users and authenticated users need different setups. If access is locked down too much, guests can't use the bot.
- Employee deployment options: Slack (direct workplace integration), the mobile app (for field teams on the go), and BaseCamp (internal Experience Cloud portals).

### 7. Troubleshooting common UX pitfalls

- Inconsistency: the agent is fun on the web but robotic on WhatsApp. Fix it by harmonizing system instructions across channels.
- Context loss: mobile users lose context when switching pages. Fix it by testing navigation scenarios on mobile devices (iOS and Android) during QA.
- Hallucinations: the agent makes up answers. Fix it by checking the grounding and making sure the knowledge base is accurate.

### 8. Seller takeaways: the UX conversation

- Assess: "Which channels matter most to your users?"
- Map: "Walk me through a user journey. Where do they get frustrated today?"
- Differentiate: "How do we make this agent sound like your brand?"
- Bottom line: functionality makes the agent work, and UX makes the customer stay. You're selling a brand ambassador that works 24/7.
- Next step: customize the standard patterns to each customer's data, processes, and culture.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Interruption handling | The ability of a voice agent to stop speaking immediately when the customer interrupts. It is the #1 feature that makes a voice agent feel human. |
| Speed (voice setting) | Voice pace. 0.95 is recommended for clarity. |
| Similarity (voice setting) | Keeps the voice consistent with the brand voice. Recommended value is 0.8. |
| Stability (voice setting) | Prevents robotic variation in the voice. Recommended value is 0.85. |
| Pronunciation dictionary | A voice customization that teaches the agent to say unique product names correctly. |
| Custom LWC | A custom Lightning Web Component that surfaces an interactive app, such as a seat selector or loan calculator, inside the chat. |
| No-Amnesia Promise | When an agent escalates, the human rep receives the full transcript, so the customer doesn't have to repeat themselves. |
| Embedded Service | The web deployment option, set up in Setup under Service > Messaging > Messaging for In-App and Web and published via Experience Cloud. |
| BaseCamp | An internal Experience Cloud portal used as an employee deployment channel. |
| Grounding | Anchoring the agent's answers in accurate knowledge. Checking it is the fix for hallucinations. |
| Sous Chef effect | The Williams-Sonoma example of a brand-aligned agent with a specific tone, rich cookware images, and dynamic forms. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A retail customer is deploying an Agentforce agent across WhatsApp, web chat, and voice channels. They want to ensure the agent feels natural and aligned with their brand across all touchpoints. Which approach best tailors the user experience?

- [ ] A. Use identical system instructions across all channels to maintain consistency, then adjust the voice speed to 0.95 and enable interruption handling for the voice channel.
- [x] **B. Optimize each channel independently: short responses for WhatsApp, rich media and interactive buttons for web chat, and configure interruption handling with pronunciation customization for voice.** ✅
- [ ] C. Deploy Custom Lightning Components across all channels including WhatsApp and voice to provide interactive forms, images, and dynamic seat selectors for consistent branding.
- [ ] D. Configure the Einstein Trust Layer with Zero Data Retention and ensure all channels use the same voice selection settings to create a unified brand personality.

**Answer:** B

> [!TIP]
>
> **Why:** Agents behave differently per channel, so each one needs its own optimization: short replies for mobile-first WhatsApp, rich media and buttons for web chat, and interruption handling plus a pronunciation dictionary for voice. The first option uses identical instructions everywhere and ignores channel differences. Rich components can't be used on WhatsApp or voice, which rules out the third. The Trust Layer and a shared voice setting don't address channel-specific UX.

### Question 2

According to the unit, which feature is the #1 thing that makes a voice agent feel human?

- [ ] A. A larger pronunciation dictionary
- [x] **B. Handling interruptions so the agent stops speaking when the customer says "Wait, stop"** ✅
- [ ] C. Sending carousels during the call
- [ ] D. Speaking as fast as possible

**Answer:** B

> [!TIP]
>
> **Why:** Interruption handling creates natural flow. The other options are either not stated as the top feature or don't apply to voice (carousels are visual).

### Question 3

Which voice setting is meant to prevent robotic variation, and what value is recommended?

- [ ] A. Speed, 0.95
- [ ] B. Similarity, 0.8
- [x] **C. Stability, 0.85** ✅
- [ ] D. Pronunciation, 0.5

**Answer:** C

> [!TIP]
>
> **Why:** Stability at 0.85 prevents robotic variation. Speed 0.95 is for clarity, and Similarity 0.8 maintains brand voice consistency. Pronunciation is a dictionary, not a numeric setting.

### Question 4

Which of the following are rich content capabilities for digital chat in Agentforce? (Select all that apply.)

- [x] **A. List pickers** ✅
- [x] **B. Custom LWC such as a loan calculator** ✅
- [x] **C. Buttons and quick replies** ✅
- [ ] D. Interruption handling

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Digital chat can show list pickers, buttons and quick replies, images and videos, and custom LWC. Interruption handling is a voice feature, not rich chat content.

### Question 5

What does the "No-Amnesia Promise" mean in a multi-modal handoff?

- [ ] A. The agent deletes the transcript after escalation.
- [x] **B. The human rep receives the full transcript when the agent escalates.** ✅
- [ ] C. The customer must re-authenticate after every transfer.
- [ ] D. The agent never escalates to a human.

**Answer:** B

> [!TIP]
>
> **Why:** The rep gets the full transcript, so they can say something like "I see you've been discussing a refund for order #123" instead of "Please repeat your problem."

### Question 6

Which is the correct setup path for web deployment via Embedded Service?

- [x] **A. Setup > Service > Messaging > Messaging for In-App and Web, then publish via Experience Cloud** ✅
- [ ] B. Setup > Flows > Embedded Service, then publish via Slack
- [ ] C. Setup > Einstein > Voice, then publish via BaseCamp
- [ ] D. Setup > Users > Guest Profiles, then publish via the mobile app

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to search for Service in Setup, select Messaging, then Messaging for In-App and Web, and publish via Experience Cloud.

### Question 7

What is the main authentication risk to plan for early when deploying a web agent?

- [ ] A. Authenticated users can't see images.
- [x] **B. If access is locked down too much, guest users can't use the bot.** ✅
- [ ] C. Guest users automatically get full record access.
- [ ] D. Authentication only matters for voice.

**Answer:** B

> [!TIP]
>
> **Why:** Guest and authenticated users require different setups, and overly restrictive settings block guests from the bot.

### Question 8

An agent is playful on the web but sounds robotic on WhatsApp. What is the recommended fix?

- [x] **A. Harmonize system instructions across channels** ✅
- [ ] B. Disable WhatsApp
- [ ] C. Increase voice speed to 1.5
- [ ] D. Add more Custom LWC to WhatsApp

**Answer:** A

> [!TIP]
>
> **Why:** Inconsistency across channels is fixed by harmonizing the system instructions. Voice speed and LWC don't address tone consistency.

### Question 9

An agent makes up answers that aren't in the company's content. What should you check first?

- [ ] A. The pronunciation dictionary
- [x] **B. The grounding and the accuracy of the knowledge base** ✅
- [ ] C. The voice stability value
- [ ] D. The brand color palette

**Answer:** B

> [!TIP]
>
> **Why:** Hallucinations are addressed by checking grounding and making sure the knowledge base is accurate.

### Question 10

Which are employee deployment options named in this unit? (Select all that apply.)

- [x] **A. Slack** ✅
- [x] **B. Mobile app** ✅
- [x] **C. BaseCamp** ✅
- [ ] D. WhatsApp for customers

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Employee deployments include Slack, the mobile app for field teams, and BaseCamp (internal Experience Cloud portals). WhatsApp is a customer channel in this unit.

### Question 11

In the seller UX conversation framework, what does the "Map" step involve?

- [ ] A. Asking which channels matter most
- [x] **B. Walking through a user journey to find where users get frustrated today** ✅
- [ ] C. Choosing a brand voice
- [ ] D. Publishing the agent via Experience Cloud

**Answer:** B

> [!TIP]
>
> **Why:** Assess asks about channels, Map walks through the user journey and frustrations, and Differentiate makes the agent sound like the brand.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | A, B, C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enhance End-User Experience](https://trailhead.salesforce.com/content/employee/modules/set-up-agentforce-essential-features/enhance-end-user-experience)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Agentforce 360 Essential Features**](../README.md) · [⬅️ Previous **2️⃣ Complete the Initial Agentforce 360 Setup**](../02-complete-the-initial-agentforce-360-setup/README.md) · [↪️ Next **4️⃣ Customize Agentforce Based on Customer Needs**](../04-customize-agentforce-based-on-customer-needs/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
