# Analyze Data and Drive Action

> [!NOTE]
>
> Section 4 of 4 · Module [Data 360 Fundamentals](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals) · original page: [Analyze Data and Drive Action](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/analyze-data-and-drive-action)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers stage three of the Data 360 journey: analyze and act. After the first two stages build the data foundation (unified and harmonized into the Customer 360 Data Model), this stage is where the customer realizes business value. It moves an organization from passive, static reporting on past data to an active state. In that state it can calculate complex metrics, detect real-time behavior, predict future needs and trigger immediate, personalized actions. The functionality falls into three groups: insight generation (Analyze), AI and prediction (Predict), and activation and automation (Act). The unit also explains why this matters to the customer: it solves the "last-mile problem" so data doesn't just sit in a warehouse.

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **3️⃣ Harmonize and Unify Data**](../03-harmonize-and-unify-data/README.md)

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

### 1. Learning objectives and big picture

- Describe how to use unified data to generate insights and predictions.
- Explain how to activate data for personalization and automation.
- Stage three (analyze and act) is where the customer realizes business value; the first two stages build the data foundation.
- Unified data, stored and harmonized into the Customer 360 Data Model, drives intelligent decision-making, personalization and automation across the customer experience.
- The shift is from a passive state (static reporting on past data) to an active state (predict needs and trigger immediate, personalized actions across the enterprise).

### 2. Analyze: deep insight generation

- Calculated Insights help you understand the past and the present. They calculate complex metrics on historical data, such as customer lifetime value (CLV), most viewed categories or engagement scores. Example uses: identify the top 10% of high-value customers for exclusive VIP offers, and identify dormant customers to exclude from costly ad campaigns.
- Streaming Insights help you understand the now. They analyze data in near real time as it flows in, such as a customer browsing a specific product category or hitting a geofence. They let you trigger an immediate action (for example a discount push notification or service alert) while the customer is still engaged. This helps save a sale or resolve an issue before it escalates.
- Visual Analytics: Data 360 works natively with Tableau and CRM Analytics. Teams can visualize unified data, discover hidden patterns and make fast strategic decisions without moving data back and forth. Leaders can spot performance dips or regional opportunities and trust they are viewing a live, trusted view of enterprise data.

### 3. Predict: AI and predictions

- Data 360 is the fuel that makes AI work for the enterprise. It turns the unified profile from a static record into a predictive engine, supercharging tools like Agentforce to drive revenue and retention.
- Grounding AI: the biggest barrier to AI adoption is trust, because businesses worry AI will make things up. Data 360 grounds AI in your actual data by retrieving relevant unstructured data (contracts, emails, knowledge articles) and structured history. AI agents then give accurate, company-specific answers, which prevents hallucinations and keeps automated interactions safe, relevant and trusted.
- AI Models (formerly Einstein Studio) support Bring Your Own Model (BYOM). Customers can bring models built in external platforms such as Databricks or Amazon SageMaker directly into Salesforce without moving data. This unlocks trapped value, for example existing fraud detection or pricing models, and puts the insights in front of salespeople and service agents where they work.
- Propensity Models use AI to score customers on their likelihood to take an action, such as likelihood to purchase or to churn. Marketing can stop wasting budget on customers who won't buy. Sales can be alerted to at-risk accounts before they leave and proactively save the relationship.

### 4. Act: activation and automation

- Insights are only valuable if you use them. The act stage puts the right information in the right systems automatically and turns abstract data into business outcomes.
- Segmentation and Activation: build hyper-precise audience segments (for example high LTV customers in California) and activate them directly to engagement platforms like Marketing Cloud or advertising platforms like Google and Meta. This maximizes return on ad spend (ROAS). You can target high-value prospects with specific offers and suppress current customers from seeing expensive acquisition ads.
- Clean Rooms: a secure environment where multiple parties (for example a retailer and a CPG brand) collaborate on collective datasets without ever revealing underlying raw data or PII. They let organizations find mutual customers and co-marketing opportunities while keeping compliance teams happy.
- Data Actions and Flows: bridge the gap between knowing and doing. Data actions trigger operational flows or webhooks instantly based on streaming insights or data changes. Example: if a high-value customer logs a severe issue, the system automatically creates a high-priority Service Cloud case and alerts the account manager via Slack, cutting response times from hours to milliseconds and removing manual bottlenecks.

