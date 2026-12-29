# Build Predictive AI Models

> [!NOTE]
>
> Section 4 of 4 · Module [Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag) · original page: [Build Predictive AI Models](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/build-predictive-ai-models)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to add predictive AI to Data 360 using AI Models (the new name for Einstein Studio as of the Spring '26 release). You can connect an external model with Bring Your Own Model (BYOM), for example from Amazon SageMaker or Google Vertex AI. You can also train a model from scratch on unified Data 360 data. You then operationalize the predictions in batch with a Batch Data Transform or in real time with Flow Builder. You also need to know the scale limits and how Inferences billing works.

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **3️⃣ Ground AI with Search Indexes and Retrievers**](../03-ground-ai-with-search-indexes-and-retrievers/README.md)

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

### 1. Bring Your Own Model (BYOM) architectures

- BYOM connects external predictive models, such as those built in Amazon SageMaker or Google Vertex AI, to Data 360 through AI Models.
- BYOM lets you run predictive queries against live Data 360 data. You avoid the security risks and latency of extracting that data into a third-party system.
- A connected BYOM model supports a maximum of 100 input variables per tenant. This is the width limit. An input variable is a field such as Age, Annual Income or Last Purchase Date.
- A real-time inference request to an external provider is capped at 200 rows per request. This is the volume limit. A row is one record, such as a customer or a transaction.
- If an external model needs more than 100 fields, it will not integrate seamlessly. You must prune the least impactful fields. In the Cumulus Financial example, a 150-field fraud model needs 50 fields removed.
- If more than 200 rows must be scored at once, split them into multiple payloads. For example, 500 transactions become at least three requests: 200, 200 and 100.

### 2. Training predictive models from scratch

- If you have no external model, you can build, train and evaluate predictive models in AI Models using the unified data in Data 360. Data does not leave the Salesforce trust boundary.
- Training needs a minimum of 400 rows. The maximum is 20 million rows. With the XGBoost algorithm, the system automatically samples a representative 5 million rows.
- A maximum of 2 model training jobs can run concurrently per org. Extra requests are queued until a job finishes.
- Models built from scratch are limited to 50 input variables. BYOM allows 100.
- Numeric variables are automatically grouped into up to 10 categorical ranges based on distribution.
- Text variables support a maximum of 100 unique categories. If a field has more, the top 100 are kept and the rest are grouped into 'Other'.
- Missing numeric values go into 'Unspecified'. Null text values go into 'Null'. A single text variable can therefore show up to 102 categories.
- XGBoost is a gradient boosting library. It builds decision trees sequentially, and each tree corrects the errors of the previous ones. It has built-in regularization to prevent overfitting and supports parallel processing.

### 3. Operationalizing predictions

- An activated model generates inferences. An inference includes the prediction, optional prescriptions for action, and the top predictors behind the outcome.
- For high-volume bulk scoring, configure a Batch Data Transform. It runs an AI Model against an input DMO and writes prediction scores to a target DMO.
- For event-driven or user-facing use, use Real-Time Predictions in Flow Builder. The flow reacts instantly to the outputs of an activated model.
- Example: a 92% mortgage propensity inference triggers a Data Cloud-triggered flow. The flow creates a Lead in Sales Cloud and posts an alert with the top predictors to the loan officer's Slack channel.

### 4. Billing and scale limits

- An org can have a maximum of 2,000 active models running concurrently. It can have up to 100 active prediction jobs.
- Predictive AI usage is billed under the Inferences usage type, called Data 360 Inferences under Flex Credits.
- Credits are based on the total number of unique inferences produced.
- Billing applies equally to internal models built in AI Models and to external BYOM models.
- One inference covers the prediction, the prescription and the top predictors, so you are not charged three times for the full context of one decision.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AI Models | The new name for Einstein Studio as of the Spring '26 release. It is where you connect, build, train, evaluate and activate predictive models in Data 360. |
| Bring Your Own Model (BYOM) | An architecture that connects externally built models, such as those from Amazon SageMaker or Google Vertex AI, to Data 360 for predictions on live data. |
| Input variable | A single field or column, such as Age or Customer City, that a model analyzes to make a prediction. |
| Inference | The output of a model. It includes the prediction, optional prescriptions and the top predictors. It is the billing unit for predictive AI. |
| XGBoost | An optimized gradient boosting algorithm that sequentially builds decision trees to correct earlier errors. It has built-in regularization and supports parallel processing. |
| Batch Data Transform | A transform that runs an AI Model against an input DMO and writes prediction scores to a target DMO for bulk scoring. |
| Real-Time Predictions in Flow Builder | Flow automation that reacts instantly to the outputs of an activated model. |
| Other / Unspecified / Null categories | Automatic categories. 'Other' holds text values beyond the top 100. 'Unspecified' holds missing numeric values. 'Null' holds null text values. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] BYOM: 100 input variables per tenant, 200 rows per real-time request.
- [ ] From scratch: 400 rows minimum, 20 million rows maximum, XGBoost samples 5 million, 2 concurrent training jobs, 50 input variables.
- [ ] Numeric variables are grouped into up to 10 ranges. Text variables keep the top 100 categories, with the rest in 'Other', plus 'Null' or 'Unspecified' (up to 102).
- [ ] Batch Data Transform is for bulk scoring into a target DMO. Real-Time Predictions in Flow Builder is for event-driven use.
- [ ] An inference is the prediction, prescription and top predictors, and it is billed once.
- [ ] Billing applies equally to internal and BYOM models. Org limits are 2,000 active models and 100 active prediction jobs.
- [ ] Einstein Studio was renamed AI Models as of Spring '26.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the maximum number of input variables allowed for a Connected Model (BYOM) per tenant?

