# Conduct Technical Discovery for Scale Test

> [!NOTE]
>
> Section 2 of 2 · Module [Scale Test: Features, Configuration, and Discovery Best Practices](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices) · original page: [Conduct Technical Discovery for Scale Test](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices/conduct-technical-discovery-for-scale-test)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit teaches you how to run a technical discovery conversation for Scale Test. Scale Test lets customers validate their implementation at production-like load before go live, so they avoid downtime, lost revenue, data loss and reputational damage. You learn who the key personas are (IT Leader and CISO) and which accounts to target. You learn the discovery questions to ask and why each one matters. You learn how to handle five common objections using Why Change, Why Salesforce and Why Now. You also learn the five-step Scale Test customer journey (Optimize, Plan, Set Up, Execute, Analyze) and see an internal-only deal win from a global travel marketplace.

---
---

[↩️ Back to **Scale Test: Features, Configuration, and Discovery Best Practices**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Configuration Best Practices**](../01-articulate-features-and-configuration-best-practices/README.md)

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

### 1. Why Scale Test matters

- Customers who release often, run complex custom code or use generative AI need to validate changes before go live to avoid system failures.
- Scale Test tests the overall implementation at scale, which helps avoid business downtime. Downtime leads to lost revenue, a damaged competitive advantage, the risk of data loss, and loss of trust and reputation.
- It fits customers with heavy downstream integrations or an upcoming seasonal surge.

### 2. Know your customer: personas

- IT Leader: prioritizes smooth project rollouts and wants to avoid performance bottlenecks that cause implementation delays and post-go-live outages. Scale Test is a proactive risk mitigation tool that supports platform stability and operational efficiency. It validates that the architecture can handle future growth and lowers overall operating costs.
- Chief Information Security Officer (CISO): prioritizes data integrity and regulatory compliance. They need to find vulnerabilities such as race conditions or data corruption that appear under high load. Scale Test validates security controls and data integrity at peak usage and provides audit and compliance support.

### 3. Additional target accounts

- Highly regulated GovCloud accounts, where mission-critical stability and strict compliance come first.
- Customers planning a new implementation go live, a large user rollout or a significant business transformation in the coming months.
- Customers signaling a need for more power, such as requesting increased capacity or performance support.
- Customers with technical friction (row-locks, Apex concurrency errors, timeouts) are immediate candidates because their user experience is deteriorating.

### 4. Discovery questions and why you ask them

- Footprint questions (how big is your Salesforce footprint, how many users on your biggest org, how many clouds): determine complexity and the potential for multilayered integration bottlenecks.
- New implementations in the next 4-6 months, and whether they are optimized enough to launch: identify go-live risk and create urgency for proactive testing.
- Full copy sandbox today, and is it used for performance testing: validates technical prerequisites and uncovers the performance gap in their current agent and application lifecycle management (ALM).
- Highest logins per second or minute on a peak day: establishes a baseline for current limits and helps set targets for the Scale Test booking.
- Was performance up to expectations, and did you see Apex concurrency errors, row-lock errors or page timeouts: connects historical performance failures to the specific solutions Scale Test provides.
- Primary goals (response times, more concurrent users, reliability at peak): define the success criteria and KPIs the product team needs for test validation.
- How many peak active users can the implementation handle before performance declines: forces the customer to acknowledge the wall they may hit without scale validation.
- Bookmark the Salesforce Help Scale Test FAQ for common customer questions.

### 5. Objection handling framework

- Ground the conversation in three pillars. Why Change: standard sandboxes are insufficient for peak loads. Why Salesforce: Scale Test is the only natively integrated solution that provides production-like infrastructure. Why Now: the rising complexity of AI-driven applications makes the risk of failure higher than ever.
- Most objections stem from a misunderstanding of the performance gap, which is the difference between data replication and infrastructure capacity.
- Treat objections as opportunities to learn more, and pair each response with a strategic follow-up question.

### 6. Common objections and responses

