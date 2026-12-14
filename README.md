# Churn Intent Detection in Tokopedia User Reviews

This project compares six models for detecting churn intent in Tokopedia user reviews. The results are shown in an interactive Tableau dashboard.

**Live dashboard:** [Tableau Public] (https://public.tableau.com/views/ChurnDashboardFinal-fixed/Dashboard1)

![Dashboard preview](<img width="1339" height="1139" alt="Dashboard 2" src="https://github.com/user-attachments/assets/38955ec1-b09b-4129-84f5-b25a2e1a8352" />
<img width="1339" height="1239" alt="Dashboard 1" src="https://github.com/user-attachments/assets/1034649b-2eac-4e6d-b89a-57754b779dfa" />
)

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

## Tools

Python for data preparation and modeling, Excel for the dashboard data, and Tableau Public for the visualization.

## Paper, data, and code

Irisha, K. D. and Fajar, A. N. *Churn Intent Detection in Tokopedia User Reviews Utilizing Machine Learning and IndoBERT.*

Data and code: [doi.org/10.5281/zenodo.22733811](https://doi.org/10.5281/zenodo.22733811)

## Files in this repository

- `Churn Dashboard Final - fixed.twbx`: the Tableau packaged workbook
- `dashboard-preview.png`: a screenshot of the dashboard

## Author

Kevina Diva Irisha, BINUS University (MMSI).
