# Telecom Customer Churn Analysis & Prediction

Business Intelligence practical project in the telecommunications sector.

![Power BI Dashboard](dashboard/Dashboard.png)

## Objective

Analyze customer churn, identify associated factors, build an executive Power BI report, and compare machine learning classification models for predicting churn.

## Dataset

IBM Telco Customer Churn sample (fictional company): 7,043 customers and 21 original columns. The cleaned CSV includes ChurnFlag (1 = Yes, 0 = No).

Source: https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv

## Files

- `Telco_Customer_Churn.csv`: original data.
- `Telco_Customer_Churn_Cleaned.csv`: cleaned data.
- `Phase_2_EDA.ipynb`: cleaning, analysis questions, charts, and commentary.
- `Phase_4_Machine_Learning.ipynb`: three classifiers and evaluation.
- `docs/BI_Project_Documentation.pdf`: project report.
- `dashboard/Dashboard.png`: supplied Power BI snapshot.
- `dashboard/Telecom_Customer_Churn.pbix`: editable Power BI report.

## Running the notebooks

Install Python 3 and the packages in requirements.txt. Open the notebooks from the repository root, keeping both CSV files in the same folder. Run EDA first, then machine learning.

## Findings

- Overall churn: 26.54%; retention: 73.46%.
- Month-to-month contracts have the highest observed churn rate by contract (42.7%).
- Logistic Regression was selected by training cross-validation F1. On the held-out test set, its accuracy was 80.55% and F1 was 60.40%.
- The dashboard snapshot presents counts by several segments. For churn-rate comparisons, use Average of ChurnFlag and percentage formatting; set the retention gauge maximum to 100%.

The project uses educational sample data and does not establish causal effects.

## Submission note

The public documentation retains the project content and team names, but omits student IDs for privacy. The original submission copy is maintained separately.
