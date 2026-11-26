# Loan Approval EDA & Statistical Modeling

## Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA), statistical hypothesis testing, and financial risk feature engineering on a dataset of **614 loan applications** across **13 features**. Structured across three progressive sprints, the objective is to identify key demographic and financial drivers behind loan approval decisions and establish a multi-factor credit-risk assessment framework.

## Repository Structure
```text
loan-approval-eda-statistics/
├── data/
│   ├── loan_sanction_train.csv          # Raw dataset (614 records, 13 features)
│   └── Cleaned_loan_sanction_train.csv  # Cleaned & feature-engineered dataset
├── Loan_Approval_EDA_Sprint1.ipynb      # Sprint 1: Data cleaning, validation & missing-value imputation
├── Loan_Approval_EDA_Sprint2.ipynb      # Sprint 2: Univariate, bivariate & multivariate visual EDA
├── Loan_Approval_EDA_Sprint3.ipynb      # Sprint 3: Statistical hypothesis testing & risk feature engineering
└── README.md
```

## Tools & Libraries Used
Python

Pandas & NumPy — Data cleaning, missing-value imputation, and feature engineering

SciPy — Statistical hypothesis testing (Chi-Square, Independent T-Test, ANOVA)

Matplotlib & Seaborn — Univariate, bivariate, and multivariate data visualizations

## Methodology & Key Findings
Sprint 1 — Data Cleaning & Validation (Loan_Approval_EDA_Sprint1.ipynb): Handled missing values across categorical and numerical fields, validated data types, and standardized applicant records across 614 applications.

Sprint 2 — Visual Exploratory Data Analysis (Loan_Approval_EDA_Sprint2.ipynb): Analyzed applicant demographics, income distributions, property areas, and credit history patterns across approval outcomes.

Sprint 3 — Statistical Testing & Risk Feature Engineering (Loan_Approval_EDA_Sprint3.ipynb):

Credit History vs. Loan Approval (Chi-Square Test): Proved a statistically significant relationship between an applicant's credit history and loan approval outcome (p < 0.001).

Income vs. Loan Amount (Correlation Analysis): Identified a moderate positive correlation between applicant income and requested loan amount (r = 0.57).

Group Comparisons (T-Test & ANOVA): Evaluated income and loan amount distributions across education levels, property areas, and approval statuses.

Financial Risk Feature Engineering: Created 6 domain-specific risk features (Total_Household_Income, IncomeToLoan_Ratio, Estimated_EMI, EMIBurden_Ratio, and tiered income/EMI burden segments) to strengthen credit evaluation.

## How to Run
Clone this repository or download the project folder.

Ensure the data/ directory remains in the same root folder as the three .ipynb notebooks.

Run the notebooks sequentially in Jupyter Notebook or Google Colab (Sprint1 → Sprint2 → Sprint3).
