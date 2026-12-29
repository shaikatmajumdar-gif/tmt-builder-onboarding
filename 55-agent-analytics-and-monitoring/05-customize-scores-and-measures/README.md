# Customize Scores and Measures

> [!NOTE]
>
> Section 5 of 5 · Module [Agent Analytics and Monitoring](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring) · original page: [Customize Scores and Measures](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/customize-scores-and-measures)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to go beyond standard Agent Analytics metrics in Agentforce by customizing scores and measures. Following Alex Wu at Coral Cloud Resorts, you learn the difference between a score (an LLM-produced evaluation of one session or intent, made by a scorer) and a measure (a calculation across many sessions, built in the analytics semantic data model and mapped to a metric on a dashboard). You then walk through planning, creating and activating a custom Guest Sentiment scorer in Agentforce Studio, using the results in Sessions & Intents, and the high-level idea of building a Guest Satisfaction custom measure on top of the scorer. These steps can't be followed in a Trailhead Playground.

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **4️⃣ Monitor Agent Health**](../04-monitor-agent-health/README.md)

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

### 1. Why customize scores and measures

- Standard metrics tell you what happened in a session (deflection, escalations) but not how the guest felt.
- To measure what matters to your business, you customize two things: scores (via scorers) and measures.

### 2. Scores vs. measures

- A score is the result of evaluating a single session (or a single intent within a session). A scorer is the evaluation that produces the score.
- A custom scorer is defined with a prompt template. After a session ends, an LLM reads the conversation, applies your criteria, and attaches the result to that session.
- A measure is a calculation across many sessions. You create it in the analytics semantic data model and can map it to a metric to show on a dashboard, for example the average sentiment score in a time period.
- Score answers 'How did this session go?' at the level of one session or intent; it is seen in the Sessions & Intents table and session details; it is powered by an LLM reading the transcript.
- Measure answers 'How are sessions going overall?' at the level of many sessions aggregated; it is seen in metrics and dashboards in Agent Analytics; it is a formula applied to session and scorer data.
- A scorer creates the raw data (one score per session); a measure turns those scores into a trend you can track, compare and set goals against.

### 3. Scorer output types and standard scorers

- Predefined (fixed) output: a number, Boolean, or one label from a list you define (such as Positive, Neutral, Negative).
- Free-form (open-ended) output: a number, text, date or URL based on your prompt, such as a 1-5 rating or a short summary of a guest's frustration.
- Salesforce provides standard scorers: Abandon Score, Deflection Score and Response Quality Score.
- You can edit a standard scorer directly, or clone one to create a custom version with modified logic.

### 4. Planning a custom scorer

- Good scorers are specific. Decide output type, meaning of each rating, pass threshold and explanation up front.
- Alex chose a number from 1 to 5 (1 strongly negative, 3 neutral or mixed, 5 strongly positive), a pass threshold of 3 or higher, and an explanation citing the guest statement that most influenced the rating.
- Salesforce recommends against numeric scales of 0-1 because LLMs perform poorly on very narrow ranges.

### 5. Creating and activating the scorer

- In Agentforce Studio: Sessions & Intents, select the agent (Excursion Booking), then in the evaluation section of the Session page open the Actions menu and choose Create an AI Scorer.
- Enter a name (Guest Sentiment); the API name fills in automatically. The agent is preset to Excursion_Booking_Agent, and the scorer applies at the session level so it evaluates the whole conversation.
- Set Output Type to Number, which generates a numeric prompt template. With predefined output values, set Minimum 1, Maximum 5, Step 1.
- Adapt the generated prompt template. It tells the LLM to assign exactly one integer 1-5, not infer negative sentiment from the existence of a problem alone, ignore sentiment expressed by the AI agent, return value, set isPassed to true when value is 3, 4 or 5, and explain under explanation.
- The Input Data parameter is required. The merge field {!$SalesforceDataAction:getSession.chatTranscript} supplies the session conversation to the LLM.
- Clicking Activate first saves the scorer as a draft. In the Activate Scorer window set the Session sampling percentage (1 through 100); Alex uses 100 so every session is scored. Click Activate again and version 1 becomes Active.
- An active scorer scores data collected from that point forward, not earlier sessions.

### 6. Operational facts about scorers

- Scorers run after a session ends, so they don't slow live conversations.
- Salesforce absorbs the cost of the LLM calls for standard and custom scorers.
- Each org is limited to 50,000 scoring requests per day.
- Agentforce and custom scorer creation aren't available in the Trailhead Playground.

