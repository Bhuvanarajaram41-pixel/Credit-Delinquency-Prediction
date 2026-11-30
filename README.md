# Credit Delinquency Prediction & Risk Analysis

## Project Overview

This project focuses on analyzing customer financial and payment-history data to identify patterns associated with credit delinquency and develop machine learning models to predict potential delinquency risk.

Developed as part of the **Tata GenAI-Powered Data Analytics Job Simulation**, the project explores how data analytics and predictive modeling can support informed credit risk assessment and proactive customer management.

## Objectives

- Analyze customer financial profiles and payment behavior.
- Identify patterns and potential indicators associated with credit delinquency.
- Perform data cleaning, preprocessing, and exploratory data analysis.
- Build and evaluate machine learning classification models.
- Compare model performance using appropriate evaluation metrics.
- Explore how predictive insights can support responsible credit risk management.

## Dataset Description

The project uses a simulated customer credit dataset containing **500 records and 21 features**.

Key attributes include:

| Feature | Description |
|---|---|
| Age | Customer age |
| Income | Annual customer income |
| Credit_Score | Customer credit score |
| Credit_Utilization | Credit utilization ratio |
| Missed_Payments | Number of missed payments |
| Loan_Balance | Outstanding loan balance |
| Debt_to_Income_Ratio | Debt relative to income |
| Account_Tenure | Duration of the customer relationship |
| Employment_Status | Customer employment category |
| Month_1 to Month_6 | Monthly payment behavior |
| Delinquent_Account | Target variable indicating delinquency |

**Target variable:** `Delinquent_Account`

- `0` – Non-delinquent
- `1` – Delinquent

The dataset contains an imbalanced target distribution, with approximately 84% non-delinquent and 16% delinquent customers.

## Project Workflow

### 1. Data Understanding and Cleaning
- Examined dataset structure, feature types, and dimensions.
- Identified missing values and duplicate records.
- Checked data consistency and feature redundancy.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)
- Studied customer income and credit profiles.
- Analyzed monthly payment behavior.
- Compared financial characteristics across delinquency groups.
- Explored relationships between potential risk indicators and the target variable.
- Used statistical summaries and visualizations to understand data patterns.

### 3. Data Preprocessing
- Handled missing numerical values using median imputation.
- Handled categorical missing values using most-frequent imputation.
- Applied feature scaling to numerical variables.
- Encoded categorical payment-history features.
- Excluded customer identifiers and redundant derived features.
- Split the dataset into stratified training and testing sets.

### 4. Machine Learning

The project explores classification approaches for predicting customer delinquency.

Models considered for development and comparison:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Multi-Layer Perceptron (Neural Network)

### 5. Model Evaluation

Model performance is assessed using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Special attention is given to recall and F1-score because identifying delinquent customers is important in credit risk assessment.

## Technology Stack

- **Programming Language:** Python
- **Environment:** Google Colab / Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn

## Key Learning Outcomes

- Practical experience in exploratory data analysis.
- Understanding of customer credit risk indicators.
- Data preprocessing and feature engineering.
- Development of classification pipelines.
- Handling imbalanced datasets.
- Model evaluation and performance comparison.
- Applying machine learning to a financial analytics use case.

## Project Status

**In Progress – Model Development and Evaluation**

Model comparison, performance analysis, and final findings will be updated as the experimentation progresses.

## Disclaimer

This project uses a simulated dataset created for educational and analytical purposes. Predictions from this project are not intended to be used as the sole basis for real-world lending or credit decisions.

---

**Developed as part of the Tata GenAI-Powered Data Analytics Job Simulation.**