- [ ] A. 50 variables.
- [x] **B. 100 variables.** ✅
- [ ] C. 2,000 variables.
- [ ] D. Unlimited variables.

**Answer:** B

> [!TIP]
>
> **Why:** A connected BYOM model supports a maximum of 100 input variables per tenant. 50 is the limit for models built from scratch. 2,000 is the active-model limit, not a variable limit.

### Question 2

When training a model from scratch in AI Models, how does the system handle a text variable that contains 150 unique categories?

- [ ] A. It fails the training job and requires the architect to manually delete 50 categories.
- [ ] B. It ignores the text variable entirely and only trains on numeric fields.
- [x] **C. It keeps the top 100 categories and groups the remaining 50 into an "Other" category.** ✅
- [ ] D. It seamlessly processes all 150 categories because there is no limit on text variations.

**Answer:** C

> [!TIP]
>
> **Why:** Text variables support a maximum of 100 unique categories. The top 100 are retained and the rest are automatically grouped into 'Other'. The job does not fail, and the variable is not ignored.

### Question 3

How is credit consumption calculated under the Inferences usage type?

- [ ] A. It charges separately for the prediction, the prescription, and the top predictors.
- [ ] B. It only charges credits if the model was built from scratch in AI Models.
- [x] **C. It is based on the number of unique inferences produced, regardless of whether the model is internal or BYOM.** ✅
- [ ] D. It charges a flat hourly rate for every active model.

**Answer:** C

> [!TIP]
>
> **Why:** Billing is based on unique inferences produced. It applies equally to internal and BYOM models. One inference bundles the prediction, the prescription and the top predictors.

### Question 4

What is the maximum number of rows per real-time inference request to an external BYOM provider?

- [ ] A. 100 rows
- [x] **B. 200 rows** ✅
- [ ] C. 400 rows
- [ ] D. 20 million rows

**Answer:** B

> [!TIP]
>
> **Why:** A real-time inference payload is capped at 200 rows per request to prevent network timeouts and latency.

### Question 5

500 transactions need real-time scoring by a BYOM model. What is the minimum number of inference requests required?

- [ ] A. 1
- [ ] B. 2
- [x] **C. 3** ✅
- [ ] D. 5

**Answer:** C

> [!TIP]
>
> **Why:** With 200 rows per request, 500 rows need at least 3 requests, for example 200, 200 and 100.

### Question 6

Which statements about training a model from scratch are correct?

- [x] **A. The minimum training data is 400 rows.** ✅
- [x] **B. XGBoost samples 5 million rows automatically from large datasets.** ✅
- [x] **C. Up to 2 training jobs can run concurrently per org.** ✅
- [ ] D. Models can use up to 100 input variables.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The minimum is 400 rows, XGBoost samples 5 million rows, and 2 concurrent jobs are allowed. Models built from scratch are limited to 50 input variables. 100 is the BYOM limit.

### Question 7

Why can a single text variable show up to 102 categories?

- [x] **A. 100 top values plus 'Other' and 'Null' (or 'Unspecified')** ✅
- [ ] B. 100 top values plus 2 numeric ranges
- [ ] C. Because the limit is 100 per tenant plus 2 per model
- [ ] D. Because XGBoost adds two extra categories

**Answer:** A

> [!TIP]
>
> **Why:** The top 100 values are kept, the remainder goes to 'Other', and missing or null values go to 'Null' or 'Unspecified'. That is up to 102.

### Question 8

Which approach is best for scoring millions of records in bulk and writing the scores to a DMO?

- [ ] A. Real-Time Predictions in Flow Builder
- [x] **B. Batch Data Transform** ✅
- [ ] C. Slack alert
- [ ] D. Manually exporting data to SageMaker

**Answer:** B

> [!TIP]
>
> **Why:** A Batch Data Transform runs an AI Model against an input DMO and writes prediction scores to a target DMO. Flow Builder is for event-driven, real-time use.

### Question 9

What are the org-level scale limits for predictive AI?

- [x] **A. 2,000 active models and 100 active prediction jobs** ✅
- [ ] B. 100 active models and 2,000 active prediction jobs
- [ ] C. 50 active models and 10 prediction jobs
- [ ] D. Unlimited active models

**Answer:** A

> [!TIP]
>
> **Why:** An org can have up to 2,000 active models and up to 100 active prediction jobs.

### Question 10

What does an inference include?

- [ ] A. Only the prediction
- [x] **B. The prediction, optional prescriptions and the top predictors** ✅
- [ ] C. Only the top predictors
- [ ] D. The training dataset

**Answer:** B

> [!TIP]
>
> **Why:** An inference includes the core prediction, optional prescriptions for action, and the top predictors that drove the outcome.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | C |
| 4 | B |
| 5 | C |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build Predictive AI Models](https://trailhead.salesforce.com/content/employee/modules/data-360-advanced-analytics-ai-modeling-and-unstructured-data-rag/build-predictive-ai-models)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data 360 Advanced Analytics, AI Modeling, and Unstructured Data (RAG)**](../README.md) · [⬅️ Previous **3️⃣ Ground AI with Search Indexes and Retrievers**](../03-ground-ai-with-search-indexes-and-retrievers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
