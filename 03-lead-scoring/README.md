# Lead Scoring

**Notebook:** [lead_scoring.ipynb](lead_scoring.ipynb) (Google Colab)

## Goal
Predict which leads of an online-education business will convert, and give every lead a 0–100 score so sales can prioritise.

## Data
9,240 leads × 39 columns: lead source, website behaviour (visits, time on site, page views), profile and activity scores.

## What I did
- **Cleaning:** treated "Select" placeholders as missing, used median/"Missing" imputation with missing-value flags, and mapped ordinal index columns.
- **Encoding:** ordinal, one-hot and target encoding. Dropped duplicate and constant features.
- **Feature selection:** mutual information (information gain) followed by p-value filtering.
- **Modelling:** train/validation/test split, scaling, and **SMOTE** for class imbalance. Compared Logistic Regression, Decision Tree, Random Forest and XGBoost on ROC-AUC.
- **Scoring:** converted predicted probabilities into a 0–100 lead score with **Hot (80–100) / Warm (50–79) / Cold (0–49)** segments, and exported the file for sales and marketing.
- **EDA:** conversion rate by source, occupation and lead quality. Time on website and repeat visits are the strongest intent signals.

## Results (test set)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest** (selected) | 0.867 | 0.964 | 0.681 | 0.798 | **0.930** |

On validation, Random Forest (AUC 0.941) beat Logistic Regression (0.934), XGBoost (0.927) and Decision Tree (0.832).
