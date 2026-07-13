💳 LoanTap Credit Risk Analysis using Logistic Regression

📖 Overview

This repository contains an end-to-end Credit Risk Analysis project for LoanTap, an online lending platform that provides customized loan products to salaried professionals and businesses. The objective is to predict whether a borrower is likely to repay a personal loan, enabling LoanTap to make informed underwriting decisions and optimize repayment terms.

The project covers the complete data science workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, logistic regression modeling, model evaluation, and business recommendations.

🎯 Business Objective

LoanTap aims to automate its loan underwriting process by assessing the creditworthiness of loan applicants. The goal is to build a classification model that predicts the likelihood of loan repayment based on an applicant's financial, employment, and credit history.

The insights generated from this analysis can help LoanTap:

Identify low-risk and high-risk borrowers.
Improve loan approval decisions.
Reduce loan defaults.
Optimize repayment terms based on borrower risk.
📂 Dataset

Dataset: https://drive.google.com/file/d/1ZPYj7CZCfxntE8p2Lze_4QO4MyEOy6_d/view?usp=sharing

The dataset contains borrower information, loan details, employment history, financial status, and loan repayment outcomes.

Target Variable
loan_status – Indicates whether the loan was successfully repaid or defaulted.
🛠️ Project Workflow
1. Data Preprocessing
Handling missing values
Removing duplicates
Data type conversions
Outlier detection and treatment
Feature encoding
Feature scaling
Date feature extraction
2. Exploratory Data Analysis (EDA)
Distribution analysis
Correlation analysis
Class imbalance analysis
Borrower profile analysis
Loan amount and income analysis
Credit utilization and debt analysis
3. Feature Engineering
Employment length transformation
Credit history calculation
Address feature extraction
Encoding categorical variables
Feature selection
4. Model Building
Logistic Regression
Train-Test Split
Model Training
Probability Prediction
Threshold Selection
5. Model Evaluation
Accuracy
Precision
Recall
F1 Score
ROC-AUC
Confusion Matrix
Precision-Recall Tradeoff
📊 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Statsmodels