- 'We already have a Full Copy Sandbox': Full Copy Sandboxes replicate data but run on limited infrastructure that cannot match production capacity. Scale Test enhances the sandbox with production-like processing power to prevent throttling. Follow up: how do you handle sudden traffic spikes, and how many peak active users can you handle before throttling?
- 'We can use external tools like JMeter': Scale Test offers client- and server-side live monitoring and gives intelligent insights on workload and server-side impact. Follow up: what are your primary goals (response times, concurrent users, reliability)?
- 'It seems expensive': the cost of a failed go live (lost revenue, emergency fixes) far outweighs the investment, and one successful validation can protect hundreds of thousands of dollars in platform value. Follow up: have you hit row-lock errors or timeouts on a peak day, and what did that cost?
- 'We are focused on AI/Agentforce': AI workloads are the most critical to validate because agents interact with data unpredictably and create hotspots that Scale Test can identify before production. Follow up: is your AI implementation optimized enough to launch without performance risk?
- 'We can extrapolate from smaller tests': extrapolation is never accurate because it cannot predict surprise architectural breaks that only appear at 100% volume. Follow up: how do you validate that performance stays linear from 100 to 20,000 concurrent users?
- Combining technical reality with business ROI shows that scale testing is a vital part of a risk-aware ALM strategy, not a nice-to-have.

### 7. Scale Test customer journey

- The journey is a repeatable, five-step process that integrates into the ALM for continuous optimization.
- Step 1, Optimize: a quick tune-up to find antipatterns (coding habits that slow things down during traffic spikes) and fix them early.
- Step 2, Plan: identify hotspots, the frequent touchpoints or complex processes where most users spend their time, and focus testing there.
- Step 3, Set Up: prepare test data and integration points so the sandbox reflects reality. Record test scripts and build workloads that represent real user interactions.
- Step 4, Execute: use the Test Scheduler to book a 24-hour window to generate high-scale load on the sandbox. Monitor live from both the client side and the server side.
- Step 5, Analyze: review metrics to find optimization steps such as code improvements to lower latency or reduce CPU usage. Afterward the customer can test at even higher loads.
- Before a first booking, customers must meet mandatory onboarding requirements. The latest ones are on the Scale Test: Enables Unparalleled Business Growth canvas.
- Run a smaller-scale 120 RPS test before booking the window so the tests are accurate.

### 8. Deal win (internal only)

- Customer: a global online travel accommodations marketplace with hypergrowth and millions of users.
- Challenge: after a rapid, complex migration to Salesforce, IT leadership had a trust gap. They could not prove their highly customized environment would hold up on peak days. Full copy sandboxes could not simulate production-level loads.
- Journey: Salesforce showed that scalability need not be guesswork. The engagement shifted to test planning and execution insights, moving from hope-based deployments to a data-driven strategy.
- Solution: Scale Test validated the implementation at production-like levels before go live and gave insights to optimize code and infrastructure.
- Agentforce Scale Agents can now proactively plan optimal Scale Tests, confirming readiness and minimizing downtime risk.
- This story is internal only. For customer-facing stories use the Platform Customer Stories deck.

### 9. Resources

