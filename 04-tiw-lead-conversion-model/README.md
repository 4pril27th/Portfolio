# Lead Conversion Model: The IELTS Workshop (thesis project)

**Notebook:** [tiw_lead_conversion_model.ipynb](tiw_lead_conversion_model.ipynb)

## Goal
Estimate each lead's probability of enrolling at an IELTS centre, so counsellors can contact the most promising leads first. The model is designed to plug into the centre's CRM through a FastAPI endpoint.

> **Data note:** the notebook runs on a **simulated dataset** that mirrors the CRM schema (2,500 leads, 10,723 care-history records). The metrics below only validate the pipeline. They are not real-world results. Swapping in real data only requires replacing the Excel file.

## What I did
- **Labelling:** kept only leads with a final outcome (converted / dropped).
- **Feature engineering** from the lead and care-history tables: urgency (days to exam), recency/frequency of interactions, lead age, returning-customer flag, and placement-test status.
- **Leakage-safe design:** chronological 70/15/15 split, with every learned step (imputation, scaling, encoding, SMOTE) fitted on the training set only.
- **Preprocessing pipeline:** StandardScaler, One-Hot encoding, and a **KNN Imputer** with *k* chosen by a masking test (hide 20% of known values, compare MAE with median imputation), plus **SMOTE-NC** for class balance.
- **Feature selection:** correlation filter (|r| > 0.8) combined with mutual information.
- **Model selection:** grid search over Logistic Regression, Decision Tree, Random Forest and XGBoost on the validation set. Selection prioritises **recall** under a precision floor, then tunes the decision threshold to an 80% recall target.
- **Robustness checks:** overfitting check (train vs. validation AUC) and sensitivity to four missing-value strategies over 5 seeds (AUC spread 0.003, smaller than the seed-to-seed std of 0.007).
- **Explainability:** coefficient importance plus permutation importance. Recency and frequency of interactions dominate.
- **Deployment:** serialised the full pipeline with joblib and sketched a `POST /predict` FastAPI service.
