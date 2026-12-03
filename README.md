# Data Analytics Portfolio — Nguyen Son Anh

Management Information Systems student at the National Economics University (NEU), Hanoi.
This repository collects my data analytics, machine learning and information-systems projects.

**Tools:** Python (pandas, scikit-learn, XGBoost, LightGBM, imbalanced-learn) · SQL Server (T-SQL) · Power BI (DAX) · Excel · UML · Google Colab

## Projects

### Machine learning

| # | Project | Problem | Best model and result |
|---|---|---|---|
| 03 | [Lead Scoring](03-lead-scoring/) | Predict which of 9,240 leads will convert, then score them 0–100 | Random Forest: test ROC-AUC 0.93, precision 0.96 |
| 04 | [CRM Web App with Lead Scoring: The IELTS Workshop](04-tiw-lead-conversion-model/) | Graduation thesis: CRM web app (ASP.NET Core, SQL Server) with a lead-conversion model served by FastAPI | Recall-first Logistic Regression in a leakage-safe pipeline; all 36 UAT cases passed |
| 05 | [Customer Churn Prediction](05-customer-churn-prediction/) | Data Analyst internship at MISA JSC: predict 90-day churn from 2.5M product usage logs | Logistic Regression: F1 0.98, ROC-AUC 0.996 |
| 06 | [Obesity Level Prediction](06-obesity-level-prediction/) | Classify 4 obesity levels from lifestyle data | XGBoost: test accuracy 85.7%, weighted F1 0.86 |

### Business intelligence (Power BI)

| # | Project | Scope | Output |
|---|---|---|---|
| 01 | [Global Superstore Sales Analysis](01-global-superstore-sales-analysis/) | $12.6M revenue, 25.7K orders, 2012–2015 | 4-page dashboard, market and product insights, 12-month action plan |
| 02 | [Fashion Marketing Campaign Analysis](02-fashion-marketing-campaign-analysis/) | Paid-social campaigns of a fashion brand, May 2024 | Campaign, SKU and ROAS dashboard with budget recommendations |

### Information systems and databases

| # | Project | Scope |
|---|---|---|
| 07 | [Pharmacy Sales Management Database](07-pharmacy-sales-database/) | SQL Server schema with batch/expiry (FEFO) stock tracking, triggers and reporting views |
| 08 | [Supply Chain Management System: UML Modelling](08-scm-uml-modeling/) | 9 UML diagrams for an SCM system integrated with ERP, MES, WMS, OMS and TMS |
| 09 | [Goldsun Online Sales MIS](09-goldsun-online-sales-mis/) | Full MIS project plan: requirements, BFD/DFD, ERD (3NF), UI and budget |

## Repository layout

Each folder holds the original deliverable (notebook, `.pbix` + PDF export, or report) and a short README with the problem, approach and results.
Notebooks run on Google Colab; the BI dashboards open in Power BI Desktop.
