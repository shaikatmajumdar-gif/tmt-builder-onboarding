# Agentforce Voice Essentials

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials) · 4 sections · 40 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣2️⃣ Agentforce Deployment Channels**](../22-agentforce-deployment-channels/README.md) · [↪️ Next **2️⃣4️⃣ The Strategic Value of the Agent Development Lifecycle**](../24-the-strategic-value-of-the-agent-development-lifecycle/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Describe the Real-Time Architectural Loop](01-describe-the-real-time-architectural-loop/README.md) · 11 questions
   - This unit explains how Agentforce Voice turns a caller's speech into an intelligent spoken reply in real time. It covers the three-component loop (speech-to-text, the Atlas Reasoning Engine with an LLM, and text-to-speech), the supporting pieces (SCRT, the Generative AI Gateway, MCP servers, Metadata Grounding), and the differentiators you would explain to a technical buyer: interruption handling, ultra-low latency, pronunciation dictionaries, and seamless handoffs. It also covers language availability, the five reasons Agentforce Voice is different, and a demo call that lets you map what you hear to the architecture. Voice is harder than chat because of latency, verbal nuances (filler words, false starts, background noise) and telephony integration.
2. [2️⃣ Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio](02-preview-and-test-voice-agents-in-agentforce-builder-and-agen/README.md) · 10 questions
   - This unit explains how to preview, test, debug and monitor Agentforce Voice agents. It separates two workspaces. Agentforce Builder is the low-code design environment where agents are created and refined. Agentforce Studio is the full development workspace around it, covering build, test, evaluate, observe and steer. The unit covers Canvas and Script views, the Builder console, conversation simulation, Inspect with Granular Trace, the Testing Center, Voice Observability, voice tuning settings and Agentforce Grid. It also covers the Flash Planner end-of-life and how to practise everything in the Simple Demo Org (SDO). The unit takes about 5 minutes to read.
3. [3️⃣ Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows](03-analyze-industry-needs-to-determine-voice-use-cases-and-conv/README.md) · 10 questions
   - This unit teaches you how to turn customer needs into the right Agentforce Voice use case and conversation flow. It covers a Four-Step Translation Framework (map the process, identify the sweet spot with an Impact vs. Complexity Matrix, define user personas, set success metrics), industry mapping examples (Retail, Healthcare, Finance, Real Estate, Supply Chain), customer proof points (Sammons Financial, Engine, Canada Goose, Adecco, Florida Prepaid, Zing Health, Salesforce Customer Zero), how to demo with the Shared Agentforce Demo Environment (ADE), and the principle of starting simple with one clear problem before expanding.
4. [4️⃣ Unlock the Pro-Code Development Suite](04-unlock-the-pro-code-development-suite/README.md) · 9 questions
   - This unit introduces the pro-code development suite for Agentforce Voice. With the shift to Headless 360, developers can build, test and orchestrate Agentforce Voice agents outside the Salesforce UI, in their own local environments. The unit covers four things. Agentforce Labs is an experimental playground. The Agent API with custom connections handles headless channel deployment. Agentforce Vibes 2.0 offers intent-driven development in VS Code, including control of voice personality and brand tone. ADLC skills turn coding agents such as Claude Code or Cursor into Agentforce experts. Learning objectives: identify the pro-code tools for building and extending Agentforce Voice agents, and explain how developers can deploy and test agents outside the Salesforce UI.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Describe the Real-Time Architectural Loop

- [ ] I can state the loop order: STT (Deepgram Nova 3), then Atlas Reasoning Engine plus OpenAI GPT, then TTS (ElevenLabs v3).
- [ ] I can explain why voice is harder than chat: latency, verbal nuances and telephony integration.
- [ ] I can name the four systems of the Agentic Enterprise Architecture: Data 360, Customer 360, Agentforce and Slack.
- [ ] I can explain Metadata Grounding, MCP servers, SCRT/Omni Routing and the Generative AI Gateway.
- [ ] I can list the four differentiators: interruption handling, ultra-low latency, pronunciation dictionaries and seamless handoffs.
- [ ] I can map the demo call experience to each architecture component.
- [ ] I can summarize language availability: English and French GA, Tier 1/2 Beta, Tier 3 in H2, multilingual agents targeting Beta.
- [ ] I can recite the five reasons Agentforce Voice is different.

### Preview and Test Voice Agents in Agentforce Builder and Agentforce Studio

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

### Analyze Industry Needs to Determine Voice Use Cases and Conversation Flows

- [ ] I can list the Four-Step Translation Framework steps.
- [ ] I can explain the Impact vs. Complexity Matrix and where quick wins versus phase 2 items go.
- [ ] I can explain how the skill accelerator (30+ skills, 60+ MCP tools) changes complexity.
- [ ] I can match novice and expert personas to flow styles.
- [ ] I can name the KPIs: case deflection, handle time reduction and CSAT.
- [ ] I can map Retail, Healthcare, Finance, Real Estate and Supply Chain to their roles and key actions.
- [ ] I can recall proof points for Sammons, Engine, Canada Goose, Adecco, Florida Prepaid, Zing Health and Customer Zero.
- [ ] I can describe how to prepare for and run a Shared ADE demo.
- [ ] I can explain why to start with one simple problem.

### Unlock the Pro-Code Development Suite

- [ ] Explain how Headless 360 changes where Agentforce Voice agents can be built and tested.
- [ ] Describe Agentforce Labs: no setup or gating, headless agents with your own APIs and scripts.
- [ ] Explain how the Agent API and metadata-based custom connections return structured JSON to external clients.
- [ ] Describe Agentforce Vibes 2.0: VS Code, provider-agnostic, multi-agent swarms (Claude Sonnet, Claude Opus, GPT-5), Metadata Catalog.
- [ ] State that Vibes 2.0 defines voice personality, tone and speaking style from a local IDE.
- [ ] Name the three ADLC skills (develop, test, observe) and state that they need no Salesforce login.
- [ ] Match each scenario to the right tool.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Voice Essentials](https://trailhead.salesforce.com/content/employee/modules/agentforce-voice-essentials)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **2️⃣2️⃣ Agentforce Deployment Channels**](../22-agentforce-deployment-channels/README.md) · [↪️ Next **2️⃣4️⃣ The Strategic Value of the Agent Development Lifecycle**](../24-the-strategic-value-of-the-agent-development-lifecycle/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
