# Agentforce Testing Tools and Strategies

> [!NOTE]
>
> Study guide for the Trailhead module [Agentforce Testing Tools and Strategies](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies) · 2 sections · 19 quiz questions.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣2️⃣ Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../52-hands-on-workshop-next-generation-agentforce-builder-with-ag/README.md) · [↪️ Next **5️⃣4️⃣ Agentforce Testing Center**](../54-agentforce-testing-center/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Explore Agent Testing Tools and Considerations](01-explore-agent-testing-tools-and-considerations/README.md) · 10 questions
   - This unit explains why agents need testing, which Agentforce Studio tools you can use to test and troubleshoot them, and what to keep in mind because agent behavior is probabilistic rather than deterministic. You learn two levels of testing: preview testing in Agentforce Builder (Preview panel, Simulate and Live Test modes, Interaction Summary, plan canvas, Agentforce Session Tracing) and testing at scale in Agentforce Studio Test Suites (Beta). You also learn the key testing considerations: deciding when an agent is production-ready, testing only in a sandbox, evaluating responses against several criteria, and the cost of running tests.
2. [2️⃣ Refine Your Agents Using a Five-Step Testing Strategy](02-refine-your-agents-using-a-five-step-testing-strategy/README.md) · 9 questions
   - This unit explains why you need a testing strategy before you test an Agentforce agent, and walks through the five-step AI Agent Testing Loop. The loop covers identifying test scenarios and creating test data, setting evaluation parameters, running tests, validating results with a human, and reviewing results to iterate. It applies after you have manually tested and refined the agent in Agentforce Builder. The unit also explains why you must retest agents as data, permissions and business processes change. The running example is the Coral Cloud Service agent. The quiz scenario is Maria at Global Stay Resorts.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Explore Agent Testing Tools and Considerations

- [ ] I can explain why testing should validate the audience, scope, use cases, guardrails, and tasks defined during planning.
- [ ] I can describe Preview, including Simulate (mock data) vs. Live Test (real data).
- [ ] I can explain what Interaction Summary, the plan canvas, and Agentforce Session Tracing show, and that Session Tracing requires Data 360.
- [ ] I can open Test Suites (Beta) via App Launcher > Agentforce Studio > Tests, and explain why batch testing is needed.
- [ ] I know Test Suites input can be a natural-language .csv or AI-generated, and what the results show.
- [ ] I can describe how to investigate a failed test input using Preview and the plan canvas.
- [ ] I can contrast deterministic traditional testing with probabilistic agent testing.
- [ ] I can explain how to set a production-ready baseline, using human accuracy as a starting point.
- [ ] I know to always test in a sandbox because tests can modify CRM data.
- [ ] I can match each testing consideration (instructions, accuracy, grounding, brand voice, speed, bias/toxicity, reliability) to ways to refine the agent.
- [ ] I know Test Suites runs can consume billable requests or credits.

### Refine Your Agents Using a Five-Step Testing Strategy

- [ ] Explain why a testing strategy matters before testing.
- [ ] List the five steps of the AI Agent Testing Loop in order.
- [ ] Name the three attributes of a good test input set: volume, diversity, quality.
- [ ] Recall that Test Suites (Beta) uses .csv files and can generate cases with AI via Create test suite.
- [ ] Recall the recommendation to start with 10 or 20 generated scenarios.
- [ ] List the four parts of a test case: Utterance, Expected Subagent, Expected Actions, Expected Response.
- [ ] Describe the four-screen New Test workflow and the role of context variables.
- [ ] Explain why human validation is needed after automated results.
- [ ] List what to refine during iteration: subagents, actions and instructions. Note that testing can also expose outdated data or permission issues.
- [ ] List the factors that call for retesting.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Agentforce Testing Tools and Strategies](https://trailhead.salesforce.com/content/learn/modules/agentforce-testing-tools-and-strategies)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Trailhead study guides**](../README.md) · [⬅️ Previous **5️⃣2️⃣ Hands-on Workshop: Next-Generation Agentforce Builder with Agent Script**](../52-hands-on-workshop-next-generation-agentforce-builder-with-ag/README.md) · [↪️ Next **5️⃣4️⃣ Agentforce Testing Center**](../54-agentforce-testing-center/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
