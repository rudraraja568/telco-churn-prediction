# Telco Customer Churn Prediction (Logistic Regression)

**Team project** – BBA 6th Semester, Predictive Analytics, Chanakya University (25 April 2026).
Team: Rudra Raja, Nandhana Hari, Pranav Alungal Pundareekashan, Barsharani Mishra, Uday Kumar D.

## Objective
Predict which telecom customers are likely to churn, find the factors linked to churn, and suggest retention actions.

## Dataset
IBM / Kaggle *Telco Customer Churn* (`WA_Fn-UseC_-Telco-Customer-Churn.csv`) – 7,043 customers, 21 columns. Target: `Churn` (Yes/No).
Churn rate: **26.54%** (1,869 churned, 5,174 stayed).

## Tools
Python (Pandas, scikit-learn, Seaborn) in Google Colab · Excel (results workbook) · PowerPoint

## Method
1. Loaded and inspected data; converted `TotalCharges` to numeric and filled blanks with the median.
2. Label-encoded categorical columns; 80/20 train-test split (`random_state=42`).
3. Trained `LogisticRegression(max_iter=1000)`; evaluated with confusion matrix and classification report.
4. Used predicted probabilities to define risk bands (high > 0.5, medium 0.3–0.5, low < 0.3).

## Results (Colab run – report)
| Metric | Value |
|---|---|
| Accuracy | 82% |
| Churn precision / recall / F1 | 0.68 / 0.58 / 0.62 |
| Confusion matrix (test = 1,409) | TN 935 · FP 101 · FN 158 · TP 215 |

**Second run (Excel workbook, `data/Telco_Churn_Analysis.xlsx`):** 7,032 records after dropping blank `TotalCharges`, one-hot encoding. Accuracy 72.6%, ROC-AUC 0.835, churn recall 79.7%, churn precision 49.1%. This version prioritises catching churners at the cost of more false alarms.

## Key findings (from EDA charts)
- Month-to-month contracts churn far more than 1- or 2-year contracts.
- Churners have shorter tenure and higher monthly charges.
- Electronic-check payers churn the most.
- Higher-risk groups: senior citizens, fibre-optic internet users, paperless billing.

## Recommendations
Move month-to-month customers to annual contracts, strengthen onboarding in the first 12 months, encourage auto-pay, and score customers monthly using churn probabilities.

## Limitations
- Class imbalance: churn recall is only 58% in the Colab run.
- Coefficients from label-encoded, unscaled features are not directly comparable; EDA charts support the main drivers.
- Expected-impact figures in the recommendations are planning assumptions, not measured results.

## Files
- `CUSTOMER_CHURN_PREDICTION_REPORT_01.pdf` – full project report
- `Churn_Prediction_Report.pptx` – presentation
- `Telco_Churn_Analysis.xlsx` – Excel workbook with model results, ROC data and recommendations
