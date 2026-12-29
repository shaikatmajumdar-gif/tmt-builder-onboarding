# Route Conversations Using Partner Telephony Solutions

> [!NOTE]
>
> Section 4 of 4 · Module [Agentforce Deployment Channels](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels) · original page: [Route Conversations Using Partner Telephony Solutions](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/route-conversations-using-partner-telephony-solutions)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Agentforce Voice, an Interactive AI Voice Agent (IVA), plugs into a customer's existing telephony infrastructure (PSTN and SIP, plus API-based Dynamic Voice Routing). It also covers how Omni-Channel flows route inbound calls to an Agentforce Service Agent. You will learn the Crawl, Walk, Run, Fly framework for choosing a deployment pattern, and the design rules that make voice feel natural. It also covers how to demo the product in the SDO and EDO, how the human-in-the-loop handoff preserves context, and the customer stories (Engine, Zing Health, Nuffield Health) that show results.

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **3️⃣ Connect Agents to Messaging Channels**](../03-connect-agents-to-messaging-channels/README.md)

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

### 1. Flexible Infrastructure Integration

- Agentforce Voice is an Interactive AI Voice Agent (IVA) for natural, fluid phone conversations. It is not just basic text-to-speech, and it avoids the friction of traditional phone trees.
- It works with a customer's existing telephony infrastructure, supporting both PSTN (Public Switched Telephone Network) and SIP (Session Initiation Protocol).
- Integration path 1, PSTN (Call Forwarding): best for US and Canada deployments. Calls are forwarded to a Salesforce-owned phone number.
- Integration path 2, SIP (Direct SIP Trunking): best for global customers using supported CCaaS partners. The source lists Genesys, Vonage and Five9 as GA as of Sep 11, 2026, with the US region now and UK/EMEA next. The CCaaS platform connects to Salesforce via SIP trunking.
- Integration path 3, Dynamic Voice Routing (API-based, GA June 22, 2026): best for EMEA customers using Partner Contact Center with their existing CCaaS provider (Amazon Connect, Five9, NICE, Odigo, Bucher+Suter and more). Salesforce owns a pool of numbers that are allocated dynamically per call through the Telephony Integration API. No CCaaS certificate is required. Rollout: June 22 EMEA, June 30 ANZ, July 31 additional regions.
- Agentforce Voice modernizes legacy IVR. It handles routine inquiries autonomously with natural language, full CRM context and seamless human handoff, without rigid scripting and DTMF menus.

### 2. Intelligent Routing with Omni-Channel

- Omni-Channel flows are the standard method to direct inbound voice calls to an Agentforce Service Agent.
- Administrators map agents within the Omni-Channel flow to guide each caller to the right destination.
- Developers use the standard Route Work flow element to trigger the agentic interaction immediately when the call arrives from the telephony channel.
- Once connected, the agent uses real-time reasoning to detect intent and uses tools to resolve the query.

### 3. Crawl, Walk, Run, Fly deployment patterns

- Crawl, Smart Routing: AI intent detection plus routing to a human rep. It is the least complex and lowest-risk entry point inside an existing IVR. Competitor named: Nuance (EOL April 2027).
- Walk, Branch of IVR: replace one high-volume IVR call flow (for example billing or scheduling) as a phased approach. It is simple and fast with rapid ROI. Competitors: Sierra, Vapi.
- Run, IVR Transformation: replace multiple IVR branches or modernize the whole frontend from 'Press 1' to 'How can I help?'. It is a complex deployment, but rapid ROI is possible by phasing a branch of IVR first. Competitors: Sierra, PolyAI, NICE Cognigy.
- Fly, Contact Center Transformation: replace the entire CCaaS stack (Genesys, AWS or NICE) with Agentforce Contact Center. It is the most complex deployment, but rapid ROI is possible with phasing. Competitors: AWS, Five9, NICE, Genesys.
- Seller tip: most customers start with Walk. Find the highest-volume, most repetitive IVR flow (billing inquiries, appointment scheduling, order status) and replace that one branch first to prove ROI before expanding.

### 4. Design for Natural Conversation

