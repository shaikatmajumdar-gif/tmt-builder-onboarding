# Investigate Agent Sessions and Intents

> [!NOTE]
>
> Section 3 of 5 · Module [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring) · original page: [Investigate Agent Sessions and Intents](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/investigate-agent-sessions-and-intents)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use the Sessions & Intents page in Agentforce Studio to drill from aggregate Agent Analytics metrics down to individual agent-user sessions and intents. You learn how to open the page and filter it, how processed and unprocessed sessions differ, how the intent and clustering pipelines work, what each column of the Sessions table means, and how to read a single conversation (chat log, Interaction Summary, and Trace). A Coral Cloud Resorts case study follows Alex as he finds and fixes a knowledge-base problem behind a poorly performing Cancellation & Rescheduling subagent.

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **2️⃣ Monitor Agent Metrics and Scores**](../02-monitor-agent-metrics-and-scores/README.md) · [↪️ Next **4️⃣ Monitor Agent Health**](../04-monitor-agent-health/README.md)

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

### 1. Launching Sessions & Intents

- From the App Launcher, find and select Agentforce Studio, then select Agents.
- In the Explorer, under Observe & Optimize, select Sessions & Intents.
- Sessions & Intents lets you drill into individual sessions and agent-user interactions at the intent level.
- Use the filter bar, as in Agent Analytics, to scope the data on the page (for example by subagent, session outcome, or quality score).

### 2. Processed vs. unprocessed sessions

- The page has two tabs: Processed Sessions and Unprocessed Sessions.
- Processed sessions have been completely processed by two sequential pipelines: the Intent Pipeline and then the Clustering Pipeline.
- Intent Pipeline: analyzes closed sessions and extracts intents (what the user was trying to accomplish within a set of turns). Intent generation typically takes 4-5 hours after a session closes.
- Clustering Pipeline: groups similar intents across sessions, assigns cluster tags, and makes tagged intents visible in the session trace. It runs weekly, so tags for a brand-new topic area do not appear until the weekly run.
- A cluster tag is created only when the pipeline finds at least 10 semantically similar intents, so some intents stay untagged (the Intent Tag column is blank).
- Processed sessions are ready for analysis: intents extracted, cluster tags assigned, quality scores calculated. Clicking an intent in the trace opens its Interaction Summary with performance metrics, triggered subagents and actions, and Quality Score Reasoning.
- Unprocessed sessions are still active, recently closed, or not completely processed. A blue banner shows when processing is in progress.
- You can use the Trace tab to investigate an unprocessed session immediately, without waiting for processing.
- If you cannot find a session under Processed Sessions, check Unprocessed Sessions.

### 3. The Sessions table

- Each row is one agent-user session.
- Session ID / Timestamp: unique identifier and start time.
- Session Duration: total duration. Session Outcome: outcome of the session (for example Escalated).
- Custom Scorers (Beta): custom scorer labels and scores for the session.
- Intent Summary: LLM-generated summary of what the user was trying to accomplish. Response Summary: how the agent responded.
- Subagents: which subagents were invoked. Actions: actions run (for example Retrieve Knowledge, Get User, Authenticate User).
- Intent Tag: cluster tag (for example Cancellation Request, Order Status); blank when untagged.
- Quality Score: color-coded High / Medium / Low with a numeric value.
- Sessions created via email in real time are not reflected in the Sessions & Intents table.
- For Chat sessions only, the log shows total session duration at the top, per-response duration for each agent reply, and a processing time breakdown (time reasoning versus time taking actions).

### 4. Exploring an individual conversation

- Click the Session ID to open the session page. The top shows the start timestamp, the Session ID, and a download transcript button.
- Left panel (chat): full conversation with timestamps on every message, color-coded bubbles (user on the right, agent on the left), a quality badge on agent responses once processed (for example Quality: High/Low), and agent completion time per response (for example Agent (Complete: 1 sec)).
- For voice sessions, the left panel shows the transcript plus an integrated audio player with playback controls.
- Right panel has two tabs: Interaction Summary and Trace.

### 5. Interaction Summary tab

- Agent Name: the agent that handled the interaction.
- Average Agent Latency: average response time for the intent, in milliseconds.
- Total Interactions: number of turns in the intent. Intent Duration: how long the intent lasted.
- Topics Triggered: subagents invoked. Intent Tag: cluster tag. Actions Triggered: actions executed.
- Quality Score: color-coded High/Medium/Low badge.
- Quality Score Reasoning: LLM explanation of why the score was assigned. It is the most actionable field for knowing exactly what to fix.

### 6. Trace tab

