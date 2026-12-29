# Agentforce Testing Center

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing) · 4 sections · 39 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣3️⃣ Agentforce Testing Tools and Strategies**](../53-agentforce-testing-tools-and-strategies/README.md) · [↪️ Next **5️⃣5️⃣ Agent Analytics and Monitoring**](../55-agent-analytics-and-monitoring/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Trust Your Agents](01-trust-your-agents/README.md) · 10 questions
   - This unit explains why testing is the foundation of trust for Agentforce agents and how the Agentforce Testing Center helps you test them. It covers the challenges of testing generative AI (nondeterminism, lack of scalability in manual testing, safety and ethics, and no standards), the difference between manual testing in Agentforce Builder and automated batch testing in the Agentforce Testing Center, how to deploy tested agents to production, and the cost, security and limit considerations to keep in mind. The unit takes about 5 minutes. It notes that the new agent builder became generally available in February 2026, and that this badge uses the legacy builder for the second unit and the new builder for the third and fourth.
2. [2️⃣ Set Up Testing Criteria](02-set-up-testing-criteria/README.md) · 10 questions
   - This unit explains how to prepare test criteria for an Agentforce agent in the Agentforce Testing Center. You learn why you test (to reach an acceptable level of risk), the difference between positive and negative testing, how to set up a Developer Edition org with Agentforce Testing Center, how to turn on Agentforce, which permissions are needed, how to download the CSV testing template, what each column means, and how to create and save a test suite. The hands-on challenge is worth 500 points.
3. [3️⃣ Use AI to Generate Tests](03-use-ai-to-generate-tests/README.md) · 9 questions
   - This unit shows how to use AI in Agentforce Studio Tests to generate synthetic test cases (interactions) from an agent's subagents and actions, then run them as a batch to see which subagents and actions the agent chooses. You learn what makes a good test dataset (volume, diversity, quality), the steps to create a generated test suite, and the cautions about credits and CRM data. The unit ends with a hands-on challenge worth 500 points in your Developer Edition org.
4. [4️⃣ View Test Results](04-view-test-results/README.md) · 10 questions
   - This unit shows you how to open and read the results of an Agentforce test run in Agentforce Studio. It then shows how to troubleshoot a failed test by manually trying the same utterance in Agentforce Builder. It closes with the benefits of repeated testing, including positive and negative test criteria and test-driven development (TDD) for agents. The example continues from the previous unit's test suite, `Generated Test Agentforce v1`, run against the Einstein Copilot or Agentforce (Default) agent.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Trust Your Agents

- [ ] I can explain why testing underpins trust at Salesforce.
- [ ] I can list the four challenges of testing agentic AI.
- [ ] I can describe what the Agentforce Testing Center does and why it uses sandboxes.
- [ ] I can compare manual testing in Agentforce Builder with automated batch testing.
- [ ] I can define an utterance and explain how batches of tests are built.
- [ ] I can describe performance testing.
- [ ] I can name the tools for deploying tested agents to production.
- [ ] I can state the cost, security and limit considerations, including 10 test jobs in 10 hours and 1000 test cases per test.

### Set Up Testing Criteria

- [ ] I can explain positive versus negative testing with an example.
- [ ] I know how to turn on Agentforce in the Developer Edition org.
- [ ] I know the permissions needed for the legacy and new Testing Centers.
- [ ] I can list the steps to download testing_template.csv.
- [ ] I can name the five CSV columns and say what each is for.
- [ ] I remember that subagents and actions use API names, and the Expected Actions list format.
- [ ] I know that only Utterance plus one other column is required and that empty values fail.
- [ ] I know to run tests only in a sandbox because they use credits and can modify data.
- [ ] I can create and save a new test suite by uploading a CSV.

### Use AI to Generate Tests

- [ ] Explain why AI-generated tests save time over manual testing
- [ ] Recall volume, diversity and quality
- [ ] List the steps from App Launcher to Run Test
- [ ] Know where to set positive/negative mix (Test Focus)
- [ ] Remember tests use credits and can change CRM data, so use a sandbox
- [ ] Know that the challenge uses the Developer Edition org from the previous unit and is worth 500 points

### View Test Results

- [ ] I can navigate to Run History for a test suite in Agentforce Studio.
- [ ] I can name the Test Results columns and explain View Session, Preview, and JSON.
- [ ] I know Actual Actions are the actions the agent ran.
- [ ] I can open an agent in Agentforce Builder and manually test an utterance in Conversation Preview.
- [ ] I can explain the three options for handling a failed test.
- [ ] I can explain positive and negative tests and TDD for agents.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Testing Center](https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣3️⃣ Agentforce Testing Tools and Strategies**](../53-agentforce-testing-tools-and-strategies/README.md) · [↪️ Next **5️⃣5️⃣ Agent Analytics and Monitoring**](../55-agent-analytics-and-monitoring/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
