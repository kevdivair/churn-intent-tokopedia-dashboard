# Churn Intent Detection in Tokopedia User Reviews

This project compares six models for detecting churn intent in Tokopedia user reviews. The results are shown in an interactive Tableau dashboard.

**Live dashboard:** [Tableau Public](https://public.tableau.com/views/ChurnIntentDashboard/Dashboard2)

## Dashboard preview
<img width="1339" height="1239" alt="Churn_Dashboard1" src="https://github.com/user-attachments/assets/b1784640-4adb-4fb6-af25-e60c39c192bc" />
<img width="1339" height="1139" alt="Churn_Dashboard2" src="https://github.com/user-attachments/assets/66647539-311b-481d-b0f2-fa7d8ef14077" />

## About the project

Some users say they plan to leave a platform in their reviews. This project detects that churn intent in Indonesian-language Tokopedia reviews from Google Play.

- **Data:** 23,198 labeled reviews (Dec 2024 to Mar 2026). 716 of them (3.09%) express churn intent.
- **Test set:** 4,640 held-out reviews, including 143 churn cases. The decision threshold is 0.5.
- **Models:** Multinomial Naive Bayes (unweighted and weighted), Logistic Regression, LightGBM, mBERT, and IndoBERT.

## Key results

IndoBERT performed best on the churn-intent class.

| Metric | IndoBERT |
|---|---|
| Recall | 0.82 |
| Precision | 0.70 |
| F1-score | 0.76 (five-seed mean 0.810 ± 0.012) |

On the test set, IndoBERT found 117 of the 143 churn reviews, with 49 false positives and 26 false negatives.

## What the dashboard shows

- KPI tiles for dataset size, churn share, and IndoBERT recall, precision, F1, and PR-AUC
- Recall, precision, and F1 of all six models on the churn-intent class
- IndoBERT confusion matrix
- F1-score with 95% bootstrap intervals (1,000 resamples of the 143 churn cases)
- Data pipeline funnel and class balance

## Key findings

1. **IndoBERT is the best model for detecting churn intent in Tokopedia user reviews** (F1 0.76, recall 0.82, 117 of 143 churn reviews caught).
2. **Shipping delay is the most frequent single complaint** (71 reviews, 9.9%), followed by system-cancelled orders (58 reviews, 8.1%). This can serve as feedback for the e-commerce app to improve its operational services as part of a customer retention strategy.
3. **Operational issues outweigh pricing issues** among churn-intent reviews (29.9% vs. 14.8%).

## Tools

Python for data preparation and modeling, Excel for the dashboard data, and Tableau Public for the visualization.

## Paper, data, and code

Irisha, K. D. and Fajar, A. N. *Churn Intent Detection in Tokopedia User Reviews Utilizing Machine Learning and IndoBERT.*

Data and code: [doi.org/10.5281/zenodo.22733811](https://doi.org/10.5281/zenodo.22733811)

## Files in this repository

- `Churn Intent Dashboard.twbx`: the Tableau packaged workbook

## Author

Kevina Diva Irisha, BINUS University (MMSI).