- Slack: #help-sell-scaletest.
- Quip: Scale Test - Customer Discovery & Engagement.
- Salesforce Help: Scale Test FAQ.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Scale Test | A Salesforce solution that validates a customer's implementation at production-like load in a sandbox, with live client- and server-side monitoring. |
| Performance gap | The difference between data replication (what a Full Copy Sandbox provides) and infrastructure capacity (what production has). |
| Hotspot | A frequent touchpoint or complex process where most users spend their time. It is identified in the Plan step and gets the most testing focus. |
| Antipattern | A coding habit that can slow the system during traffic spikes. It is identified and fixed in the Optimize step. |
| Test Scheduler | The tool used in the Execute step to book a 24-hour window for generating high-scale load on the sandbox. |
| Row-lock error | A technical friction symptom, along with Apex concurrency errors and timeouts, that signals a customer is a strong Scale Test candidate. |
| ALM | Application lifecycle management. Scale Test integrates into it for continuous optimization. |
| Why Change / Why Salesforce / Why Now | The three pillars for objection handling: standard sandboxes are insufficient, Scale Test is natively integrated with production-like infrastructure, and AI complexity raises failure risk. |
| Agentforce Scale Agents | AI agents that proactively plan optimal Scale Tests and confirm system readiness. |
| 120 RPS test | A recommended smaller-scale test to run before booking a Scale Test window so tests are accurate. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the two main personas (IT Leader, CISO) and what each cares about.
- [ ] I can list the additional target accounts: GovCloud, upcoming go live or large rollout, customers needing more capacity, and customers with row-locks, concurrency errors or timeouts.
- [ ] I can ask the key discovery questions and explain why each one matters.
- [ ] I can explain the Why Change, Why Salesforce and Why Now pillars.
- [ ] I can respond to all five common objections (Full Copy Sandbox, JMeter, cost, AI focus, extrapolation) and give a follow-up question for each.
- [ ] I can describe the performance gap between data replication and infrastructure capacity.
- [ ] I can list the five journey steps in order: Optimize, Plan, Set Up, Execute, Analyze.
- [ ] I remember the 24-hour booking window, the Test Scheduler and the recommended 120 RPS pre-test.
- [ ] I can summarize the travel marketplace deal win and the role of Agentforce Scale Agents.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How should a team respond to a customer who believes a standard Full Copy Sandbox is sufficient for performance testing?

- [ ] A. Explain that Full Copy Sandboxes are only intended for unit testing and manual QA.
- [ ] B. Recommend that they upgrade to a Developer Pro sandbox to access enhanced compute resources.
- [ ] C. Suggest that they use Agentforce to manually increase the sandbox's request limits.
- [x] **D. Clarify that standard sandboxes run on limited infrastructure that cannot match production capacity.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A Full Copy Sandbox replicates data but runs on limited infrastructure that cannot match production capacity. Scale Test adds production-like processing power. The other options are inaccurate: Full Copy is not limited to unit testing, Developer Pro is not a performance solution, and Agentforce does not raise sandbox request limits.

### Question 2

Which discovery question is most effective to uncover historical performance failures to the specific technical solutions Scale Test provides?

- [ ] A. How many clouds are currently used as part of your global implementation?
- [ ] B. What is the total number of lines of custom Apex code in your production org?
- [x] **C. Did you encounter any row-lock errors, Apex concurrency issues, or page timeouts on a peak day?** ✅
- [ ] D. Which external third-party tools do you currently use for your static security scans?

**Answer:** C

> [!TIP]
>
> **Why:** Asking about row-lock errors, Apex concurrency issues and page timeouts connects past performance failures to what Scale Test solves. The cloud count assesses complexity. Lines of Apex and static security scan tools are not tied to load-related failures.

### Question 3

Which persona prioritizes data integrity and regulatory compliance, and worries about race conditions or data corruption under high load?

- [ ] A. IT Leader
- [x] **B. Chief Information Security Officer (CISO)** ✅
- [ ] C. Sales Operations Manager
- [ ] D. Marketing Director

**Answer:** B

> [!TIP]
>
> **Why:** The CISO cares about data integrity and compliance. Scale Test validates security controls and data integrity at peak usage and supports audits. The IT Leader focuses on smooth rollouts and avoiding outages.

### Question 4

Which signals identify a customer as an immediate candidate for Scale Test? Select all that apply.

- [x] **A. Row-lock errors during peak usage** ✅
- [x] **B. Apex concurrency errors** ✅
- [x] **C. Timeouts that degrade the user experience** ✅
- [ ] D. A customer with no planned changes and low user counts

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Row-locks, Apex concurrency errors and timeouts are technical friction signs of a deteriorating user experience. A customer with no growth or change has little need.

### Question 5

What are the five steps of the Scale Test customer journey, in order?