- Shows a time-ordered record of every processing step the agent took, with the duration of each step.
- Use it to follow the exact sequence from user input to final response, see where time was spent (intent recognition, subagent routing, retrievals, variable updates, action execution), and identify where behavior diverged from what you configured in Agentforce Builder.
- Nested trace steps can be expanded to drill into subagent delegation.
- Visible steps: topic (subagent) identification, actions (with type and icon), agent routing, variable updates, retrieval steps, response generation.
- Each step shows a status indicator (green check = success) and timing.

### 7. Case study: Alex at Coral Cloud Resorts

- Agent Analytics showed Cancellation & Rescheduling with a quality score of 2.8/5 (overall 3.4/5) and a 67% escalation rate across 423 sessions (others 28-42%). Sub-scores: Answer Faithfulness 0.54, Answer Relevance 0.68, Context Relevance 0.71. Low faithfulness suggested answers not aligned with the knowledge base.
- In Sessions & Intents Alex filtered by Subagent = Cancellation & Rescheduling, Session Outcome = Escalated, Quality Score = Low (1.0-3.0), then opened the top 10 escalated sessions.
- Session 1 (2.2): hurricane question got generic 48-hour and 24-hour policy answers; Quality Score Reasoning flagged inconsistency; the trace showed two separate Retrieve Knowledge calls (Excursion Cancellation Policy and Rescheduling Guidelines).
- Session 2 (1.9): illness/medical exception question; trace showed only the basic cancellation article retrieved, never medical exception info.
- Session 3 (2.5): travel insurance impact on cancellation was ignored.
- Root cause: fragmented, overlapping knowledge articles with missing exception scenarios (illness, family emergencies, insurance for cancellations) and an ambiguous weather policy (only resort-initiated cancellations).
- Fixes: a single comprehensive article, Complete Excursion Cancellation & Rescheduling Policy; old articles archived so only the new one is retrieved; subagent instructions updated to ask about travel insurance and reason for cancelling and to ground answers in the full policy; tested in Agentforce Testing Center, then deployed.
- Results after three weeks: quality 4.3/5 (from 2.8), Answer Faithfulness 0.91 (from 0.54), escalation rate 28% (from 67%), sessions 447 (from 423). Sampling 15 sessions confirmed consistent retrieval of the single article and correct handling of weather, medical, and insurance questions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Sessions & Intents | Page under Observe & Optimize in Agentforce Studio for drilling into individual sessions and intent-level interactions. |
| Processed Sessions | Sessions fully handled by the intent and clustering pipelines, with intents, tags and quality scores available. |
| Unprocessed Sessions | Sessions that are active, recently closed, or not yet completely processed; the Trace tab is still usable. |
| Intent Pipeline | Pipeline that analyzes closed sessions and extracts intents; typically takes 4-5 hours after a session closes. |
| Clustering Pipeline | Weekly pipeline that groups similar intents across sessions and assigns cluster tags (needs at least 10 semantically similar intents). |
| Intent Tag | Cluster tag assigned to an intent, such as Cancellation Request; blank if untagged. |
| Intent Summary | LLM-generated summary of what the user was trying to accomplish. |
| Quality Score Reasoning | LLM explanation of why a quality score was assigned; the most actionable field for deciding what to fix. |
| Interaction Summary | Right-panel tab giving a structured breakdown of a selected intent (agent, latency, interactions, duration, subagents, actions, tag, quality). |
| Trace tab | Time-ordered record of each processing step the agent took, with duration and status, used to debug behavior. |
| Answer Faithfulness | Quality sub-score indicating how well agent answers align with knowledge base content. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can navigate to Sessions & Intents (Agentforce Studio > Agents > Observe & Optimize).
- [ ] I can explain the difference between Processed and Unprocessed Sessions.
- [ ] I can describe the Intent Pipeline (4-5 hours after close) and Clustering Pipeline (weekly, needs at least 10 similar intents).
- [ ] I can list the Sessions table columns and what each means.
- [ ] I know email sessions in real time are not reflected in the table.
- [ ] I can describe the chat log left panel and voice transcript with audio player.
- [ ] I can list Interaction Summary fields and say why Quality Score Reasoning matters.
- [ ] I can explain what the Trace tab shows and how to use it to debug.
- [ ] I can retell Alex's case: diagnosis, root cause, fixes, and results.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

You navigate to the Sessions & Intents page and notice some sessions are labeled as “Unprocessed.” What does this mean?

- [ ] A. These sessions have failed quality score evaluation and need manual review.
- [x] **B. These sessions are still active or recently closed and haven’t been fully processed by the intent and clustering pipelines.** ✅
- [ ] C. These sessions were abandoned by users before the agent could respond.
- [ ] D. These sessions contain errors that prevented the agent from completing the conversation.

**Answer:** B

> [!TIP]
>
> **Why:** Unprocessed sessions are active, recently closed, or not yet completely processed by the intent and clustering pipelines. It is not a failure or abandonment status, and the Trace tab can still be used on them.

### Question 2

