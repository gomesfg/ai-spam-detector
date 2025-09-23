# Spam Message Classification Application using Artificial Intelligence

## Project Overview

This project delivers a machine learning-based solution for the automated classification of SMS messages as either **legitimate** or **spam**. The initiative was designed to address productivity losses, cybersecurity risks, and operational inefficiencies caused by unsolicited communications.

The solution leverages **data mining techniques** and **predictive modeling**, implemented using **Decision Tree**, **Random Forest**, and **Naive Bayes** algorithms. The approach follows the **CRISP-DM methodology**, ensuring structured development from data understanding to deployment readiness.

---

## Objectives

- Perform exploratory and statistical analysis of SMS data.
- Identify the most frequent words in the dataset.
- Evaluate the distribution of legitimate and spam messages over time.
- Generate descriptive statistics of message word counts by month.
- Build and validate predictive models to classify messages automatically.
- Assess business impact in terms of productivity and security risk reduction.

---

## Dataset

- **Samples:** 5,574 SMS messages
- **Attributes:** 154 features, including word frequency, counts, and metadata
- **Spam Proportion:** Approximately 13%
- **Target Variable:** `IsSpam` (1 = spam, 0 = legitimate)

---

## Methodology

The project followed the **CRISP-DM framework**:

1. **Business Understanding** – Define the impact of spam on productivity and security.
2. **Data Understanding** – Exploration of attributes and distributions.
3. **Data Preparation** – Tokenization, stopword removal, punctuation removal, lowercasing, stemming, and feature engineering.
4. **Modeling** – Implementation of Decision Tree, Random Forest, and Naive Bayes (MultinomialNB).
5. **Evaluation** – Metrics applied: Accuracy, Precision, Recall, and AUC.
6. **Deployment Readiness** – Designed for integration into email, SMS, and enterprise communication platforms.

---

## Statistical Findings

- **Frequent words identified:** “call”, “now”, “can”, “get”, “will”.
- **Message distribution:** January recorded the highest number of spam messages.
- **Word count statistics:** Average ≈ 16 words per message; min = 2, max = 190.
- **Highest sequence of legitimate messages:** February 13, 2017 (72 messages).

---

## Model Performance

| Algorithm     | Accuracy | Precision | Recall | AUC  |
| ------------- | -------- | --------- | ------ | ---- |
| Decision Tree | 0.90     | 0.94      | 0.85   | 0.90 |
| Random Forest | 0.90     | 0.95      | 0.85   | 0.89 |
| Naive Bayes   | 0.89     | 0.89      | 0.90   | 0.92 |

**Key Insight:** Decision Tree and Random Forest achieved the highest accuracy (90%), while Naive Bayes demonstrated superior robustness in classification (AUC = 0.92).

---

## Business Impact and ROI

- **Initial Investment:** USD 30,000
- **Annual Savings:** USD 160,000
  - Productivity Gains: USD 60,000
  - Security Risk Mitigation: USD 100,000
- **Return on Investment:** +433% within 12 months
- **Payback Period:** 4 months

---

## Technology Stack

- **Language:** Python
- **Libraries:** scikit-learn, NumPy, Pandas, Matplotlib, NLTK
- **Framework:** CRISP-DM methodology

---

## Repository Contents

- Source code for preprocessing, model training, and evaluation
- Statistical analysis and visualizations
- Documentation and usage instructions
- Deployment guidelines for integration with enterprise systems

---

## Author

**Felipe Eduardo Gomes**  
Senior Software Developer | Data Science Specialist  
✉️ [felipe.edug@gmail.com](mailto:felipe.edug@gmail.com)