### 5. Why this matters to the customer

- Analyze and act solves the last-mile problem of data: it doesn't just sit in a warehouse.
- Personalization: marketers personalize campaigns with precise segmentation based on unified data and calculated scores.
- Real-time automation: service and sales teams get automated alerts based on real-time behavior, rather than waiting for nightly batch reports.
- Trusted AI: it powers Agentforce with grounded, accurate data so automated interactions are safe and relevant.
- Summary: Data 360 is an integrated platform that unifies all structured and unstructured data, including zero-copy external sources, into a single actionable profile. It powers AI and drives real-time personalized experiences, automation and smarter decisions across Customer 360 and beyond.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Calculated Insights | Metrics calculated on historical unified data, such as CLV, most viewed categories or engagement scores, to understand the past and present. |
| Streaming Insights | Near-real-time analysis of data as it flows in, used to detect events like browsing behavior or geofence hits and trigger immediate engagement. |
| Visual Analytics | Native use of Tableau and CRM Analytics with Data 360 to visualize unified data without moving it back and forth. |
| Grounding | Retrieving relevant structured and unstructured company data so AI gives accurate, company-specific answers and avoids hallucinations. |
| AI Models (BYOM) | Formerly Einstein Studio; lets customers bring models built in platforms like Databricks or Amazon SageMaker into Salesforce without moving data. |
| Propensity Model | An AI model that scores customers on their likelihood to take an action, such as purchase or churn. |
| Segmentation and Activation | Building precise audience segments and sending them to engagement or advertising platforms such as Marketing Cloud, Google and Meta. |
| Clean Room | Secure environment where multiple parties collaborate on collective datasets without revealing raw data or PII. |
| Data Actions | Triggers for operational flows or webhooks based on streaming insights or data changes. |
| ROAS | Return on ad spend, which precise segmentation and suppression aim to maximize. |
| Last-mile problem | The challenge that data sits unused in a warehouse rather than driving action; analyze and act addresses it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how the analyze and act stage shifts a business from passive reporting to active engagement.
- [ ] I can distinguish Calculated Insights (past and present, historical metrics) from Streaming Insights (now, near real time).
- [ ] I can name the tools Visual Analytics works with natively: Tableau and CRM Analytics.
- [ ] I can explain how grounding prevents AI hallucinations.
- [ ] I can describe BYOM in AI Models (formerly Einstein Studio) and the platforms it mentions: Databricks and Amazon SageMaker.
- [ ] I can describe what propensity models score (likelihood to purchase or churn).
- [ ] I can describe segmentation and activation, Clean Rooms, and data actions and flows, with an example of each.
- [ ] I can explain the last-mile problem and the three customer benefits: personalization, real-time automation and trusted AI.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which feature within Data 360 allows you to calculate complex historical metrics, such as customer lifetime value (CLV)?

- [ ] A. Streaming insights
- [ ] B. Zero-copy
- [x] **C. Calculated insights** ✅
- [ ] D. Data actions

**Answer:** C

> [!TIP]
>
> **Why:** Calculated insights compute complex metrics like CLV on historical data. Streaming insights analyze data in near real time, zero-copy is about accessing external data without moving it, and data actions trigger flows or webhooks.

### Question 2

Which feature allows marketers to build precise audiences and send that data directly to engagement platforms for personalized campaigns?

- [x] **A. Segmentation and activation** ✅
- [ ] B. Identity resolution
- [ ] C. Zero-copy
- [ ] D. Streaming data transforms

**Answer:** A

> [!TIP]
>
> **Why:** Segmentation and activation builds hyper-precise segments and activates them to platforms like Marketing Cloud, Google and Meta. The other options don't build and send audiences.

### Question 3

A retailer wants to send a discount push notification while a customer is browsing a product category. Which capability fits best?

- [ ] A. Calculated Insights
- [x] **B. Streaming Insights** ✅
- [ ] C. Propensity Models
- [ ] D. Clean Rooms

