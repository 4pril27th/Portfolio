# Customer Churn Prediction

**Notebook:** [churn_prediction.ipynb](churn_prediction.ipynb)

## Goal
Predict which subscribers of a data platform will stop using it in the next 90 days.

## Data
25 monthly CSV exports of platform usage logs, **2.5M events × 7 columns**, aggregated to one row per user.

## What I did
- **Data quality:** analysed missing IDs and event names by month and showed the event-name gaps were missing at random. Then filled, de-duplicated, and dropped constant columns.
- **Churn framing:** observation date 2026-05-07 and **cut-off 90 days earlier**. Features come only from the window before the cut-off, and the label comes from the 90 days after it, which avoids look-ahead leakage.
- **User-level features:** recency and tenure, frequency (events, active days, events per active day), and inter-visit gap statistics (max, mean, std, coefficient of variation, long-gap flags).
- **Outliers:** log1p transform and 99th-percentile capping.
- **Modelling:** time-series cross-validation, then Logistic Regression, Random Forest, XGBoost and LightGBM.

## Results (test set, 12,079 users)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** (selected) | 0.973 | 0.988 | 0.974 | **0.981** | 0.996 |
| Random Forest | 0.795 | 1.000 | 0.721 | 0.838 | 0.998 |
| XGBoost | 0.636 | 1.000 | 0.505 | 0.671 | 0.991 |
| LightGBM | 0.636 | 1.000 | 0.505 | 0.671 | 1.000 |

The tree models rank users almost perfectly (AUC ≈ 1) but are poorly calibrated at the default 0.5 threshold. Logistic Regression gives the best balance of precision and recall.
