# Describe the Real-Time Architectural Loop

> [!NOTE]
>
> Section 1 of 4 · Module [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials) · original page: [Describe the Real-Time Architectural Loop](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/describe-the-real-time-architectural-loop)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce Voice turns a caller's speech into an intelligent spoken reply in real time. It covers the three-component loop (speech-to-text, the Atlas Reasoning Engine with an LLM, and text-to-speech), the supporting pieces (SCRT, the Generative AI Gateway, MCP servers, Metadata Grounding), and the differentiators you would explain to a technical buyer: interruption handling, ultra-low latency, pronunciation dictionaries, and seamless handoffs. It also covers language availability, the five reasons Agentforce Voice is different, and a demo call that lets you map what you hear to the architecture. Voice is harder than chat because of latency, verbal nuances (filler words, false starts, background noise) and telephony integration.

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [↪️ Next **2️⃣ Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio**](../02-preview-and-test-voice-agents-in-agentforce-builder-and-agen/README.md)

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

### 1. Why voice is harder than text

- Voice is the highest-stakes service channel. Customers expect immediate, intelligent answers, not rigid, scripted IVR menus.
- Latency: in a phone call, even two seconds of silence feels like an eternity.
- Verbal nuances: voice agents must handle filler words, false starts and background noise.
- Telephony integration: enterprises have years of investment in their telephony stack, and voice agents must integrate with it natively.
- Agentforce Voice is described as a reasoning engine that perceives, decides and speaks, not a chatbot with a voice.

### 2. Salesforce Agentic Enterprise Architecture (four systems)

- System of Context is Data 360. It covers CDP, unified profiles, zero copy, data actions, harmonization and governance.
- System of Work is Customer 360. It covers Sales, Service, Marketing and more, with 26+ years of workflows codified in Salesforce apps.
- System of Agency is Agentforce. It is the layer where you build, deploy, observe and test agents at scale. Agents talk to each other and to external endpoints.
- System of Engagement is Slack. It is where humans, agents, apps and data are united.
- Agentforce Voice is globally GA. Examples from the unit: $10M in savings at Sammons Financial, a 14% wait-time reduction at Canada Goose, and biBerk going live in 11 weeks.

### 3. The three-step agentic loop

- Agentforce Voice is an interactive AI voice agent (IVA) that uses multiple best-in-class models.
- Step 1, Speech-to-Text (STT/ASR): this is the agent's ears. It typically uses Deepgram Nova 3 to transcribe audio into text in real time. Deepgram Flux, a next-generation STT model, is targeted for July 2026. It will be a platform-level update that needs no builder action.
- Step 2, Text model: this is the brain. The Atlas Reasoning Engine plus an LLM (typically OpenAI GPT) classifies intent and plans the best sequence of actions. The agent uses CRM data, metadata and business rules to produce a structured text response grounded in the customer's business context.
- Step 3, Text-to-Speech (TTS): this is the voice of the brand. It uses ElevenLabs v3 to turn the text response into ultra-realistic audio.
- The order is therefore STT, then Atlas and GPT, then TTS.

### 4. Inside the reasoning step

- Metadata Grounding lets the agent understand your business context without code by mapping intent to the Salesforce Metadata Catalog.
- Model Context Protocol (MCP) servers expose Salesforce APIs and logic as tools that any AI agent can call.
- The Salesforce Contact and Routing Technology (SCRT) platform manages the conversation session and handles Omni Routing. Omni Routing decides whether the interaction stays with the AI or is escalated to a live rep. SCRT also carries full conversation context to the human and auto-populates the AI Work Summary.
- Every response passes through the Generative AI Gateway before reaching the LLM or being converted to speech. The gateway enforces the Trust Layer, screens for toxicity and keeps zero data retention on the LLM provider side.
- Transcription streams word by word, so reasoning starts before the utterance is complete.
- Best practice: retrieve account data asynchronously during the greeting, before the customer identifies themselves, so the data is ready when needed.

### 5. Differentiators: what makes it real time

- Interruption handling is the #1 feature for natural flow. If the customer speaks while the agent is talking, the agent stops and listens, using advanced voice activity detection.
- Ultra-low latency: the system is optimized for split-second intent detection and topic selection, so there are no awkward silences.
- Pronunciation dictionaries: admins can teach the agent how to say product names and jargon correctly, which keeps the brand consistent.
- Seamless handoffs: there are no drops and no reintroductions. There is one record covering the AI and human legs of the audio. Agentforce runs sidecar with the rep through the Service Rep Assistant to craft a dynamic resolution plan.

### 6. Demo mapping (Experience Demo Org, +1-415-610-7790)

- The agent understands your words instantly: Deepgram Nova 3 STT transcribes in real time.
- The agent gives relevant, contextual info: Atlas and OpenAI GPT classify intent and ground the answer in CRM data.
- The agent stops when you start speaking: interruption handling through voice activity detection.
- The voice sounds natural and consistent: ElevenLabs v3 TTS.

### 7. Language support

