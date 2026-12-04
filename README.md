📊 Customer Churn Exploratory Data Analysis & Interactive Streamlit App

An end-to-end Exploratory Data Analysis (EDA) notebook and interactive Streamlit dashboard built with Python, Pandas, NumPy, Matplotlib, and Seaborn to uncover customer demographics, service subscriptions, contract types, and billing patterns driving telecom customer churn.

🎯 Project Overview

Customer retention is critical for subscription-based businesses. This project analyzes a telecom dataset of 7,043 customers across 21 attributes in two formats:

Jupyter Notebook (Customer_churn_Dataset.ipynb): Step-by-step data inspection, data cleaning, statistical aggregations, and static visual analysis, plus a Google Colab + Cloudflare Tunnel (cloudflared) deployment setup.

Streamlit Web Application (app.py): An interactive, multi-tab dashboard with dynamic sidebar filters, real-time KPI cards, and custom CSV upload support.

🔍 Key Analytical Insights

Overall Churn Rate: Out of 7,043 total customers, 1,869 (26.5%) churned while 5,174 (73.5%) were retained.

Average Monthly Charges: $64.76 across the customer base.

Tenure Impact: Churn spikes heavily during the first 1–5 months of service, whereas customers who stay beyond 60–72 months demonstrate strong loyalty.

Contract & Payment Drivers: Customers on Month-to-month contracts, Fiber optic internet plans, and Electronic check payment methods exhibit significantly higher churn rates than customers on one- or two-year contracts.

Senior Citizen Segment: Normalized cross-tabulation heatmaps highlight a notably higher proportional churn rate among senior citizens (Yes) compared to non-senior citizens (No).

🧹 Data Cleaning & Preprocessing

The notebook and web application apply the following data hygiene steps:

Handling Blank Strings in TotalCharges: Replaced whitespace entries (" ") with "0" and cast the column from object (string) to float.

Feature Encoding for Readability: Converted SeniorCitizen binary values (0 and 1) into descriptive categories ("No" and "Yes").

Data Integrity Checks: Verified 0 duplicate records (df.duplicated().sum()) and 0 missing values (df.isnull().sum()) across all 21 columns.

📈 Visualizations Included

Target Distribution: Bar charts (sns.countplot) and percentage pie chart illustrating the Churn vs. No Churn split.

Numerical Distributions:

Stacked histogram (sns.histplot) of customer tenure split by Churn.

Kernel Density Estimate (sns.kdeplot) of TotalCharges by Churn.

4×4 Categorical Countplot Matrix: A 16-subplot grid comparing Churn across gender, SeniorCitizen, Partner, Dependents, PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies, Contract, PaperlessBilling, and PaymentMethod.

Normalized Churn Rate Heatmaps: Percentage heatmaps (pd.crosstab(..., normalize='index') * 100) for SeniorCitizen and Contract vs. Churn.

📂 Repository Structure

├── Customer_churn_Dataset.ipynb   # Complete EDA Jupyter/Colab notebook & Cloudflare tunnel launcher
├── app.py                         # Standalone Streamlit dashboard application
├── Customer Churn.csv             # Telecom customer churn dataset (7,043 rows × 21 columns)
├── requirements.txt               # Python dependencies for local or Streamlit Cloud deployment
└── README.md                      # Project documentation
