# Connect Agents to Messaging Channels

> [!NOTE]
>
> Section 3 of 4 · Module [Agentforce Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels) · original page: [Connect Agents to Messaging Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/connect-agents-to-messaging-channels-enhanced-chat-whatsapp-and-sms)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce lets a business deploy a single agent ("one brain") across several messaging channels (Enhanced Chat v2, WhatsApp, SMS and voice-enabled digital channels) while tuning the experience for each channel. It covers what each channel does best, the design rules for mobile-first channels (WhatsApp and SMS), where Agentforce Voice now appears, and why branding and a no-amnesia handoff to a human matter. It also gives a seller discovery question for choosing channels.

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **2️⃣ Connect Agents to Lightning Experience and Email**](../02-connect-agents-to-lightning-experience-and-email/README.md) · [↪️ Next **4️⃣ Route Conversations Using Partner Telephony Solutions**](../04-route-conversations-using-partner-telephony-solutions/README.md)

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

### 1. Enhanced Chat v2: the interactive web experience

- Deploy agents through Enhanced Chat v2 on branded websites or portals for a rich, visual service experience.
- Visual engagement: agents can go beyond text by surfacing Custom Lightning Components in the chat window, such as list pickers, carousels, or whole interactive apps like loan calculators.
- Guided conversations: suited to novice users who need clear help menus and buttons to move through complex processes.
- Authenticated actions: with credential-based user verification in Enhanced Chat v2, agents can act in the context of the verified user, for example looking up or canceling orders, without the customer leaving the chat window.

### 2. WhatsApp: the global mobile powerhouse

- For many global customers WhatsApp is the primary channel for life and business.
- Channel optimization: use short, punchy responses rather than long paragraphs, to suit the mobile-first nature of the app.
- Proof point: iFood achieved a 2.7% conversion rate on cold leads via WhatsApp, which is 5x to 7x higher than their human reps.

### 3. SMS: asynchronous convenience

- SMS lets customers have natural conversations for quick resolutions without needing a data connection or an app download.
- Best for status updates, appointment reminders, and quick Q&A that fits the customer's schedule.
- Design constraint: SMS messages are character-limited and asynchronous, so design agents to send short, focused messages with a single call to action per turn.

### 4. Voice-enabled digital channels

- Agentforce Voice is not only a phone product. It is expanding into every channel customers use.
- Voice for Web Chat (GA): voice is embedded in Enhanced Chat v2, so customers can switch between speaking and typing in the same conversation without losing context.
- Voice on Mobile Consumer Apps (GA): real-time voice is embedded natively in iOS, Android and React apps through the Agentforce Mobile SDK, so customers get help without leaving the app.
- WhatsApp Voice Notes (GA): customers send voice notes in WhatsApp threads, with multilingual support and auto-language detection. The agent responds and acts in the same thread. It is fully asynchronous, with no hold times.
- Voice on Employee Mobile Apps (GA H2): built into the Salesforce Mobile App and Field Service Mobile, giving employees hands-free interaction with agents on the go.

### 5. The Sous Chef effect: branding and handoffs

- The agent acts as a 24/7 brand ambassador on messaging channels.
- Brand DNA: like Williams-Sonoma's Sous Chef agent, an agent should use a specific tone and rich imagery that reflects the brand's personality.
- No-amnesia handoff: when the AI agent escalates to a human, the rep receives the full transcript and context, so the customer never has to repeat themselves.
- Seller strategy: ask the prospect, "Walk me through a customer journey. Where do they get frustrated today?" Use the answer to map which channel (web, WhatsApp or SMS) gives the fastest path to ROI.
- Next: the following unit covers Agentforce Voice on the phone, which replaces rigid IVRs. Phone handles 71% of all inbound traffic.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enhanced Chat v2 | The web messaging channel for branded websites and portals. It supports rich visuals, Custom Lightning Components, credential-based user verification and embedded voice. |
| Credential-based user verification | Verifies the user in Enhanced Chat v2 so the agent can take actions as that verified user, such as looking up or canceling orders. |
| Custom Lightning Components (in chat) | Rich UI elements such as list pickers, carousels or loan calculators that an agent can show inside the chat window. |
| WhatsApp | A global mobile-first messaging channel where agents should use short, punchy responses. |
| SMS | A character-limited, asynchronous text channel that needs no data connection or app. It suits reminders, status updates and quick Q&A. |
| Agentforce Voice | Voice capability that is expanding beyond phone into web chat, mobile apps, WhatsApp voice notes and employee mobile apps. |
| Agentforce Mobile SDK | The SDK used to embed real-time voice natively in iOS, Android and React apps. |
| No-amnesia handoff | Escalation to a human rep that passes the full transcript and context, so the customer does not repeat themselves. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the channels: Enhanced Chat v2, WhatsApp, SMS and voice-enabled digital channels.
- [ ] Explain what Enhanced Chat v2 adds: Custom Lightning Components, guided help menus and buttons, and credential-based verification.
- [ ] State the WhatsApp rule: short, punchy, mobile-first responses.
- [ ] State the SMS rule: character-limited and asynchronous, so use short messages with one call to action per turn.
- [ ] List the four voice-enabled channels and their status (three GA, Employee Mobile Apps GA H2).
- [ ] Recall the iFood result: 2.7% conversion on cold leads, 5x to 7x higher than human reps.
- [ ] Explain the no-amnesia handoff and the Sous Chef brand DNA idea.
- [ ] Recall the seller discovery question.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A retail customer wants to deploy an Agentforce agent on WhatsApp to handle order status inquiries. Which design principle should guide how the agent formats its responses on that channel?