- The legacy Flash Planner supported English and French only. The current Unified Planner (NGA/Script) supports 25 additional languages beyond English and French.
- GA at launch: English and French.
- Tier 1 languages were in Beta as of May 9, 2026, and target GA in Q3 / Dreamforce. They are Spanish, Italian, Portuguese, German, Hindi and Japanese. Dutch also targets Q3 GA. Japanese specifically targets GA on August 6, 2026.
- Tier 2 (Wave 3) is in Beta. It includes Korean, Indonesian, Turkish, Filipino, Polish, Swedish, Romanian, Arabic, Czech, Greek, Vietnamese, Norwegian, Finnish, Croatian, Malay, Danish and Mandarin Chinese.
- Tier 3 (Wave 4, H2) adds 16 more languages, including Tamil, Slovak, Thai, Hebrew, Catalan, Cantonese, Bengali, Marathi and Telugu.
- Multilingual Voice Agents detect the caller's language and switch mid-conversation. They target Beta by Dreamforce 2026.

### 8. Five reasons Agentforce Voice is different

- CRM-native context: every caller is recognized before the first word, and the agent uses Customer 360 data (purchase history, open cases, preferences) in real time with no integration required.
- Build once, deploy everywhere: one agent runs on phone (PSTN/SIP), web chat (WebRTC), mobile apps (iOS/Android/React via Mobile SDK) and WhatsApp.
- Seamless human partnership: on escalation the rep gets the full transcript, a summary and a recommended next action, so the customer never repeats themselves.
- A platform built for the lifecycle: build, simulate, monitor in real time, review every turn with turn-by-turn playback, and measure ROI.
- Trusted at global scale: global Hyperforce PoPs, 20+ CCaaS integrations, PII/PCI/PHI redaction and 25+ languages.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| IVA | Interactive AI voice agent. This is what Agentforce Voice functions as. |
| STT/ASR | Speech-to-text or automatic speech recognition. It converts spoken audio into text. Deepgram Nova 3 is typically used. |
| TTS | Text-to-speech. It converts the response text into audio. ElevenLabs v3 is used. |
| Atlas Reasoning Engine | The reasoning engine that, with an LLM (typically OpenAI GPT), classifies intent and plans actions grounded in CRM data. |
| Metadata Grounding | Mapping intent to the Salesforce Metadata Catalog so the agent understands business context without code. |
| MCP (Model Context Protocol) servers | Servers that expose Salesforce APIs and logic as tools any AI agent can call. |
| SCRT | Salesforce Contact and Routing Technology. It manages the conversation session and Omni Routing, and carries context to a human on escalation. |
| Generative AI Gateway | The gateway every response passes through. It enforces the Trust Layer, screens toxicity and keeps zero data retention on the LLM provider side. |
| Voice activity detection | The technology that lets the agent detect the caller speaking so it can stop and listen (interruption handling). |
| Pronunciation dictionary | An admin-managed list that teaches the agent how to say product names and jargon. |
| Service Rep Assistant | Agentforce running sidecar with the human rep after escalation to craft a dynamic resolution plan. |
| Unified Planner (NGA/Script) | The current planner, supporting 25 additional languages beyond English and French. It replaces the legacy Flash Planner. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state the loop order: STT (Deepgram Nova 3), then Atlas Reasoning Engine plus OpenAI GPT, then TTS (ElevenLabs v3).
- [ ] I can explain why voice is harder than chat: latency, verbal nuances and telephony integration.
- [ ] I can name the four systems of the Agentic Enterprise Architecture: Data 360, Customer 360, Agentforce and Slack.
- [ ] I can explain Metadata Grounding, MCP servers, SCRT/Omni Routing and the Generative AI Gateway.
- [ ] I can list the four differentiators: interruption handling, ultra-low latency, pronunciation dictionaries and seamless handoffs.
- [ ] I can map the demo call experience to each architecture component.
- [ ] I can summarize language availability: English and French GA, Tier 1/2 Beta, Tier 3 in H2, multilingual agents targeting Beta.
- [ ] I can recite the five reasons Agentforce Voice is different.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A prospect's IT architect asks how Agentforce Voice converts spoken customer words into a text-based response in real time. Which sequence correctly describes the order of components in the real-time architectural loop?

- [ ] A. Atlas Reasoning Engine | Deepgram STT | ElevenLabs v3 TTS
- [ ] B. ElevenLabs v3 TTS | Atlas Reasoning Engine | Deepgram STT
- [x] **C. Deepgram STT | Atlas Reasoning Engine and OpenAI GPT | ElevenLabs v3 TTS** ✅
- [ ] D. Deepgram STT | ElevenLabs v3 TTS | Atlas Reasoning Engine and OpenAI GPT

**Answer:** C

> [!TIP]
>
> **Why:** Speech must first be transcribed (Deepgram STT). The transcript is then reasoned over by Atlas and the LLM (OpenAI GPT). Finally the text reply is converted to audio (ElevenLabs v3 TTS). The other orders put reasoning or TTS before the text exists.

### Question 2

A prospect's CTO wants to understand what sets Agentforce Voice apart from a legacy IVR. Which capability best explains why Agentforce Voice can handle open-ended customer speech rather than requiring callers to press numbered menu options?

