# CRM Web Application with Lead Scoring: The IELTS Workshop (graduation thesis)

**Files:** [thesis-report.pdf](thesis-report.pdf) (full thesis, in Vietnamese) · [tiw_lead_conversion_model.ipynb](tiw_lead_conversion_model.ipynb) (model notebook)

## Goal
The IELTS Workshop's Nguyen Van Cu centre tracked leads in shared Google Sheets and counsellors' personal chats. The thesis replaces that with a CRM web app covering the whole customer journey, from lead intake, counselling and conversion to class placement, support and loyalty care. A machine-learning score shows each lead's chance of enrolling, so counsellors can prioritise.

> **Data note:** the model is trained on a **simulated dataset** that mirrors the CRM schema (2,500 leads created Jan–Nov 2026, 10,723 care-history records). The metrics below only validate the pipeline. They are not real-world results.

## What I did
- **Analysis and design:** surveyed the as-is process and wrote functional and non-functional requirements. Modelled a use case diagram with 5 actors, detailed use case specifications, sequence and class diagrams, and a 15-table SQL Server database that separates the learner from the paying customer (an age-based rule).
- **Application:** built a 3-layer web app in ASP.NET Core and SQL Server (EF Core migrations), with role-based access and lead, student, course, support-ticket, loyalty and reporting modules.
- **Model:**
  - Feature engineering covers urgency, interaction recency and frequency, lead age, returning customer and placement-test status.
  - The pipeline is leakage-safe: chronological 70/15/15 split, KNN imputation and SMOTE-NC, all fitted on the training set only.
  - Grid search over Logistic Regression, Decision Tree, Random Forest and XGBoost, with recall-first selection and threshold tuning.
- **Integration:** served the model as a separate FastAPI microservice that the CRM calls to store and display each lead's score.
- **Testing:** unit tests (3 cases) and integration tests (3 cases), plus 36 user acceptance test cases run with counsellors, customer-care staff and managers. All UAT cases passed.

## Results
- The selected Logistic Regression caught 69.5% of converting leads on the test set (AUC 0.647). The thesis discusses the limits of the small simulated sample.
- Main drivers: days since last interaction and number of interactions.