- [ ] A. Plan, Optimize, Execute, Set Up, Analyze
- [x] **B. Optimize, Plan, Set Up, Execute, Analyze** ✅
- [ ] C. Set Up, Plan, Optimize, Analyze, Execute
- [ ] D. Optimize, Set Up, Plan, Analyze, Execute

**Answer:** B

> [!TIP]
>
> **Why:** The order is Optimize (fix antipatterns), Plan (identify hotspots), Set Up (data, integrations, scripts, workloads), Execute (24-hour window), Analyze (review metrics and optimize).

### Question 6

A customer says, 'We can just extrapolate our results from smaller tests.' What is the best response?

- [ ] A. Agree, since smaller tests are always sufficient.
- [x] **B. Say that extrapolation cannot predict surprise architectural breaks that only surface at 100% volume.** ✅
- [ ] C. Say that extrapolation is fine if you use JMeter.
- [ ] D. Say that Scale Test removes the need for any Apex optimization.

**Answer:** B

> [!TIP]
>
> **Why:** Extrapolation is never accurate because breaks appear only at full volume. The follow-up is to ask how they validate that performance stays linear from 100 to 20,000 concurrent users.

### Question 7

In the Execute step, how does the customer generate high-scale load, and what is the booking window?

- [x] **A. Through the Test Scheduler, with a 24-hour window on the sandbox** ✅
- [ ] B. Through production, with a 1-hour window
- [ ] C. Through a Developer sandbox, with a 7-day window
- [ ] D. Through an external tool, with an open-ended window

**Answer:** A

> [!TIP]
>
> **Why:** The team uses the Test Scheduler to book a 24-hour window to generate high-scale load on the sandbox, and monitors live from both client and server side.

### Question 8

What is the 'performance gap' that most objections stem from?

- [ ] A. The difference between Apex code and Flow performance
- [x] **B. The difference between data replication and infrastructure capacity** ✅
- [ ] C. The difference between client-side and server-side monitoring
- [ ] D. The difference between test scripts and test data

**Answer:** B

> [!TIP]
>
> **Why:** Customers often assume that replicating data in a sandbox equals production readiness, but the infrastructure capacity differs. That is the performance gap.

### Question 9

A customer says, 'We're focused on AI and Agentforce, so we don't have time for this.' Which is the best response?

- [x] **A. AI workloads are the most critical to validate because agents interact with data unpredictably and create hotspots Scale Test can identify before production.** ✅
- [ ] B. AI workloads do not affect performance, so you can delay.
- [ ] C. Scale Test is only for non-AI customers.
- [ ] D. Wait until after launch, then test.

**Answer:** A

> [!TIP]
>
> **Why:** This ties to Why Now. AI-driven applications raise failure risk, and agents create hotspots that only scale testing finds before go live.

### Question 10

What does the Plan step focus on?

- [ ] A. Recording test scripts
- [x] **B. Identifying hotspots where most users spend their time** ✅
- [ ] C. Booking the 24-hour window
- [ ] D. Reviewing post-test CPU metrics

**Answer:** B

> [!TIP]
>
> **Why:** Plan is about identifying hotspots so testing is concentrated where it matters most. Scripts are recorded in Set Up, booking happens in Execute, and metrics are reviewed in Analyze.

### Question 11

What does the unit recommend before a customer books their Scale Test window?

- [x] **A. Run a smaller-scale 120 RPS test so the tests are accurate** ✅
- [ ] B. Delete all sandboxes
- [ ] C. Skip optimization
- [ ] D. Run a test directly on production

**Answer:** A

> [!TIP]
>
> **Why:** A smaller-scale 120 RPS test is recommended before booking so that the main test is accurate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Conduct Technical Discovery for Scale Test](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices/conduct-technical-discovery-for-scale-test)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Scale Test: Features, Configuration, and Discovery Best Practices**](../README.md) · [⬅️ Previous **1️⃣ Articulate Features and Configuration Best Practices**](../01-articulate-features-and-configuration-best-practices/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
