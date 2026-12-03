# Obesity Level Prediction

**Notebook:** [obesity_prediction.ipynb](obesity_prediction.ipynb)

## Goal
Classify a person's obesity level (4 ordered classes) from demographic and lifestyle answers.

## Data
1,610 records × 14 features. The classes are imbalanced (4.5% / 17.8% / 36.8% / 40.9%).

## What I did
- Validated every value against the data dictionary, checked class balance, and checked feature correlations.
- Split the data into train / validation / test (1,030 / 258 / 322) and scaled features for the linear models.
- Compared **Logistic Regression, Ordinal Logistic Regression, Decision Tree, Random Forest and XGBoost**.
- Chose the model on **macro F1**, because the classes are imbalanced and precision and recall both matter. Then retrained on train + validation and evaluated once on the test set.

## Results
| Model | Validation accuracy | Validation macro F1 |
|---|---|---|
| Logistic Regression | 0.729 | 0.646 |
| Ordinal Logistic Regression | 0.686 | 0.506 |
| Decision Tree | 0.787 | 0.747 |
| Random Forest | 0.841 | 0.800 |
| **XGBoost** (selected) | **0.845** | **0.827** |

**Test set:** XGBoost reached **85.7% accuracy**, weighted F1 0.86 and macro F1 0.83.