### 7. Putting scores to work

- Sessions & Intents gains a Guest Sentiment column with a 1-5 score per session.
- Alex filters to scores of 2 or lower, spots patterns (mostly weekend Water Activities Booking sessions), opens a low-scoring session where the score and explanation appear in session details, and uses findings to refine subagent instructions.
- The payoff is finding unhappy guests in seconds instead of reading transcripts one at a time.

### 8. Creating a custom measure

- A custom measure supports the scorer: Alex wants a Guest Satisfaction metric reporting the average of the Guest Sentiment score across sessions.
- He then adds the metric to a dashboard in Agentforce Studio for admins and stakeholders.
- The end-to-end steps are in Salesforce Help: Customize Agentforce Observability.
- Once created, the metric sits beside deflection and escalation; you can compare by subagent, watch it after agent updates, and create an alert on it. The scorer flags the individual guest; the measure tracks the whole guest population.
- Names and formulas in Help examples are illustrative; adapt them to your own data model, scorer criteria and reporting needs.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Score | The result of evaluating a single session (or a single intent within a session). |
| Scorer | The evaluation that produces a score; a custom scorer is defined with a prompt template and run by an LLM after a session ends. |
| Measure | A calculation across many sessions, created in the analytics semantic data model and mappable to a metric on a dashboard. |
| Predefined (fixed) output | Scorer output that is a number, Boolean, or one label from a list you define. |
| Free-form (open-ended) output | Scorer output that is a number, text, date or URL based on your prompt. |
| Session sampling percentage | A value from 1 through 100 set at activation that determines what share of sessions get scored. |
| Standard scorers | Out-of-the-box scorers: Abandon Score, Deflection Score and Response Quality Score. |
| Sessions & Intents | The Agentforce Studio area where scores appear as columns in the sessions table and in session details. |
| Input Data merge field | The required parameter {!$SalesforceDataAction:getSession.chatTranscript} that passes the session conversation to the LLM. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Abbreviated Guest Sentiment scorer prompt