- [ ] A. ElevenLabs v3 TTS, which generates more natural-sounding audio responses than legacy text-to-speech engines
- [ ] B. The Atlas Reasoning Engine, which stores prerecorded audio responses for common IVR menu paths
- [ ] C. Deepgram STT, which transcribes only preapproved phrases listed in a structured grammar file
- [x] **D. Deepgram STT combined with the Atlas Reasoning Engine, which transcribes open-ended speech and reasons over it to determine intent without requiring structured menu inputs** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Open-ended understanding comes from transcribing free speech and then reasoning over it to classify intent. TTS only affects output quality. Atlas does not store prerecorded menu audio. STT is not limited to a grammar file.

### Question 3

Which model does Salesforce typically use for the text-to-speech stage?

- [ ] A. Deepgram Nova 3
- [x] **B. ElevenLabs v3** ✅
- [ ] C. OpenAI GPT
- [ ] D. Deepgram Flux

**Answer:** B

> [!TIP]
>
> **Why:** ElevenLabs v3 produces the ultra-realistic voice. Deepgram models (Nova 3, and Flux upcoming) are for STT, and GPT is for reasoning.

### Question 4

What does the unit call the #1 feature for natural conversational flow?

- [ ] A. Pronunciation dictionaries
- [x] **B. Interruption handling** ✅
- [ ] C. Metadata Grounding
- [ ] D. Omni Routing

**Answer:** B

> [!TIP]
>
> **Why:** When the caller talks over the agent, voice activity detection makes the agent stop immediately and listen.

### Question 5

Which are named in the unit as challenges that make voice harder than text channels? Select all that apply.

- [x] **A. Latency** ✅
- [x] **B. Verbal nuances such as filler words and background noise** ✅
- [x] **C. Telephony integration** ✅
- [ ] D. Lack of CRM data

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three challenges are latency, verbal nuances and telephony integration. CRM data is a strength of the platform, not a stated challenge.

### Question 6

What is the role of the Generative AI Gateway in the loop?

- [ ] A. It transcribes audio to text
- [x] **B. It enforces the Trust Layer, screens for toxicity and maintains zero data retention on the LLM provider side** ✅
- [ ] C. It converts text to speech
- [ ] D. It lists pronunciation dictionary entries

**Answer:** B

> [!TIP]
>
> **Why:** Every response passes through the gateway before reaching the LLM or being converted to speech, which is how the Trust Layer is enforced.

### Question 7

What does SCRT do?

- [x] **A. It manages the conversation session and Omni Routing, and carries context to the human rep on escalation** ✅
- [ ] B. It performs speech recognition
- [ ] C. It hosts the Metadata Catalog
- [ ] D. It generates synthetic voices

**Answer:** A

> [!TIP]
>
> **Why:** SCRT (Salesforce Contact and Routing Technology) decides whether the AI keeps the conversation or escalates it. It also auto-populates the AI Work Summary for the human rep.

### Question 8

Which best practice helps keep latency low when the caller hasn't yet identified themselves?

- [ ] A. Wait until the caller finishes a full sentence before starting any lookups
- [x] **B. Retrieve account data asynchronously during the greeting** ✅
- [ ] C. Disable interruption handling
- [ ] D. Transcribe only after the call ends

**Answer:** B

> [!TIP]
>
> **Why:** Fetching account data during the greeting means it is ready when needed. Transcription also streams word by word so reasoning starts early.

### Question 9

Which channels can a single Agentforce agent run on under 'build once, deploy everywhere'? Select all that apply.

- [x] **A. Phone (PSTN/SIP)** ✅
- [x] **B. Web chat (WebRTC)** ✅
- [x] **C. Mobile apps via Mobile SDK** ✅
- [x] **D. WhatsApp** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** One agent built in Agentforce runs on all four: phone, web chat via WebRTC, mobile apps (iOS/Android/React) and WhatsApp.

### Question 10

Which languages did Agentforce Voice launch with at GA?

- [ ] A. English and Spanish
- [x] **B. English and French** ✅
- [ ] C. English and German
- [ ] D. English and Japanese

**Answer:** B

> [!TIP]
>
> **Why:** English and French were GA at launch. Spanish, German and Japanese were in Beta and targeting GA. The legacy Flash Planner also supported only English and French.

### Question 11

Which statement about the Deepgram Flux upgrade is correct?

- [ ] A. Builders must reconfigure every agent
- [x] **B. It is a platform-level update that needs no builder action, targeted for July 2026** ✅
- [ ] C. It replaces ElevenLabs v3 TTS
- [ ] D. It was already live at GA

**Answer:** B

> [!TIP]
>
> **Why:** Flux is the next-generation STT model and is a platform-level upgrade, so builders do nothing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | D |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A, B, C, D |
| 10 | B |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Describe the Real-Time Architectural Loop](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials/describe-the-real-time-architectural-loop)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Voice Essentials**](../README.md) · [↪️ Next **2️⃣ Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio**](../02-preview-and-test-voice-agents-in-agentforce-builder-and-agen/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
