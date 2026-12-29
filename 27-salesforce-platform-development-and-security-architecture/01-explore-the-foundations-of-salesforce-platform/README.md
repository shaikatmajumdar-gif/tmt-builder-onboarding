# Explore the Foundations of Salesforce Platform

> [!NOTE]
>
> Section 1 of 3 · Module [Salesforce Platform Development and Security Architecture](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture) · original page: [Explore the Foundations of Salesforce Platform](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/explore-the-foundations-of-agentforce-360-platform)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the architectural foundations of the Salesforce Platform. It covers the six core architectural principles (enterprise-grade trust, agentic, multitenant, metadata-driven, API-first, open and interoperable), the ten-layer functional stack (from Hyperforce up to Apps and Industries), and how Developer Services and Salesforce Guardian group the capabilities for Agent and Application Lifecycle Management (ALM), DevOps and governance. After this unit you should be able to identify the core fundamentals of the platform and explain how Developer Services and Salesforce Guardian help customers build and secure with confidence as they move to an Agentic Enterprise. The next unit moves on to DevOps and ALM processes.

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [↪️ Next **2️⃣ Learn the Developer Services Architecture**](../02-learn-the-developer-services-architecture/README.md)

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

### 1. Core architectural principles

- Enterprise-grade trust: the top Salesforce value. It prioritizes security and availability so customer data is compliant and governed.
- Agentic: an agent-first application suite. Users engage with data naturally through conversational experiences and intuitive interactions.
- Multitenant: all services and infrastructure are built to host multiple customers. This gives a pattern for scaling with use and a common high bar of availability and security, whatever the customer's size.
- Metadata-driven: an abstraction layer sits between the experience and the underlying infrastructure. Because metadata is extensible, admins and developers build on existing work and automatically benefit from future updates from Salesforce and ecosystem partners.
- API-First: a rich, coherent API portfolio covers everything available in Salesforce-native user interfaces. Developers and partners can re-compose platform functionality to integrate systems or build new user experiences.
- Open and Interoperable: the platform fits into the customer's enterprise architecture and works with cloud-based and on-premises systems. It provides tools and standards to connect any external system.

### 2. The layered platform stack

- Hyperforce: foundational infrastructure on public cloud providers for highly available, secure, compliant and cost-efficient hosting.
- Metadata Framework: a stable abstraction layer so apps can grow and function as the underlying technologies evolve.
- Data: manages Salesforce and non-Salesforce data at scale with a multitenant relational database and a petabyte-scale lakehouse.
- AI: trusted predictive and generative AI that powers autonomous agentic interactions.
- App Platform Services: customization for IT, admins, developers and others, to secure data and simplify complex tasks.
- Business Capabilities: a broad range of features to tailor applications to specific business needs.
- APIs and API Management: every platform capability is accessible through well-formed APIs, which makes service dependencies easy to manage.
- User and Developer Experience: user-friendly interfaces and tools from low-code to pro-code for building and customizing apps.
- Integrations: connect to any part of the enterprise architecture with tools like zero-copy data integration and specialized data connectors.
- Apps and Industries: customizable, industry-specific solutions that use the full platform and deeply integrated AI agents.
- Each layer is designed to integrate with the ones above it, which gives a consistent experience across the application suite.

### 3. Developer Services and Salesforce Guardian

- The unified architecture brings together customers, employees, operations, agents and Data 360.
- Customers moving to an Agentic Architecture ask: How do we build and test agents? How far can we use our current DevOps and Agent/ALM frameworks? How do we scale apps and agents? Do we have full control over our data, and can we trust it is secure?
- The platform supports customizing ready-to-use apps, building from scratch, or adding Agentforce to current tools. It is secure, easy to use with no-code and vibe coding tools, and designed for humans and agents to work together.
- Core capabilities for Agent and Application Lifecycle Management, DevOps and governance are grouped under Developer Services and Salesforce Guardian.
- Lead with Trust: security and availability, plus advanced protections for extra governance and compliance controls.
- Deeply unified: agents, applications and users work from the same business context and metadata.
- Easy-to-use tools for no-code, pro-code and vibe code, with governance over the entire solution life cycle.
- Open and orchestrated: customers can build, customize and connect apps and agents for any department.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enterprise-grade trust | The top Salesforce value; prioritizes security and availability so data is compliant and governed. |
| Multitenant | Architecture where services and infrastructure host multiple customers, with a common high bar of availability and security. |
| Metadata-driven | Principle where an extensible abstraction layer sits between the experience and the infrastructure, letting customizations benefit from future updates. |
| API-First | Principle that a coherent API portfolio covers everything available in native user interfaces. |
| Open and Interoperable | Principle that the platform works with cloud and on-premises systems and provides tools and standards to connect any external system. |
| Hyperforce | Foundational infrastructure layer built on public cloud providers for available, secure, compliant, cost-efficient hosting. |
| Metadata Framework | Stable abstraction layer allowing apps to grow as underlying technologies evolve. |
| Lakehouse | Petabyte-scale data store in the Data layer, used alongside the multitenant relational database for Salesforce and non-Salesforce data. |
| Zero-copy data integration | Integration capability in the Integrations layer for connecting data without copying it. |
| Agentic Enterprise | An organization where agents, applications, employees and customers work together from the same context and data. |
| ALM (Agent and Application Lifecycle Management) | Managing the lifecycle of agents and applications; a core capability grouped under Developer Services and Salesforce Guardian. |
| Developer Services and Salesforce Guardian | Groupings of platform capabilities for ALM, DevOps and governance, helping customers build and secure with confidence. |
| Vibe coding | A newer way to build alongside no-code and pro-code, supported by Salesforce tools under governance. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the six architectural principles and give a one-line meaning for each.
- [ ] Name the ten layers of the platform stack and what each offers.
- [ ] Explain what Developer Services and Salesforce Guardian cover (ALM, DevOps, governance).
- [ ] Recall the four customer questions about moving to an Agentic Architecture.
- [ ] Explain the four points of the platform approach: Trust, unified, easy-to-use tools (no-code, pro-code, vibe code), open and orchestrated.
- [ ] Remember that the platform works with existing tools and does not require replacing existing lifecycle or infrastructure.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does the Salesforce Platform enable organizations to transition to an Agentic Enterprise while maintaining trust and flexibility?

