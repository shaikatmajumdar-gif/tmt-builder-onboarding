# Articulate Features and Configuration Best Practices

> [!NOTE]
>
> Section 1 of 2 · Module [Scale Test: Features, Configuration, and Discovery Best Practices](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices) · original page: [Articulate Features and Configuration Best Practices](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices/articulate-scale-test-features-configuration-best-practices)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Scale Test, a Salesforce add-on that turns a Full Copy Sandbox into a production-like environment so customers can run performance tests at 100% of expected production volume. It covers why standard testing falls short (small-scale tests top out around 60 to 120 requests per second (RPS), while production can need 500 to 27,000+ RPS). It also covers Scale Test capabilities (Agentforce for Scale, Playwright and JMeter script import, Script Recorder, real-time dashboards, GovCloud), the configuration workflow (Test Plan Creation, Test Environment Setup with the Trial Accuracy Checker, Test Scheduler), and the key considerations and limitations (Hyperforce sandbox, 120 RPS guideline, region availability, lead times, Capacity Evaluation, CPR/KEM).

---
---

[↩️ Back to **Scale Test: Features, Configuration, and Discovery Best Practices**](../README.md) · [↪️ Next **2️⃣ Conduct Technical Discovery for Scale Test**](../02-conduct-technical-discovery-for-scale-test/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What Scale Test is

- Scale Test is a Salesforce add-on that helps customers prepare for rapid growth or unexpected spikes in operational activity.
- It can be integrated into agent and application lifecycle management (ALM) to find and fix issues before they affect operations, such as new code, go-live, business growth, integration complexity or implementation scale.
- It transforms Full Copy Sandboxes into production-like environments with enhanced compute, memory and database resources, so users can test at 100% of expected production volume.
- Full Copy Sandboxes are the only sandbox type that supports performance testing. They are complete replicas of production data and metadata, which also makes them realistic for safely training and refining AI prompts and models.
- Test planning analyzes actual production org usage patterns. Users can view peak business hours or pick custom dates to find performance hotspots.
- Insights come from Scale Center (analytics tool available at no additional cost) and ApexGuru recommendations.

### 2. The limits of standard testing

- Before Scale Test, many organizations skipped testing and reacted to issues as they appeared, which caused unforeseen failures and reactive fixes.
- Others used small-scale testing (around 60 RPS) or external tools constrained by infrastructure limits that could not simulate true production scale.
- Without Scale Test, customers might hit a wall at about 120 RPS in a standard sandbox, while production may need anywhere from 500 to 27,000+ RPS.
- This gap is a technical risk. It can cause data leaks from governor limit failures that static scanners miss, or a self-inflicted denial of service (DoS), where inefficient custom code consumes all system resources and shuts down your own environment.
- Scale Test proactively prevents these problems, protecting revenue and competitive advantage. It also reassures Security and Compliance teams that the platform stays stable and secure under load.

### 3. Scale Test capabilities

- Agentforce for Scale offers Guided Execution: the agent notifies you when a test report is ready and summarizes outcomes such as Max Users and RPS in the chat.
- Agentforce for Scale offers Automated Root Cause Diagnosis: it identifies root causes such as a CPU_ENFORCED limit hit and connects them to broader org performance.
- Agentforce for Scale offers Intelligent Recommendations: it analyzes results over time and suggests the next investigation, such as an Apex Summary Report.
- Users can import existing Playwright (UI) or JMeter (API) scripts directly from GitHub and run self-service load tests without third-party infrastructure.
- The Script Recorder Chrome Plugin records UI flows and generates scalable Playwright scripts with a low-code approach.
- During tests, users get end-to-end UI validation by capturing client-side metrics such as EPT, automatic screenshots on errors, real-time dashboards for API and UI metrics, and View Results Tree for deep debugging and granular execution control.
- Scale Test for GovCloud gives public sector and highly regulated customers the same capabilities in a secure, compliant environment, for example to validate against surges like tax deadlines or open enrollment.

### 4. How to configure Scale Test

- After access is granted, go to Setup, type Scale in Quick Find, and click Scale Test.
- Step 1, Test Plan Creation: analyzes server-side traffic to identify the triggers and platform events that drive a workload.
- Step 2, Test Environment Setup: use the Trial Accuracy Checker to make sure sandbox code and data volumes exactly match production.
- Step 3, Test Scheduler: because the sandbox infrastructure is temporarily upgraded to production-grade power, book a slot at least two weeks in advance.
- Helpful resources: Salesforce Help articles Scale Test and Scale Test FAQ.

### 5. Considerations and limitations

- Scale Test is recommended for organizations expecting production traffic above 120 RPS.
- It is a paid add-on for customers who already use a Full Copy Sandbox, and it provides the Test Scheduler and Test Execution features.
- The production instance does not need to be on Hyperforce, but the sandbox must be hosted on Hyperforce.
- It is available in all Hyperforce regions except Singapore, which approves requests case by case.
- Access is via a paid license through a formal approval process. On first access, the system collects the telemetry data needed for execution insights and test results.
- The environment is shared, so book the test slot in the specific sandbox where you intend to run the test.
- Metrics given at booking, such as projected RPS and user login rates, are final and must align with the actual test execution.
- Users can request a Capacity Evaluation from their account team, especially when sharing their latest scale test results.
- Signature Support customers can request a Customer Peak Readiness (CPR) review before a major go-live or peak event. It triggers a Key Event Management (KEM) engagement. Run the scale test and share results with the KEM team well before the peak date.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Scale Test | A Salesforce paid add-on that turns a Full Copy Sandbox into a production-like environment for performance testing at full expected production volume. |
| Full Copy Sandbox | The only sandbox type that supports performance testing. It is a complete replica of production data and metadata. |
| Scale Center | Analytics tool that delivers actionable insights from Scale Test, available at no additional cost. |
| ApexGuru | Source of recommendations that helps teams optimize Apex code based on test results. |
| RPS | Requests per second, the measure of traffic load. Standard sandboxes hit a wall near 120 RPS, while production may need 500 to 27,000+. |
| Agentforce for Scale | AI copilot offering Guided Execution, Automated Root Cause Diagnosis and Intelligent Recommendations for test analysis. |
| Script Recorder Chrome Plugin | Low-code tool that records UI flows and generates scalable Playwright test scripts. |
| Playwright / JMeter | Script types that can be imported from GitHub: Playwright for UI tests and JMeter for API tests. |
| EPT | Experienced Page Time, a client-side metric captured during UI validation. |
| View Results Tree | Feature for deep debugging and granular execution control during tests. |
| Trial Accuracy Checker | Tool in Test Environment Setup that confirms sandbox code and data volumes match production. |
| Test Scheduler | Feature used to book a Scale Test slot, at least two weeks in advance. |
| Denial of service (DoS), self-inflicted | Inefficient custom code consuming all system resources and shutting down your own environment. |
| Capacity Evaluation | Request to the account team to confirm the environment is right for specific updates. |
| Customer Peak Readiness (CPR) | Review available to Signature Support customers preparing for a major go-live or peak event. It triggers a KEM engagement. |
| Key Event Management (KEM) | Engagement providing specialized support during an organization's critical periods. |
| Hyperforce | Salesforce infrastructure on which the sandbox must be hosted to use Scale Test. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which challenge does Scale Test help organizations overcome when preparing for high-volume business events?

- [x] **A. The inability to simulate production-scale traffic using standard sandbox infrastructure** ✅
- [ ] B. The lack of static scanning tools to identify potential security vulnerabilities
- [ ] C. The requirement to migrate production instances to Hyperforce before performance testing
- [ ] D. The difficulty of manually generating test data for unit testing in developer orgs

**Answer:** A

> [!TIP]
>
> **Why:** Standard sandboxes hit a wall around 120 RPS, while production may need 500 to 27,000+ RPS. Scale Test upgrades a Full Copy Sandbox to production-like power. It is not a static scanner, production does not need to be on Hyperforce (only the sandbox does), and it does not address unit test data generation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Articulate Features and Configuration Best Practices](https://trailhead.salesforce.com/content/employee/modules/scale-test-features-configuration-and-discovery-best-practices/articulate-scale-test-features-configuration-best-practices)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Scale Test: Features, Configuration, and Discovery Best Practices**](../README.md) · [↪️ Next **2️⃣ Conduct Technical Discovery for Scale Test**](../02-conduct-technical-discovery-for-scale-test/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
