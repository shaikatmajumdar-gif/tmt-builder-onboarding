# Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio

> [!NOTE]
>
> Section 2 of 4 · Module [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials) · original page: [Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/preview-and-test-voice-agents-in-agentforce-builder-and-agentforce-studio)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to preview, test, debug and monitor Agentforce Voice agents. It separates two workspaces. Agentforce Builder is the low-code design environment where agents are created and refined. Agentforce Studio is the full development workspace around it, covering build, test, evaluate, observe and steer. The unit covers Canvas and Script views, the Builder console, conversation simulation, Inspect with Granular Trace, the Testing Center, Voice Observability, voice tuning settings and Agentforce Grid. It also covers the Flash Planner end-of-life and how to practise everything in the Simple Demo Org (SDO). The unit takes about 5 minutes to read.

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **1️⃣ Describe the Real-Time Architectural Loop**](../01-describe-the-real-time-architectural-loop/README.md) · [↪️ Next **3️⃣ Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows**](../03-analyze-industry-needs-to-determine-voice-use-cases-and-conv/README.md)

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

### 1. Learning objectives

- Distinguish between Agentforce Builder and Agentforce Studio and know when to use each.
- Explain how to test, debug and analyze voice agent performance using built-in tools.
- The aim is that building a voice agent is not a black-box operation. Admins and developers can collaborate, test logic and fine-tune the audio experience in real time.

### 2. Flash Planner end-of-life

- Flash Planner has been officially terminated, including bug fixes, regardless of escalation.
- Customers must migrate to the unified planner, Agent Script, within the new Agentforce Builder.
- A built-in migration tool is available inside the legacy builder. Migrate all customer agents as soon as possible.

### 3. Agentforce Builder: the low-code workspace

- Builder is the primary visual interface where agents are designed and refined. The idea is that if a customer can write a document, they can build an agent.
- Canvas experience: use natural language to set instructions and assign actions. Shortcuts such as `@` and `/` insert variables and structure logic.
- Dual views: toggle between Canvas view (natural language authoring) and Script view (technical precision). Both views work on the same underlying Agent Script, so business users and developers can collaborate without disrupting each other.
- Builder console: shows a live list of errors and warnings, such as syntax errors or unexpected values, that could interfere with agent performance.
- Other enhancements: utility referencing in Canvas view and autocomplete in Script view.
- Conversation simulation: simulate phone conversations directly inside the builder to test the agent's logic. You can speak to the agent in the builder.
- Agent Exchange helps developers find decomposed skills, composable skills and preconfigured MCP tools. Agentforce Vibes 2.0 is a native AI development partner that understands business logic, not just code.
- Inspect with Granular Trace gives focused visibility into the Reasoning Engine. You can see which topic was classified, which action was triggered and the logic used to arrive at a response.

### 4. Agentforce Studio: the full development workspace

- Studio covers the entire agent development lifecycle: build, test, evaluate, observe and steer. Builder lives within Studio.
- Testing Center: systematic validation. Run gold standard test cases to measure accuracy and compare performance across agent versions.
- Debug with context: real-time visibility to find and fix bottlenecks or logic errors in the reasoning flow.
- Voice Observability: monitor performance in real time across all deployed voice interactions. Track key metrics, review call recordings with turn-by-turn playback, and analyze customer interruptions alongside agent responses. Then dive into the complete reasoning graph to find patterns and improve quality and outcomes.

### 5. Tailoring the voice (Voice Settings)

- Basic settings: choose the specific voice that represents the brand, for example Ethan (American, Confident).
- Advanced Voice Tuning: sliders for speed, similarity and stability move the agent away from robotic variation toward a consistent brand voice.
- Pronunciation Dictionary: teaches the agent exactly how to say unique product names or industry-specific terms, avoiding mispronunciation.

### 6. Agentforce Grid

- Grid analyzes voice call transcripts at scale, not just a sample. It infers CSAT, identifies unresolved conversations, surfaces knowledge gaps and automatically writes insights back to Salesforce.
- Scale: traditional QA reviews about 5% of calls, while Grid analyzes every conversation.
- Actionable: it surfaces patterns fast enough to address issues before they compound.
- Closed loop: insights write back to Salesforce records, connecting conversation data to business outcomes.
- Grid works on live or deployed call transcripts. It is not a tool for step-by-step reasoning of a single test conversation.

### 7. Practice in the SDO

