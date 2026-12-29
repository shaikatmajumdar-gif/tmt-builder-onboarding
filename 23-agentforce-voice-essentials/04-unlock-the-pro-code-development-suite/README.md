# Unlock the Pro-Code Development Suite

> [!NOTE]
>
> Section 4 of 4 · Module [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials) · original page: [Unlock the Pro-Code Development Suite](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/unlock-the-pro-code-development-suite)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the pro-code development suite for Agentforce Voice. With the shift to Headless 360, developers can build, test and orchestrate Agentforce Voice agents outside the Salesforce UI, in their own local environments. The unit covers four things. Agentforce Labs is an experimental playground. The Agent API with custom connections handles headless channel deployment. Agentforce Vibes 2.0 offers intent-driven development in VS Code, including control of voice personality and brand tone. ADLC skills turn coding agents such as Claude Code or Cursor into Agentforce experts. Learning objectives: identify the pro-code tools for building and extending Agentforce Voice agents, and explain how developers can deploy and test agents outside the Salesforce UI.

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **3️⃣ Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows**](../03-analyze-industry-needs-to-determine-voice-use-cases-and-conv/README.md)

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

### 1. Why a pro-code suite

- Building an Agentforce Voice agent used to mean staying inside a specific UI. The shift to Headless 360 means customers can build, test and orchestrate Agentforce Voice agents anywhere.
- The pro-code suite helps developers who want to stay in their local environment.

### 2. Agentforce Labs: the experimental playground

- Agentforce Labs is a live, experimental environment where developers ship prototypes with zero setup or gating.
- Customers can build headless agents right away using their own APIs and scripts.
- Technical teams can validate real use cases across systems without waiting for a sandbox. The unit describes it as a sandbox without the walls, designed for pure exploration.

### 3. Agent API and custom connections: headless channel deployment

- The Agent API provides secure, programmatic communication between any external web client and an Agentforce Voice agent. It is for developers building outside the standard channel lineup.
- Metadata-based custom connections let developers define the structured response formats their client supports.
- The agent returns JSON conforming to those schemas. UI components such as carousels, cards, forms or pickers then render natively in any external environment.
- It is the pro-code complement to the low-code channel setup in the Agentforce Deployment Channels badge. It gives maximum flexibility for embedding Agentforce into proprietary portals or enterprise apps.

### 4. Agentforce Vibes 2.0: intent-driven development

- Agentforce Vibes 2.0 is now available. It turns VS Code into a provider-agnostic workspace for Agentforce Voice developers.
- It orchestrates multi-agent swarms across Claude Sonnet, Claude Opus and GPT-5 for complex, cross-functional tasks.
- It is an enterprise vibe coding tool backed by the entire Salesforce Metadata Catalog, not just a coding chatbot.
- Voice personality and brand tone: from a local IDE, without opening the Salesforce UI, developers can define the agent's personality, tone and speaking style so interactions reflect the brand identity.

### 5. ADLC skills for coding agents

- These open-source skills make coding agents such as Claude Code or Cursor into Agentforce Voice and Salesforce experts.
- They help coding agents build, test and observe Agentforce agents directly from any local IDE.
- They require no Salesforce login.
- Three core skills (develop, test and observe) manage the entire lifecycle.
- Developers can move 10x faster using local tools with enterprise safety built in.

### 6. Choosing the right tool

- Call an agent from an external app and get structured JSON: Agent API with metadata-based custom connections.
- Define voice personality, tone and speaking style from a local IDE: Agentforce Vibes 2.0.
- Prototype headless agents with no setup or gating: Agentforce Labs.
- Let a coding agent build, test and observe agents without a Salesforce login: ADLC skills (develop, test, observe).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Headless 360 | The shift that lets customers build, test and orchestrate Agentforce Voice agents anywhere, not only inside a specific Salesforce UI. |
| Agentforce Labs | A live, experimental playground for shipping prototypes of headless agents with zero setup or gating, using your own APIs and scripts. |
| Agent API | An API providing secure, programmatic communication between any external web client and an Agentforce Voice agent. |
| Custom connections | Metadata-based definitions of the structured response formats a client supports, so the agent returns matching JSON. |
| Agentforce Vibes 2.0 | An enterprise vibe coding tool that turns VS Code into a provider-agnostic workspace, with multi-agent swarms and the Salesforce Metadata Catalog behind it. |
| ADLC skills | Open-source skills (develop, test, observe) that let coding agents like Claude Code or Cursor build, test and observe Agentforce agents from a local IDE with no Salesforce login. |
| Salesforce Metadata Catalog | The metadata resource that backs Agentforce Vibes 2.0. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Headless 360 changes where Agentforce Voice agents can be built and tested.
- [ ] Describe Agentforce Labs: no setup or gating, headless agents with your own APIs and scripts.
- [ ] Explain how the Agent API and metadata-based custom connections return structured JSON to external clients.
- [ ] Describe Agentforce Vibes 2.0: VS Code, provider-agnostic, multi-agent swarms (Claude Sonnet, Claude Opus, GPT-5), Metadata Catalog.
- [ ] State that Vibes 2.0 defines voice personality, tone and speaking style from a local IDE.
- [ ] Name the three ADLC skills (develop, test, observe) and state that they need no Salesforce login.
- [ ] Match each scenario to the right tool.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A developer wants to invoke an Agentforce Voice agent from a custom mobile app without using any Salesforce UI. They need the agent to return structured JSON responses. Which capability enables this without requiring setup or gating?

