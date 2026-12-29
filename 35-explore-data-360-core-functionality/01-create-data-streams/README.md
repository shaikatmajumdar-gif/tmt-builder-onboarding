# Create Data Streams

> [!NOTE]
>
> Section 1 of 5 · Project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality) · original page: [Create Data Streams](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-data-streams-1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you bring Salesforce CRM data into Data 360 (Data Cloud) by creating data streams. You get a custom Data Cloud Playground, use the already-connected Sales Cloud and Service Cloud org as a source, and deploy the Sales data bundle. You then add Case and Case History streams, choosing the correct object category for each. Data from each stream is stored in data lake objects (DLOs). The category you pick affects how data is unified later and can't be changed. You finish by verifying your work in the challenge. The next step in the project adds formula fields and maps data to the Customer 360 Data Model.

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [↪️ Next **2️⃣ Create Fields and Map Your Data**](../02-create-fields-and-map-your-data/README.md)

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

### 1. Learning objectives and context

- You learn to connect data using data streams, define data lake objects (DLOs), and create data streams.
- Data 360 brings data in so it can be mapped and unified, then queried and acted on.
- The project needs a new custom Data Cloud Playground, which contains Data 360 and sample data. It may not work for other badges.
- The playground expires. If you don't finish before it does, you lose your work and must start over. Note the expiration date when you create it.

### 2. Data streams and data lake objects

- A data stream is a data source that is connected or ingested into Data 360. Connections start by setting up data streams.
- Data from a data stream is stored in a data lake object (DLO), which is basically a storage container for data stream data.
- If data needs manipulation, formula fields can be created to normalize data or to do basic calculations. You add these in the next step of the project.
- Data sources can be other Salesforce orgs, Marketing Cloud Engagement business units, external platforms, CSV files, and more.
- A source must be configured before you can ingest from it. In this project a Sales Cloud and Service Cloud org is already connected to your Developer org.

### 3. Creating the Sales data streams

- Open Data Cloud from the App Launcher. Click Connect & Unify, then Data Streams, then New.
- Under Connected Sources, select Salesforce CRM and click Next.
- In View Bundles, choose the Sales data bundle and click Next.
- View the associated fields and click Next. The fields may take a few minutes to appear.
- The default Data Space is preselected and all bundle fields are listed. Leave the selections as is and click Deploy.
- Deployment may take a few minutes. If it fails, wait a few minutes and retry.
- Deploying the Sales bundle creates six new data streams.

### 4. Creating the Service (Case) data streams

- From Data Streams, click New, select Salesforce CRM, and click Next.
- Choose View Objects and search for Case. Select both Case and Case History (API name `CaseHistory2`), then click Next.
- For Case, keep the name `Case_Home`, set Object Category to Engagement, and set Event Time Field to Created Date.
- For Case History, keep the name `CaseHistory2_Home` and set Object Category to Other.
- Click Next, check that the default data space is selected, and click Deploy.
- Creating more streams gives you more data for later tasks such as Identity Resolution and Segmentation.

### 5. Object category

- Category impacts how data is unified and can't be changed after it's set.
- Profile: use it when the data is about people or accounts.
- Engagement: use it when the data is time-oriented. It requires an Event Time Field, such as Created Date.
- Other: use it when the data doesn't fit the other categories.

### 6. Verification

- After creating the streams, click Verify Step to check your work in the challenge (+100 points).
- The next step adds formula fields and maps data to the Customer 360 Data Model.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data 360 | The Salesforce platform (Data Cloud) that brings data in from many sources so it can be mapped, unified, queried and acted on. |
| Data stream | A data source that is connected or ingested into Data 360. |
| Data lake object (DLO) | A storage container for data stream data. |
| Formula field | A field used to normalize data or perform basic calculations on ingested data. |
| Data bundle | A preset group of related objects and fields, such as the Sales bundle, that can be deployed together as data streams. |
| Data space | A logical partition in Data 360. The default data space is used in this project. |
| Object category | A setting (Profile, Engagement or Other) that affects how data is unified and can't be changed after it's set. |
| Event Time Field | The date/time field required for Engagement data. This project uses Created Date. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a data stream is and what a DLO is.
- [ ] Create the Sales bundle data streams from Salesforce CRM using the default data space, which gives six streams.
- [ ] Create the Case and Case History streams with the right names, categories and event time field.
- [ ] State the difference between Profile, Engagement and Other, and remember the category can't be changed.
- [ ] Remember the playground expires, so finish before then.
- [ ] Click Verify Step to complete the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a data lake object (DLO)?

- [x] **A. A storage container for data stream data** ✅
- [ ] B. A report that visualizes Data 360 data
- [ ] C. A permission set for Data 360 users
- [ ] D. A connector to Marketing Cloud

**Answer:** A

> [!TIP]
>
> **Why:** Data from data streams is stored in DLOs, which are basically storage containers. The other options describe unrelated things.

### Question 2

Which Object Category should you use for data about people or accounts?

- [ ] A. Engagement
- [x] **B. Profile** ✅
- [ ] C. Other
- [ ] D. Event

**Answer:** B

> [!TIP]
>
> **Why:** Profile is for data about people or accounts. Engagement is for time-oriented data, and Other is for anything else. Event is not a category.

### Question 3

Which category and event time field did you choose for the Case data stream?

- [ ] A. Profile, Created Date
- [ ] B. Other, none
- [x] **C. Engagement, Created Date** ✅
- [ ] D. Engagement, Closed Date

**Answer:** C

> [!TIP]
>
> **Why:** Case is time-oriented, so it uses Engagement with Created Date as the Event Time Field.

### Question 4

Which category did you choose for Case History (`CaseHistory2`)?

- [ ] A. Profile
- [ ] B. Engagement
- [x] **C. Other** ✅
- [ ] D. Account

**Answer:** C

> [!TIP]
>
> **Why:** Case History was set to Other. Its stream is named `CaseHistory2_Home`.

### Question 5

Can the object category be changed after the data stream is created?

- [ ] A. Yes, at any time
- [x] **B. No, it can't be changed** ✅
- [ ] C. Only by an admin after 30 days
- [ ] D. Only for Profile data

**Answer:** B

> [!TIP]
>
> **Why:** The category affects how data is unified and can't be changed, so choose it carefully.

### Question 6

How many data streams are created by deploying the Sales data bundle from Salesforce CRM?

- [ ] A. One
- [ ] B. Three
- [x] **C. Six** ✅
- [ ] D. Twelve

**Answer:** C

> [!TIP]
>
> **Why:** The project states that six new data streams are created.

### Question 7

Which are valid data sources for Data 360 according to this unit?

- [x] **A. Other Salesforce orgs** ✅
- [x] **B. Marketing Cloud Engagement business units** ✅
- [x] **C. CSV files** ✅
- [x] **D. External platforms** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists other Salesforce orgs, Marketing Cloud Engagement business units, external platforms, CSV files, and more.

### Question 8

What should you do if a data stream deployment runs into issues?

- [ ] A. Delete the playground immediately
- [x] **B. Wait a few minutes and retry the deployment** ✅
- [ ] C. Change the object category
- [ ] D. Skip verification

**Answer:** B

> [!TIP]
>
> **Why:** Deployment may take a few minutes. The unit advises waiting and retrying.

### Question 9

Where do you start creating a data stream in Data Cloud?

- [ ] A. Setup > Users
- [x] **B. Connect & Unify > Data Streams > New** ✅
- [ ] C. Segmentation > New
- [ ] D. Reports > New

**Answer:** B

> [!TIP]
>
> **Why:** In Data Cloud, click Connect & Unify, then Data Streams, then New.

### Question 10

What is the purpose of formula fields mentioned in this unit?

- [ ] A. To delete duplicate records
- [x] **B. To normalize data or create basic calculations** ✅
- [ ] C. To create new data spaces
- [ ] D. To change object category

**Answer:** B

> [!TIP]
>
> **Why:** Formula fields manipulate data, either normalizing it or doing basic calculations. They are added in the next step.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | C |
| 5 | B |
| 6 | C |
| 7 | A, B, C, D |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Data Streams](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-data-streams-1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Explore Data 360 Core Functionality**](../README.md) · [↪️ Next **2️⃣ Create Fields and Map Your Data**](../02-create-fields-and-map-your-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