- Get licensed first: request the `AgentforceVoiceAddOn` license in the #q-branch-xdo-license-extension-requests channel.
- Set up telephony with Salesforce Voice Setup Brix (Spring '26) for native telephony in the SDO, with no additional infrastructure.
- Open Agentforce Builder and show the Canvas/Script toggle, the Builder console and Script view autocomplete.
- Run a conversation simulation by letting the customer speak to the agent inside the builder.
- Switch to Agentforce Studio and show Inspect with Granular Trace to reveal the topic classified and the action triggered.
- Resources: Agentforce Voice Demo Hub for the SDO, the Salesforce Help article Building Agents in Canvas View, and a release note on the latest Builder enhancements.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The low-code visual workspace, within Agentforce Studio, where agents are designed and refined using Canvas and Script views. |
| Agentforce Studio | The complete workspace for the agent development lifecycle: build, test, evaluate, observe and steer. |
| Canvas view | Builder view for natural language authoring of instructions and actions, with `@` and `/` shortcuts. |
| Script view | Builder view for technical precision that edits the same underlying Agent Script, with autocomplete. |
| Agent Script | The unified planner and underlying script shared by Canvas and Script views. It replaces Flash Planner. |
| Flash Planner | The legacy planner, now end-of-life with no bug fixes. Migrate to Agent Script. |
| Builder console | A live list of errors and warnings, such as syntax errors or unexpected values, in Agentforce Builder. |
| Conversation simulation | Simulating phone conversations inside the builder to test agent logic. |
| Inspect with Granular Trace | A tool that gives focused visibility into the Reasoning Engine. It shows the topic classified, the action triggered and the logic behind a response. |
| Testing Center | A Studio tool that runs gold standard test cases to measure accuracy and compare agent versions. |
| Voice Observability | Real-time monitoring of deployed voice interactions with metrics, call recordings with turn-by-turn playback, interruption analysis and reasoning graphs. |
| Pronunciation Dictionary | A voice setting that teaches the agent how to say product names and industry terms. |
| Advanced Voice Tuning | Sliders for speed, similarity and stability that give a consistent brand voice. |
| Agentforce Grid | A tool that analyzes every call transcript to infer CSAT, find unresolved conversations and knowledge gaps, and write insights back to Salesforce. |
| Simple Demo Org (SDO) | The demo org used to show the tools live. Voice needs the `AgentforceVoiceAddOn` license. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how Agentforce Builder differs from Agentforce Studio.
- [ ] I can describe Canvas view versus Script view and why both use the same Agent Script.
- [ ] I know what the Builder console shows.
- [ ] I can name the tool for step-by-step reasoning in a test conversation (Inspect with Granular Trace).
- [ ] I can name the tool for gold standard test cases and version comparison (Testing Center).
- [ ] I can list the three Voice Observability capabilities: metrics, call recordings with turn-by-turn playback, and interruption analysis alongside reasoning graphs.
- [ ] I can name the three Advanced Voice Tuning sliders and the purpose of the Pronunciation Dictionary.
- [ ] I know Grid analyzes every call versus about 5% in traditional QA, and writes insights back to Salesforce.
- [ ] I know Flash Planner is end-of-life and the migration target is Agent Script.
- [ ] I know the SDO prerequisites: the `AgentforceVoiceAddOn` license and Voice Setup Brix for telephony.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A developer is troubleshooting an Agentforce Voice agent that is producing unexpected responses in complex multistep conversations. Which tool gives them the most granular, step-by-step visibility into how the agent reasoned through each turn?

- [ ] A. Canvas view in Agentforce Builder, which shows the full topic and action map visually
- [ ] B. Agentforce Grid, which analyzes 100% of live call transcripts to surface unresolved conversations
- [ ] C. Script view in Agentforce Builder, which displays the raw action and topic configuration in code
- [x] **D. Inspect with Granular Trace in Agentforce Builder, which shows each reasoning step and action invocation for a test conversation** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Inspect with Granular Trace gives focused visibility into the Reasoning Engine: which topic was classified, which action was triggered and the logic behind the response. Canvas and Script views are for authoring, not reasoning traces. Grid analyzes live transcripts at scale, not one test conversation's reasoning.

### Question 2

A Salesforce admin wants to validate an Agentforce Voice agent's logic before pushing it to production. Which tool in Agentforce Studio provides systematic validation by running gold standard test cases and comparing performance across agent versions?

- [ ] A. Agentforce Builder Script view, which exports the agent configuration for offline review
- [ ] B. Agentforce Grid, which analyzes live call transcripts to surface unresolved conversations after deployment
- [x] **C. The Agentforce Studio Testing Center, which runs gold standard test cases to measure accuracy and compare performance across agent versions** ✅
- [ ] D. Granular Trace in Agentforce Builder, which provides step-by-step visibility into how the agent reasoned through a single test conversation

**Answer:** C

> [!TIP]
>
> **Why:** The Testing Center is the Studio tool for systematic validation with gold standard test cases and version comparison. Script view is for authoring. Grid works on live transcripts after deployment. Granular Trace explains a single conversation and does not compare versions.

### Question 3

What is true about Canvas view and Script view in Agentforce Builder?

- [ ] A. They edit two separate copies of the agent that are synced nightly
- [x] **B. Both work on the same underlying Agent Script** ✅
- [ ] C. Canvas view is only for developers and Script view is only for admins
- [ ] D. Script view is available only in Agentforce Studio

**Answer:** B

> [!TIP]
>
> **Why:** The two views are different ways of editing the same Agent Script. This lets business users and developers collaborate without disrupting each other's work.

### Question 4

What is the status of Flash Planner, and what should customers do?

- [ ] A. It is the recommended planner for new voice agents
- [ ] B. It is deprecated but still gets bug fixes on escalation
- [x] **C. It is end-of-life with no bug fixes, so customers should migrate to Agent Script in the new Agentforce Builder** ✅
- [ ] D. It is available only in the SDO

**Answer:** C

> [!TIP]
>
> **Why:** Flash Planner has been terminated, including bug fixes regardless of escalation. A built-in migration tool in the legacy builder helps move agents to Agent Script.

### Question 5

Which Agentforce Builder feature surfaces a live list of syntax errors and warnings that could interfere with agent performance?

- [x] **A. Builder console** ✅
- [ ] B. Testing Center
- [ ] C. Pronunciation Dictionary
- [ ] D. Agentforce Grid

**Answer:** A

> [!TIP]
>
> **Why:** The Builder console lists errors and warnings, such as syntax errors or unexpected values, in real time. The other options handle testing, pronunciation and post-call analytics.

### Question 6

Which capabilities are part of Voice Observability in Agentforce Studio? (Select all that apply.)

- [x] **A. Call recordings with turn-by-turn playback** ✅
- [x] **B. Analyzing customer interruptions alongside agent responses** ✅
- [x] **C. Diving into the agent's complete reasoning graph** ✅
- [ ] D. Sliders for speed, similarity and stability

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Voice Observability covers metrics, recordings with turn-by-turn playback, interruption analysis and reasoning graphs. The sliders belong to Advanced Voice Tuning in voice settings.

### Question 7

A company's product has an unusual brand name that the voice agent keeps mispronouncing. Which setting fixes this?

- [ ] A. The speed slider
- [ ] B. The stability slider
- [x] **C. The Pronunciation Dictionary** ✅
- [ ] D. Choosing a different basic voice

**Answer:** C

> [!TIP]
>
> **Why:** The Pronunciation Dictionary teaches the agent exactly how to say unique product names or industry-specific terms. The sliders affect delivery consistency, not individual word pronunciation.

### Question 8

How does Agentforce Grid differ from traditional QA?

- [ ] A. It samples about 5% of calls to save time
- [x] **B. It analyzes every conversation transcript, infers CSAT, finds unresolved conversations and knowledge gaps, and writes insights back to Salesforce** ✅
- [ ] C. It only runs gold standard test cases before deployment
- [ ] D. It replaces the Builder console

**Answer:** B

> [!TIP]
>
> **Why:** Traditional QA reviews about 5% of calls. Grid analyzes all of them and closes the loop by writing insights back to Salesforce records.

### Question 9

Before demonstrating voice features in the SDO, what should you request first?

- [x] **A. The `AgentforceVoiceAddOn` license** ✅
- [ ] B. A Flash Planner migration
- [ ] C. A new Pronunciation Dictionary
- [ ] D. An Agentforce Grid export

**Answer:** A

> [!TIP]
>
> **Why:** Get licensed first by requesting `AgentforceVoiceAddOn` in the #q-branch-xdo-license-extension-requests channel. Telephony is then set up with Salesforce Voice Setup Brix (Spring '26).

### Question 10

How is Agentforce Builder related to Agentforce Studio?

- [ ] A. They are unrelated products
- [x] **B. Builder is the low-code design environment that lives within Studio, which covers build, test, evaluate, observe and steer** ✅
- [ ] C. Studio is only a testing tool inside Builder
- [ ] D. Builder covers observability and Studio covers authoring

**Answer:** B

> [!TIP]
>
> **Why:** Studio is the full lifecycle workspace. Builder is the design environment within it. Studio adds layers such as the Testing Center, debugging and Voice Observability.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | A, B, C |
| 7 | C |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/preview-and-test-voice-agents-in-agentforce-builder-and-agentforce-studio)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [⬅️ Previous **1️⃣ Describe the Real-Time Architectural Loop**](../01-describe-the-real-time-architectural-loop/README.md) · [↪️ Next **3️⃣ Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows**](../03-analyze-industry-needs-to-determine-voice-use-cases-and-conv/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