While reviewing the Trace tab for a session, you want to understand why the agent failed to book an excursion. What information can you find in the trace?

- [x] **A. The sequence of actions the agent attempted, the inputs provided to each action, and the outputs returned.** ✅
- [ ] B. The user’s demographic information and purchase history.
- [ ] C. A summary of all other sessions from the same user.
- [ ] D. Suggestions for how to optimize the agent's response time.

**Answer:** A

> [!TIP]
>
> **Why:** The trace is a time-ordered record of every step the agent took (actions, routing, retrievals, variable updates, response generation) with status and timing. It does not contain user demographics, other sessions, or optimization suggestions.

### Question 3

How long does intent generation typically take after a session closes?

- [ ] A. Immediately
- [x] **B. 4-5 hours** ✅
- [ ] C. About 24 hours
- [ ] D. One week

**Answer:** B

> [!TIP]
>
> **Why:** The Intent Pipeline typically takes 4-5 hours after a session closes. The weekly cadence belongs to the Clustering Pipeline.

### Question 4

Why might an intent in a processed session have a blank Intent Tag?

- [ ] A. The session was created over email.
- [x] **B. The clustering pipeline only creates a cluster tag when it finds at least 10 semantically similar intents.** ✅
- [ ] C. The agent failed to respond.
- [ ] D. The quality score was High.

**Answer:** B

> [!TIP]
>
> **Why:** Cluster tags need at least 10 semantically similar intents; otherwise the intent is untagged. Quality score does not determine tagging.

### Question 5

Which Interaction Summary field is described as the most actionable for knowing exactly what to fix?

- [ ] A. Average Agent Latency
- [ ] B. Total Interactions
- [x] **C. Quality Score Reasoning** ✅
- [ ] D. Intent Duration

**Answer:** C

> [!TIP]
>
> **Why:** Quality Score Reasoning is an LLM explanation of why the score was assigned, pointing to the specific problem.

### Question 6

Which are steps visible in the Trace tab?

- [x] **A. Topic (subagent) identification** ✅
- [x] **B. Retrieval steps** ✅
- [x] **C. Variable updates** ✅
- [ ] D. User credit card details
- [x] **E. Response generation** ✅

**Answer:** A, B, C, E

> [!TIP]
>
> **Why:** The trace shows subagent identification, actions, routing, variable updates, retrieval steps and response generation. It does not show payment details.

### Question 7

You can't find a recently ended session under Processed Sessions. What should you do?

- [ ] A. Assume it was deleted.
- [x] **B. Check the Unprocessed Sessions tab, where it may still be processing.** ✅
- [ ] C. Wait for the weekly clustering run before looking at it.
- [ ] D. Re-run the agent.

**Answer:** B

> [!TIP]
>
> **Why:** Sessions not yet fully processed appear under Unprocessed Sessions, and you can use the Trace tab right away.

### Question 8

In Alex's investigation, what was the root cause of the low Answer Faithfulness (0.54) for Cancellation & Rescheduling?

- [ ] A. The agent's latency was too high.
- [x] **B. The agent synthesized answers from multiple fragmented, incomplete knowledge articles, producing inconsistent responses.** ✅
- [ ] C. Users were using voice instead of chat.
- [ ] D. Clustering tags were missing.

**Answer:** B

> [!TIP]
>
> **Why:** Traces showed separate cancellation and rescheduling articles retrieved, with missing exception scenarios and ambiguous weather policy, causing inconsistent answers.

### Question 9

Which statements about Chat-only duration metrics are correct?

- [x] **A. Total session duration appears at the top of the transcript.** ✅
- [x] **B. Each agent reply shows its own duration.** ✅
- [x] **C. Processing time is broken down into reasoning versus taking actions.** ✅
- [ ] D. These metrics are shown for voice sessions as an audio waveform only.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** For Chat sessions the log shows total duration, per-response duration, and a reasoning vs. action time breakdown. Voice sessions instead show a transcript with an audio player.

### Question 10

Which filters did Alex apply to find the sessions to investigate?

- [x] **A. Subagent: Cancellation & Rescheduling; Session Outcome: Escalated; Quality Score: Low (1.0–3.0)** ✅
- [ ] B. Subagent: Order Management; Session Outcome: Resolved; Quality Score: High
- [ ] C. Intent Tag: Order Status only
- [ ] D. Channel: Email only

**Answer:** A

> [!TIP]
>
> **Why:** He scoped to the underperforming subagent, escalated outcomes and low quality scores, then opened the top 10 sessions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | A, B, C, E |
| 7 | B |
| 8 | B |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Investigate Agent Sessions and Intents](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/investigate-agent-sessions-and-intents)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **2️⃣ Monitor Agent Metrics and Scores**](../02-monitor-agent-metrics-and-scores/README.md) · [↪️ Next **4️⃣ Monitor Agent Health**](../04-monitor-agent-health/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