- [ ] A. Mirror the same response format used by the Lightning Experience agent so customers get a consistent brand experience.
- [ ] B. Use rich HTML formatting with embedded images and clickable CTAs to match what customers expect from a retail brand app.
- [x] **C. Optimize for mobile-first conventions: short messages and plain text—aligned with how customers naturally communicate on WhatsApp.** ✅
- [ ] D. Default to the same tone and format as the email agent to reduce configuration overhead and reuse existing templates.

**Answer:** C

> [!TIP]
>
> **Why:** WhatsApp is mobile-first, so agents should use short, punchy responses. Copying other channels' formats, such as Lightning, rich HTML or email, ignores how customers use WhatsApp.

### Question 2

A customer wants to deploy an Agentforce agent on SMS to send appointment reminders and handle simple reschedule requests. Which characteristic of SMS should most influence how the agent is designed?

- [ ] A. SMS supports rich media like carousels and quick-reply buttons, so the agent should use structured response templates for all interactions.
- [ ] B. SMS messages have no character limits, so the agent can provide full conversational context in a single message without truncation.
- [ ] C. SMS is synchronous like voice, so the agent should be designed to hold the conversation open until the customer replies within 30 seconds.
- [x] **D. SMS is character-limited and asynchronous, so the agent should use short, clear messages with a single call to action per turn.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** SMS is character-limited and asynchronous, so messages should be short and focused, with one call to action per turn. The other options state wrong SMS traits: rich media, no limits and synchronous behavior.

### Question 3

Which Enhanced Chat v2 capability lets an agent surface list pickers, carousels or a loan calculator in the chat window?

- [x] **A. Custom Lightning Components** ✅
- [ ] B. WhatsApp voice notes
- [ ] C. Character-limited templates
- [ ] D. Agentforce Mobile SDK

**Answer:** A

> [!TIP]
>
> **Why:** Enhanced Chat v2 agents can surface Custom Lightning Components for visual engagement. The other options relate to other channels or features.

### Question 4

What does credential-based user verification in Enhanced Chat v2 enable?

- [x] **A. Agents can take actions such as looking up or canceling orders as the verified user, without the customer leaving the chat.** ✅
- [ ] B. Agents can send unlimited SMS messages.
- [ ] C. Customers can skip the human handoff.
- [ ] D. Agents can only answer general questions.

**Answer:** A

> [!TIP]
>
> **Why:** Verification lets the agent act in the context of the verified user within the chat window.

### Question 5

Which are good uses of SMS for an agent? (Select all that apply.)

- [x] **A. Status updates** ✅
- [x] **B. Appointment reminders** ✅
- [ ] C. Interactive loan calculator apps
- [x] **D. Quick Q&A that fits the customer's schedule** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** SMS suits status updates, reminders and quick Q&A. Interactive apps like loan calculators belong in Enhanced Chat v2 through Custom Lightning Components.

### Question 6

Which voice channel lets customers switch between speaking and typing in the same conversation without losing context?

- [x] **A. Voice for Web Chat in Enhanced Chat v2** ✅
- [ ] B. Voice on Employee Mobile Apps
- [ ] C. WhatsApp Voice Notes
- [ ] D. SMS

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Voice is embedded directly in Enhanced Chat v2, so customers can move between voice and typing in one conversation.

### Question 7

Which statements about WhatsApp Voice Notes are true? (Select all that apply.)

- [x] **A. They support multilingual use and auto-language detection.** ✅
- [x] **B. The agent responds and acts in the same conversation thread.** ✅
- [x] **C. They are fully asynchronous, with no hold times.** ✅
- [ ] D. They require customers to download a separate voice app.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Voice notes happen inside WhatsApp threads and are asynchronous. No separate app is needed.

### Question 8

What is the 'no-amnesia handoff'?

- [ ] A. The agent forgets the conversation after escalating.
- [x] **B. The human rep receives the full transcript and context when the AI agent escalates, so the customer does not repeat themselves.** ✅
- [ ] C. The agent refuses to escalate to humans.
- [ ] D. The customer must re-verify and restate the issue.

**Answer:** B

> [!TIP]
>
> **Why:** A good escalation passes the full transcript and context to the human rep.

### Question 9

Which question does the unit suggest a seller ask to choose channels?

- [ ] A. How many agents do you have?
- [x] **B. Walk me through a customer journey. Where do they get frustrated today?** ✅
- [ ] C. Which cloud do you use?
- [ ] D. What is your SMS character budget?

**Answer:** B

> [!TIP]
>
> **Why:** Mapping customer frustration points shows which channel (web, WhatsApp or SMS) gives the fastest path to ROI.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | A |
| 4 | A |
| 5 | A, B, D |
| 6 | A |
| 7 | A, B, C |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Connect Agents to Messaging Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/connect-agents-to-messaging-channels-enhanced-chat-whatsapp-and-sms)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **2️⃣ Connect Agents to Lightning Experience and Email**](../02-connect-agents-to-lightning-experience-and-email/README.md) · [↪️ Next **4️⃣ Route Conversations Using Partner Telephony Solutions**](../04-route-conversations-using-partner-telephony-solutions/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