**Answer:** B

> [!TIP]
>
> **Why:** Streaming insights analyze data in near real time, so they can detect browsing behavior and enable immediate engagement. Calculated insights work on historical data.

### Question 4

What does grounding AI in Data 360 achieve?

- [ ] A. It moves all data into an external model platform
- [x] **B. It retrieves structured and unstructured company data so AI gives accurate answers and avoids hallucinations** ✅
- [ ] C. It replaces the Customer 360 Data Model
- [ ] D. It schedules nightly batch reports

**Answer:** B

> [!TIP]
>
> **Why:** Grounding retrieves relevant data such as contracts, emails, knowledge articles and structured history to make AI responses accurate and trusted. It doesn't move data out or replace the data model.

### Question 5

How does AI Models (formerly Einstein Studio) BYOM help customers who built models in Databricks or Amazon SageMaker?

- [ ] A. They must rebuild the models in Salesforce
- [x] **B. They can bring the models into Salesforce without moving data** ✅
- [ ] C. It only works with Tableau
- [ ] D. It replaces Agentforce

**Answer:** B

> [!TIP]
>
> **Why:** BYOM lets customers use existing models, such as fraud detection or pricing, directly in Salesforce without moving data. This unlocks trapped value.

### Question 6

Which are examples of what propensity models score? (Select all that apply.)

- [x] **A. Likelihood to purchase** ✅
- [x] **B. Likelihood to churn** ✅
- [ ] C. Likelihood a webhook will fail
- [ ] D. Likelihood of a geofence hit being valid

**Answer:** A, B

> [!TIP]
>
> **Why:** Propensity models score customers on their likelihood to take an action, such as purchase or churn. The other options aren't described as propensity model uses.

### Question 7

What is the main benefit of Data 360 Clean Rooms?

- [x] **A. Collaborating with partners on collective datasets without revealing raw data or PII** ✅
- [ ] B. Creating Service Cloud cases automatically
- [ ] C. Visualizing data in Tableau
- [ ] D. Calculating CLV

**Answer:** A

> [!TIP]
>
> **Why:** Clean Rooms give a secure environment where parties, such as a retailer and a CPG brand, collaborate without exposing underlying raw data or PII.

### Question 8

A high-value customer logs a severe issue and the system automatically creates a high-priority Service Cloud case and alerts the account manager in Slack. Which capability enables this?

- [x] **A. Data actions and flows** ✅
- [ ] B. Visual Analytics
- [ ] C. Calculated Insights
- [ ] D. Segmentation only

**Answer:** A

> [!TIP]
>
> **Why:** Data actions trigger operational flows or webhooks based on streaming insights or data changes, which removes manual bottlenecks.

### Question 9

Why does Visual Analytics with Tableau and CRM Analytics build trust in the data?

- [ ] A. It copies data to a separate warehouse nightly
- [x] **B. Data isn't moved back and forth, so leaders see a live, trusted view** ✅
- [ ] C. It only shows static reports
- [ ] D. It disables real-time data

**Answer:** B

> [!TIP]
>
> **Why:** Data 360 works natively with Tableau and CRM Analytics, so teams visualize unified data without moving it back and forth and see a live view.

### Question 10

Which are benefits of precise segmentation and activation? (Select all that apply.)

- [x] **A. Maximizing return on ad spend** ✅
- [x] **B. Suppressing current customers from expensive acquisition ads** ✅
- [x] **C. Targeting high-value prospects with specific offers** ✅
- [ ] D. Revealing raw PII to ad partners

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Segmentation maximizes ROAS, lets you target high-value prospects and suppresses existing customers from acquisition ads. Revealing raw PII isn't a benefit; Clean Rooms exist to avoid that.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B |
| 7 | A |
| 8 | A |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Analyze Data and Drive Action](https://trailhead.salesforce.com/content/employee/modules/data-360-fundamentals/analyze-data-and-drive-action)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Fundamentals**](../README.md) · [⬅️ Previous **3️⃣ Harmonize and Unify Data**](../03-harmonize-and-unify-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