```text
You are evaluating the customer's sentiment in a conversation between
a customer and an AI agent.
Assign exactly one integer from 1 to 5:
1 - Strongly negative
2 - Negative
3 - Neutral or mixed
4 - Positive
5 - Strongly positive
Do not infer negative sentiment from the existence of a problem alone.
Ignore any sentiment expressed by the AI agent.
Return "value" as an integer from 1 to 5. Set "isPassed" to true when
"value" is 3, 4, or 5. Explain the rating under "explanation".
### Input Data
Conversation Transcript:
{!$SalesforceDataAction:getSession.chatTranscript}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define score, scorer and measure, and explain how they differ in level, creation method and where they appear.
- [ ] Name the three standard scorers and explain that you can edit or clone them.
- [ ] List predefined vs. free-form scorer output types.
- [ ] Recall the planning choices for a scorer: output type, rating meaning, pass threshold, explanation.
- [ ] Describe the path: Agentforce Studio > Sessions & Intents > agent > Actions > Create an AI Scorer.
- [ ] Remember the Number settings (Min 1, Max 5, Step 1) and why not to use 0-1.
- [ ] Know the required Input Data merge field for the transcript.
- [ ] Know that activation involves a draft save, a session sampling percentage (1-100), and only affects future sessions.
- [ ] Recall limits: runs after session end, Salesforce absorbs LLM cost, 50,000 scoring requests per day per org.
- [ ] Explain how to use scores in Sessions & Intents (filter, spot patterns, open details, refine instructions).
- [ ] Describe the high-level custom measure flow: semantic data model measure, mapped to a metric, added to a dashboard, with alerts possible.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Alex wants to track the average guest sentiment across all Excursion Booking sessions each week. What does he need?

- [ ] A. A standard scorer that evaluates each session
- [ ] B. A prompt template that runs during live conversations
- [x] **C. A custom measure that aggregates scorer results across sessions** ✅
- [ ] D. A sampling percentage set to 100

**Answer:** C

> [!TIP]
>
> **Why:** A measure is a calculation across many sessions, so a custom measure averaging the scorer results gives a trackable weekly number. A standard scorer evaluates single sessions, scorers run after sessions end (not during live conversations), and a sampling percentage only controls how many sessions are scored.

### Question 2

Alex publishes his Guest Sentiment scorer. What must he do to have the scorer evaluate the Excursion Booking agent's sessions?

- [ ] A. Clone a standard scorer
- [x] **B. Activate the scorer for the agent** ✅
- [ ] C. Edit the Service Agent Analytics Extension SDM
- [ ] D. Wait for the clustering pipeline to run

**Answer:** B

> [!TIP]
>
> **Why:** Scoring begins only once the scorer is activated (status Active). Cloning is optional for creating a custom version, editing the SDM relates to measures, and clustering isn't required for scorers.

### Question 3

Which statement best describes a score?

- [ ] A. A calculation across many sessions shown on a dashboard
- [x] **B. The result of evaluating a single session or a single intent within a session** ✅
- [ ] C. A formula in the semantic data model
- [ ] D. A label applied to an agent version

**Answer:** B

> [!TIP]
>
> **Why:** A score evaluates one session or intent. Aggregations across many sessions are measures, which use formulas in the semantic data model.

### Question 4

Which are valid kinds of scorer output? (Select all that apply.)

- [x] **A. A Boolean value** ✅
- [x] **B. One label from a list you define** ✅
- [x] **C. A URL from a free-form prompt** ✅
- [ ] D. A video recording

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Predefined output can be a number, Boolean or one label from a list; free-form output can be a number, text, date or URL. Video isn't an output type.

### Question 5

Why did Alex use a 1-5 scale instead of 0-1?

- [x] **A. Salesforce recommends against numeric scales of 0-1 because LLMs perform poorly on very narrow ranges** ✅
- [ ] B. 0-1 scales cannot be stored
- [ ] C. 1-5 scales avoid the daily scoring limit
- [ ] D. Measures only accept 1-5 values

**Answer:** A

> [!TIP]
>
> **Why:** The unit states Salesforce recommends against 0-1 numeric scales because LLMs do poorly on very narrow ranges. The other reasons are invented.

### Question 6

What does the merge field {!$SalesforceDataAction:getSession.chatTranscript} do in the scorer prompt?

- [ ] A. Sets the sampling percentage
- [x] **B. Supplies the session conversation to the LLM as required Input Data** ✅
- [ ] C. Maps the scorer to a dashboard
- [ ] D. Defines the pass threshold

**Answer:** B

> [!TIP]
>
> **Why:** The Input Data parameter is required, and this merge field passes the conversation transcript to the LLM so it can evaluate it.

### Question 7

Alex activates the Guest Sentiment scorer today. Which sessions will it score?

- [ ] A. All sessions from the past year
- [ ] B. Only sessions from before activation
- [x] **C. Data collected for the agent from activation forward, not earlier sessions** ✅
- [ ] D. Only sessions escalated to humans

**Answer:** C

> [!TIP]
>
> **Why:** An active scorer scores data collected from that point forward and doesn't score earlier sessions.

### Question 8

Which facts about running scorers are true? (Select all that apply.)

- [x] **A. They run after a session ends, so they don't slow live conversations** ✅
- [x] **B. Salesforce absorbs the LLM call cost for standard and custom scorers** ✅
- [x] **C. Each org is limited to 50,000 scoring requests per day** ✅
- [ ] D. They can be built and tried in any Trailhead Playground

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are stated in the unit. Agentforce and custom scorer creation aren't available in the Trailhead Playground.

### Question 9

Where does Alex first see the Guest Sentiment score after activation?

- [x] **A. In a Guest Sentiment column in the Sessions & Intents table and in session details** ✅
- [ ] B. Only in a dashboard metric
- [ ] C. In the Setup audit trail
- [ ] D. In the agent's topic instructions

**Answer:** A

> [!TIP]
>
> **Why:** Scores appear in the Sessions & Intents table and session details; dashboards show measures/metrics, which require a custom measure.

### Question 10

Alex's Guest Satisfaction metric reports the average Guest Sentiment score. How do the scorer and the measure relate?

- [ ] A. The measure replaces the scorer
- [x] **B. The scorer produces one score per session and the measure aggregates those scores into a trackable trend** ✅
- [ ] C. The scorer aggregates and the measure evaluates single sessions
- [ ] D. They are unrelated

**Answer:** B

> [!TIP]
>
> **Why:** The scorer creates the raw per-session data; the measure turns it into a metric you can compare, alert on and set goals against.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | C |
| 8 | A, B, C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Scores and Measures](https://trailhead.salesforce.com/content/learn/modules/agent-analytics-and-monitoring/customize-scores-and-measures)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agent Analytics and Monitoring**](../README.md) · [⬅️ Previous **4️⃣ Monitor Agent Health**](../04-monitor-agent-health/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