- [ ] A. Agentforce Vibes 2.0, which lets developers define agent personality and tone from a local IDE
- [ ] B. ADLC Skills, which package reusable agent actions that can be invoked from any VS Code workspace
- [ ] C. Agentforce Studio Script view, which exposes the agent's raw configuration as a callable API endpoint
- [x] **D. The Agent API with metadata-based structured response formats, which enables headless agent deployment from any external app without setup or gating** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Agent API gives secure programmatic communication between an external client and the agent. Metadata-based custom connections define the structured formats, and the agent returns conforming JSON. Vibes 2.0 handles personality and tone, ADLC skills are for coding agents to develop, test and observe, and a Script view as an API endpoint is not described.

### Question 2

A developer wants to define the personality, tone, and speaking style of an Agentforce Voice agent to match their brand identity—and wants to do this entirely from their local IDE without opening the Salesforce UI. Which tool enables this?

- [ ] A. The Agent API, which accepts a voice configuration payload at runtime to override the default ElevenLabs voice profile
- [ ] B. ADLC Skills, which include a voice persona template that can be configured in the Agentforce Studio UI
- [ ] C. The Agentforce Builder Canvas view, which exposes a brand voice editor accessible from any browser
- [x] **D. Agentforce Vibes 2.0, which lets developers define agent personality, tone, and speaking style directly from a local IDE** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Agentforce Vibes 2.0 gives developers direct control over voice personality, tone and speaking style from a local IDE. The other options describe features that the unit does not mention, and some of them rely on a UI.

### Question 3

What does Agentforce Labs offer developers?

- [x] **A. A live experimental environment to ship prototypes with zero setup or gating** ✅
- [ ] B. A required sandbox approval workflow
- [ ] C. A low-code channel setup wizard
- [ ] D. A VS Code extension for multi-agent swarms

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce Labs is an experimental playground with no setup or gating, so teams can validate use cases without waiting for a sandbox. Multi-agent swarms in VS Code belong to Vibes 2.0.

### Question 4

How do carousels, cards, forms or pickers render natively in an external client using the Agent API?

- [ ] A. The client downloads Lightning components from the org
- [x] **B. Custom connections define the supported response formats, and the agent returns JSON conforming to those schemas** ✅
- [ ] C. The agent returns plain audio only
- [ ] D. Agentforce Labs converts the response into HTML

**Answer:** B

> [!TIP]
>
> **Why:** Metadata-based custom connections declare the structured formats the client supports. The agent responds with JSON matching them, and the client renders the components natively.

### Question 5

Which models can Agentforce Vibes 2.0 use to orchestrate multi-agent swarms?

- [x] **A. Claude Sonnet, Claude Opus and GPT-5** ✅
- [ ] B. Only a single Salesforce-hosted model
- [ ] C. Only GPT-5
- [ ] D. Claude Code and Cursor

**Answer:** A

> [!TIP]
>
> **Why:** Vibes 2.0 is provider-agnostic and orchestrates swarms across Claude Sonnet, Claude Opus and GPT-5. Claude Code and Cursor are coding agents that use ADLC skills.

### Question 6

Which are the three core ADLC skills?

- [ ] A. Design, deploy, deprecate
- [x] **B. Develop, test, observe** ✅
- [ ] C. Build, bill, brand
- [ ] D. Plan, prompt, publish

**Answer:** B

> [!TIP]
>
> **Why:** ADLC skills use develop, test and observe to manage the whole agent lifecycle from a local IDE.

### Question 7

Which statements about ADLC skills are true? (Select all that apply.)

- [x] **A. They are open-source** ✅
- [x] **B. They require no Salesforce login** ✅
- [x] **C. They let coding agents like Claude Code or Cursor build, test and observe Agentforce agents** ✅
- [ ] D. They only work inside the Salesforce UI

**Answer:** A, B, C

> [!TIP]
>
> **Why:** ADLC skills are open-source and need no Salesforce login. They make coding agents Agentforce experts in any local IDE, so they do not only work in the Salesforce UI.

### Question 8

How does the Agent API relate to the Agentforce Deployment Channels badge?

- [ ] A. It replaces it entirely
- [x] **B. It is the pro-code complement to the low-code channel setup** ✅
- [ ] C. It is unrelated to channels
- [ ] D. It only works for the standard channel lineup

**Answer:** B

> [!TIP]
>
> **Why:** The Agent API is for developers building outside the standard channel lineup, such as proprietary portals. It complements the low-code channel setup.

### Question 9

What backs Agentforce Vibes 2.0 as an enterprise vibe coding tool rather than just a coding chatbot?

- [x] **A. The entire Salesforce Metadata Catalog** ✅
- [ ] B. A local database of prompts
- [ ] C. Agentforce Labs sandboxes
- [ ] D. Custom connections

**Answer:** A

> [!TIP]
>
> **Why:** The unit states Vibes 2.0 is backed by the entire Salesforce Metadata Catalog.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | D |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A, B, C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Unlock the Pro-Code Development Suite](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/unlock-the-pro-code-development-suite)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **3️⃣ Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows**](../03-analyze-industry-needs-to-determine-voice-use-cases-and-conv/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