- Silence handling: a pause with no acknowledgment reads like a dropped connection. Have the agent say 'one moment' while processing.
- Response length: keep voice responses under 50 words. Callers can't skim or skip audio the way chat users can. If more detail is available, offer it rather than delivering it unprompted.
- Pronunciation validation: don't rely on TTS to pronounce program names, product identifiers or proper nouns correctly. Validate pronunciations during pre-launch QA, not afterward.

### 5. Demoing in the SDO (Simple Demo Org)

- The SDO suits technical buyers who want to see how Partner Telephony routing is configured.
- Get licensed: request the `AgentforceVoiceAddOn` license before the demo.
- Set up telephony: use Salesforce Voice Setup Brix (added in Spring '26) for native telephony setup in the SDO, with no additional infrastructure.
- Show the builder: in Agentforce Builder (powered by NGA/Script, the Unified Planner), toggle between Canvas view (natural language authoring) and Script view (technical precision) to show the Omni-Channel routing logic.
- Run a simulation: use Conversation Simulation inside the builder to test routing logic live in front of the customer.

### 6. Demoing in the EDO (Experience Demo Org)

- The EDO is the fastest way to let a customer experience Partner Telephony as a live channel. It needs zero setup and no configuration.
- Call +1-415-610-7790. It is accessible globally and shows live record updates and voice-powered knowledge responses.
- Narrate the real-time loop: STT (Deepgram Nova 3, upgrading to Deepgram Flux) then the Atlas Reasoning Engine, then TTS (ElevenLabs v3). The Flux upgrade is platform-level, so builders need to take no action.
- Listen for interruption handling (the agent stops when you speak), ultra-low latency, and voice quality.

### 7. Human-in-the-Loop Safety Net

- The agent recognizes when it is out of its depth, for example when a situation is complex or emotionally charged, and transitions smoothly to a human rep.
- Context preservation: the full context and history of the AI interaction is passed to the human rep, so customers don't repeat their story.
- Seamless transfer: on escalation, Agentforce Voice forwards the call back to the company's existing telephony service (CCaaS) and routes it to a human rep.

### 8. Customer Spotlights

- Engine (Travel and Hospitality): hotel booking cancellations (agent Eva), live in 12 days, the fastest Agentforce Voice go-live on record. Phase 1: 71% deflection and 100% CSAT in month 1. Phase 2: 50% of inbound traffic handled autonomously and a 15% decrease in average handle time. Phase 3: 75% of inbound traffic to the agent and 50%+ autonomous resolution. They enabled voice on the same agent already running chat: one platform, one agent, both channels.
- Zing Health (Healthcare): 150,000+ member calls a month across 33 plans in English and Spanish. Agent Mia, built on Agentforce Voice with Agent Script, gives bilingual support with intelligent routing and human handoff.
- Nuffield Health (UK Healthcare): 6 hospitals and about 4,000 patient inquiries a month. They migrated to Agent Script in 5 days, went from a 58% to a 100% test success rate, and had zero booking failures in production.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Voice | An Interactive AI Voice Agent (IVA) that handles natural, fluid phone conversations, going beyond basic text-to-speech. |
| PSTN | Public Switched Telephone Network. In this integration path, calls are forwarded to a Salesforce-owned number. Best for US and Canada. |
| SIP | Session Initiation Protocol. Direct SIP trunking connects a supported CCaaS platform to Salesforce. |
| Dynamic Voice Routing | An API-based path where Salesforce owns a pool of numbers allocated dynamically per call via the Telephony Integration API. No CCaaS certificate is required. Aimed at EMEA Partner Contact Center customers. |
| CCaaS | Contact Center as a Service, such as Genesys, Five9, NICE, Vonage or Amazon Connect. |
| Omni-Channel flow | The standard method for routing inbound voice calls to an Agentforce Service Agent. |
| Route Work | The standard flow element developers use to trigger the agentic interaction when a call arrives. |
| Crawl, Walk, Run, Fly | A framework matching deployment type to customer AI voice maturity: Smart Routing, Branch of IVR, IVR Transformation, Contact Center Transformation. |
| IVR | Interactive Voice Response, the traditional phone-tree system with DTMF menus. |
| SDO | Simple Demo Org, used to show technical buyers how routing is configured. |
| EDO | Experience Demo Org, which lets customers call a live number and experience the voice agent with no setup. |
| Voice Setup Brix | A Spring '26 addition for native telephony setup in the SDO without extra infrastructure. |
| Conversation Simulation | A feature in Agentforce Builder for testing the agent's routing logic live. |
| Atlas Reasoning Engine | The reasoning component in the demo's real-time loop between STT and TTS. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the three integration paths (PSTN, SIP, Dynamic Voice Routing) and who each is best for.
- [ ] Explain how Omni-Channel flows and the Route Work element route calls to an Agentforce Service Agent.
- [ ] Describe Crawl, Walk, Run and Fly and match each to a customer scenario.
- [ ] Remember that most customers start with Walk (Branch of IVR).
- [ ] State the three natural conversation rules: silence handling, responses under 50 words, pronunciation validated in pre-launch QA.
- [ ] Know the SDO steps: AgentforceVoiceAddOn license, Voice Setup Brix, Canvas/Script views, Conversation Simulation.
- [ ] Know the EDO number and the STT, Atlas and TTS loop.
- [ ] Explain how human handoff preserves context and returns the call to the existing CCaaS.
- [ ] Recall the Engine, Zing Health and Nuffield Health results.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

A financial services customer tells you their top priority is reducing inbound call volume for routine balance inquiries. They use a legacy IVR and aren’t ready to replace their entire contact center. Using the Crawl, Walk, Run, Fly framework, what’s the most appropriate starting point?

- [x] **A. Walk—Branch of IVR: Replace the single highest-volume call flow (balance inquiries) with an Agentforce Voice agent for fast ROI without a full infrastructure overhaul.** ✅
- [ ] B. Run—IVR transformation: Modernize the entire frontend from “Press 1” to conversational AI before isolating any individual call flow.
- [ ] C. Crawl—Smart routing: Use AI intent detection to identify balance inquiry callers and route them to a specialized human rep team.
- [ ] D. Fly—Contact center transformation: Replace the entire CCaaS stack with Agentforce Contact Center to maximize autonomous resolution across all inquiry types.

**Answer:** A

> [!TIP]
>
> **Why:** The goal is to reduce call volume for one repetitive flow, which is the Walk pattern: replace a single high-volume IVR branch for rapid ROI. Run and Fly are broader and more complex than needed. Crawl only routes to humans, so it doesn't deflect calls.

### Question 2

A telecom enterprise is replacing multiple IVR branches across billing, tech support, and account management with conversational AI. They’re not yet ready to replace their underlying CCaaS platform. Which Crawl, Walk, Run, Fly pattern fits their situation?

- [ ] A. Walk—Branch of IVR: Replace one high-volume call flow first before expanding to additional branches.
- [ ] B. Fly—Contact center transformation: Replace the entire CCaaS stack to modernize all three branches simultaneously.
- [ ] C. Crawl—Smart routing: Use AI intent detection to route billing, tech support, and account management calls to the right human team.
- [x] **D. Run—IVR transformation: Modernize the full frontend across multiple branches from “Press 1” to “How can I help?” while retaining the existing CCaaS infrastructure.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Replacing multiple IVR branches while keeping the CCaaS is Run (IVR Transformation). Walk covers only one branch, Fly replaces the CCaaS stack, and Crawl only does intent-based routing to humans.

### Question 3

Which integration path is best for US and Canada deployments, where calls are forwarded to a Salesforce-owned phone number?

- [x] **A. PSTN (Call Forwarding)** ✅
- [ ] B. SIP (Direct SIP Trunking)
- [ ] C. Dynamic Voice Routing
- [ ] D. Omni-Channel Route Work

**Answer:** A

> [!TIP]
>
> **Why:** PSTN call forwarding to a Salesforce-owned number is the path for US and Canada. SIP is for global customers on supported CCaaS partners, and Dynamic Voice Routing is for EMEA Partner Contact Center customers.

### Question 4

Which statements describe Dynamic Voice Routing? Select all that apply.

- [x] **A. It is API-based and uses the Telephony Integration API.** ✅
- [x] **B. Salesforce owns a pool of numbers allocated dynamically per call.** ✅
- [ ] C. It requires a CCaaS certificate.
- [x] **D. It targets EMEA customers using Partner Contact Center with their existing CCaaS provider.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Dynamic Voice Routing allocates numbers from a Salesforce-owned pool per call through the Telephony Integration API, and it targets EMEA Partner Contact Center customers. It needs no CCaaS certificate.

### Question 5

How are inbound voice calls directed to an Agentforce Service Agent?

- [x] **A. Through an Omni-Channel flow using the Route Work element** ✅
- [ ] B. Through DTMF menus in the legacy IVR only
- [ ] C. Through a Canvas view toggle
- [ ] D. Through manual transfer by a human rep

**Answer:** A

> [!TIP]
>
> **Why:** Omni-Channel flows are the standard routing method. Developers use the Route Work flow element, and admins map agents within the flow.

### Question 6

According to the voice design guidance, what is the recommended maximum length for a voice response?

- [ ] A. Under 20 words
- [x] **B. Under 50 words** ✅
- [ ] C. Under 100 words
- [ ] D. No limit, because callers can re-read

**Answer:** B

> [!TIP]
>
> **Why:** Voice responses should stay under 50 words because callers can't skim or skip audio the way chat users can. The agent should offer more detail rather than deliver it unprompted.

### Question 7

When should pronunciation of product names and proper nouns be validated?

- [ ] A. After launch, based on customer complaints
- [ ] B. Never, because TTS handles it correctly
- [x] **C. During pre-launch QA** ✅
- [ ] D. Only for Spanish-language agents

**Answer:** C

> [!TIP]
>
> **Why:** Don't rely on TTS to pronounce names and identifiers correctly. Validate pronunciations during pre-launch QA, not after the fact.

### Question 8

What happens when Agentforce Voice escalates a call to a human?

- [ ] A. The caller must repeat their story to the human rep
- [x] **B. The call is forwarded back to the company's existing telephony service (CCaaS) and routed to a human rep, with context and history preserved** ✅
- [ ] C. The call is dropped and the caller must call back
- [ ] D. The call is routed to the Salesforce-owned number pool for another AI agent

**Answer:** B

> [!TIP]
>
> **Why:** The human-in-the-loop design preserves the full AI interaction context and sends the call back to the existing CCaaS for a human rep.

### Question 9

For an SDO demo to a technical buyer, which steps are part of the recommended setup? Select all that apply.

- [x] **A. Request the AgentforceVoiceAddOn license** ✅
- [x] **B. Use Salesforce Voice Setup Brix for native telephony setup** ✅
- [x] **C. Toggle between Canvas view and Script view in Agentforce Builder** ✅
- [ ] D. Call +1-415-610-7790 to avoid any configuration

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The SDO steps are the license, Voice Setup Brix, showing the builder in Canvas and Script views, and running Conversation Simulation. Calling the number is the EDO approach, which needs no setup.

### Question 10

Which describes the real-time loop to narrate in the EDO demo?

- [x] **A. STT (Deepgram Nova 3) → Atlas Reasoning Engine → TTS (ElevenLabs v3)** ✅
- [ ] B. TTS → Atlas Reasoning Engine → STT
- [ ] C. DTMF → IVR menu → human rep
- [ ] D. SIP trunk → PSTN → Omni-Channel

**Answer:** A

> [!TIP]
>
> **Why:** The caller's speech is transcribed by STT (Deepgram Nova 3, moving to Flux), reasoned over by the Atlas Reasoning Engine, then spoken back by ElevenLabs v3 TTS.

### Question 11

What was notable about Engine's Agentforce Voice deployment?

- [ ] A. It replaced their entire CCaaS stack
- [x] **B. It went live in 12 days by enabling voice on the same agent already running chat** ✅
- [ ] C. It required a separate voice-only agent rebuilt from scratch
- [ ] D. It was limited to English and Spanish

**Answer:** B

> [!TIP]
>
> **Why:** Engine went live in 12 days, the fastest on record, by enabling voice on its existing chat agent: one platform, one agent, both channels.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | A |
| 4 | A, B, D |
| 5 | A |
| 6 | B |
| 7 | C |
| 8 | B |
| 9 | A, B, C |
| 10 | A |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Route Conversations Using Partner Telephony Solutions](https://trailhead.salesforce.com/content/employee/modules/agentforce-deployment-channels/route-conversations-using-partner-telephony-solutions)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Deployment Channels**](../README.md) · [⬅️ Previous **3️⃣ Connect Agents to Messaging Channels**](../03-connect-agents-to-messaging-channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