- [ ] A. By requiring a complete replacement of the existing agent lifecycle and infrastructure.
- [x] **B. By providing a secure, easy-to-use platform that supports building from scratch, customizing ready-to-use apps, or integrating with current tools.** ✅
- [ ] C. By limiting agent development to high-code environments to ensure maximum security and scalability.
- [ ] D. By operating as a separate silo from Data 360 and existing customer applications.

**Answer:** B

> [!TIP]
>
> **Why:** The platform supports customizing ready-to-use apps, building from scratch, or adding Agentforce to current tools, and is secure and easy to use. The other options contradict this: it doesn't require replacement, limit development to high code (no-code, pro-code and vibe code are supported), or act as a silo (it unifies Data 360, agents, apps and users).

### Question 2

How do Developer Services and Salesforce Guardian enable organizations to transition to an agentic architecture with confidence?

- [ ] A. By requiring separate management processes for autonomous agents and traditional applications
- [ ] B. By limiting customization to ready-to-use apps to ensure maximum security and compliance
- [x] **C. By providing a unified set of tools for security, governance, and lifecycle management across the platform** ✅
- [ ] D. By replacing existing metadata frameworks with a new lifecycle specifically designed for AI agents

**Answer:** C

> [!TIP]
>
> **Why:** They group core capabilities for ALM, DevOps and governance on a deeply unified platform where agents, apps and users share context and metadata. Separate processes, restricted customization and replacing metadata frameworks are not part of this approach.

### Question 3

Which architectural principle is described as the top Salesforce value?

- [ ] A. Agentic
- [x] **B. Enterprise-grade trust** ✅
- [ ] C. Multitenant
- [ ] D. API-First

**Answer:** B

> [!TIP]
>
> **Why:** Enterprise-grade trust is the top Salesforce value, prioritizing security and availability so data is compliant and governed.

### Question 4

Which principle provides a common high bar of availability and security regardless of customer size?

- [x] **A. Multitenant** ✅
- [ ] B. Metadata-driven
- [ ] C. Open and Interoperable
- [ ] D. Agentic

**Answer:** A

> [!TIP]
>
> **Why:** Multitenant: all services and infrastructure host multiple customers, standardizing availability and security and scaling with use.

### Question 5

Which principle lets admins and developers build on existing work and automatically benefit from future product updates?

- [ ] A. API-First
- [x] **B. Metadata-driven** ✅
- [ ] C. Multitenant
- [ ] D. Enterprise-grade trust

**Answer:** B

> [!TIP]
>
> **Why:** Metadata-driven: extensible metadata in an abstraction layer between experience and infrastructure means customizations benefit from future updates.

### Question 6

Which layer of the stack uses public cloud providers for highly available, secure, compliant and cost-efficient hosting?

- [x] **A. Hyperforce** ✅
- [ ] B. Integrations
- [ ] C. Data
- [ ] D. App Platform Services

**Answer:** A

> [!TIP]
>
> **Why:** Hyperforce is the foundational infrastructure layer built on public cloud providers.

### Question 7

Which layer manages Salesforce and non-Salesforce data using a multitenant relational database and a petabyte-scale lakehouse?

- [ ] A. AI
- [ ] B. Metadata Framework
- [x] **C. Data** ✅
- [ ] D. Business Capabilities

**Answer:** C

> [!TIP]
>
> **Why:** The Data layer handles both Salesforce and non-Salesforce data at scale with those two technologies.

### Question 8

Which are examples of tools in the Integrations layer?

- [x] **A. Zero-copy data integration** ✅
- [x] **B. Specialized data connectors** ✅
- [ ] C. Hyperforce hosting
- [ ] D. Industry-specific solutions

**Answer:** A, B

> [!TIP]
>
> **Why:** The Integrations layer uses tools like zero-copy data integration and specialized data connectors. Hosting belongs to Hyperforce and industry solutions to Apps and Industries.

### Question 9

Which approaches to building does the platform support under Developer Services and Salesforce Guardian?

- [x] **A. No-code** ✅
- [x] **B. Pro-code** ✅
- [x] **C. Vibe code** ✅
- [ ] D. Only high-code

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Tools support no-code, pro-code and vibe code, with governance over the whole solution life cycle. Limiting to high code is not the case.

### Question 10

Which principle ensures every capability available in native user interfaces is also covered by APIs so partners can build new experiences?

- [x] **A. API-First** ✅
- [ ] B. Agentic
- [ ] C. Open and Interoperable
- [ ] D. Multitenant

**Answer:** A

> [!TIP]
>
> **Why:** API-First provides a coherent API portfolio covering everything in native UIs, so functionality can be re-composed. Open and Interoperable is about connecting to external cloud and on-premises systems.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | C |
| 8 | A, B |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore the Foundations of Salesforce Platform](https://trailhead.salesforce.com/content/employee/modules/platform-development-and-security-architecture/explore-the-foundations-of-agentforce-360-platform)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Salesforce Platform Development and Security Architecture**](../README.md) · [↪️ Next **2️⃣ Learn the Developer Services Architecture**](../02-learn-the-developer-services-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
