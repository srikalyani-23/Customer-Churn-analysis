# Customer Churn & Retention Intelligence

An end-to-end data analytics and machine learning project that predicts customer churn, identifies customers at risk of leaving, and estimates the potential financial impact of customer attrition to support data-driven retention strategies.

## Project Overview

Customer churn directly impacts business revenue, customer lifetime value, and long-term growth.

This project uses historical customer data and machine learning to:
- Analyze customer behaviour and churn patterns.
- Predict the probability of customer churn.
- Identify high-risk customers.
- Estimate revenue at risk.
- Calculate the expected financial benefit of retention activities.
- Prioritize customers based on their potential business value.
- Explain model predictions using SHAP.

## Business Problem

Businesses often identify customer churn only after a customer has already left.

The objective of this project is to move from reactive customer management to proactive retention by identifying customers who are more likely to churn and estimating which retention opportunities may offer the greatest financial benefit.

## Dataset Overview

- **Dataset:** Customer Churn Business Dataset
- **Records:** 10,000
- **Features:** 32 columns
- **Target variable:** `churn`
- **Churned customers:** 1,021
- **Retained customers:** 8,979
- **Churn rate:** 10.21%

### Key Data Categories

| Category | Example Features |
|---|---|
| Customer Demographics | Age, Gender, Country, City |
| Subscription Details | Monthly Fee, Contract Type, Tenure |
| Customer Engagement | Monthly Logins, Weekly Active Days, Last Login |
| Customer Support | Support Tickets, CSAT, NPS |
| Payment Behaviour | Payment Failures |

## Technology Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Model Explainability:** SHAP
- **Environment:** Google Colab

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Checked missing values and duplicate records.
- Separated numerical and categorical features.
- Applied median imputation to numerical features.
- Applied most-frequent imputation to categorical features.
- Used StandardScaler for numerical preprocessing.
- Applied OneHotEncoder to categorical variables.
- Removed `customer_id` from model features.

Used `ColumnTransformer` and Scikit-learn pipelines to organize preprocessing and model training.

### 2. Exploratory Data Analysis (EDA)

Analyzed customer demographics, subscription patterns, engagement behaviour, payment failures, and churn distribution to understand factors associated with customer attrition.

### 3. Machine Learning Model

Implemented a **Random Forest Classifier** for customer churn prediction.

Key configuration:

| Parameter | Value |
|---|---|
| n_estimators | 300 |
| max_depth | None |
| min_samples_split | 5 |
| min_samples_leaf | 2 |
| class_weight | balanced |
| random_state | 42 |

Used Stratified K-Fold cross-validation to maintain class distribution across folds and generate out-of-fold churn probabilities.

### 4. Model Evaluation

The model achieved an approximately **0.81 ROC-AUC score** in the previously evaluated model results.

Evaluation concepts considered:
- ROC-AUC
- Precision
- Recall
- F1-score
- Confusion Matrix

### 5. SHAP Model Explainability

Implemented SHAP (SHapley Additive exPlanations) to understand how individual features contribute to model predictions.

Implementation includes:
- Extracting processed feature names.
- Preparing processed training and testing datasets.
- Creating a SHAP explainer using the trained Random Forest model.
- Calculating SHAP values on the test dataset.
- Generating a global SHAP summary plot.

The summary plot helps identify the features that influence churn predictions and understand the direction of their impact.

### 6. Business Analytics and Financial Impact

Converted model predictions into actionable business metrics.

**Churn Probability**

The predicted probability that a customer will churn.

**High-Risk Customer Identification**

Used a business-defined threshold of 0.15 to flag customers with predicted churn probability greater than or equal to 15%.

**Future Value Proxy**

`Monthly Fee × 12`

Estimates revenue over an assumed 12-month period.

**Revenue at Risk**

`Churn Probability × Future Value`

Estimates the probability-weighted revenue exposure associated with customer churn.

**Expected Revenue Saved**

`Revenue at Risk × 30%`

Uses an assumed 30% retention success rate.

**Retention Cost**

`Monthly Fee × 20%`

Uses an assumed retention cost equal to 20% of the monthly fee.

**Expected Net Benefit**

`Expected Revenue Saved − Retention Cost`

Estimates the potential net benefit of attempting to retain a customer.

### 7. Customer Retention Prioritization

Customers are categorized using rule-based expected net benefit thresholds:

| Priority | Expected Net Benefit |
|---|---|
| Critical | >= 100 |
| High | >= 40 and < 100 |
| Low | < 40 |

This helps businesses prioritize retention efforts based on estimated financial benefit rather than churn probability alone.

## Key Business Outcomes

The project produces a customer-level dataset containing:
- Predicted churn probability.
- High-risk customer flag.
- Revenue at risk.
- Expected revenue saved.
- Estimated retention cost.
- Expected net benefit.
- Retention priority category.

The final output is a dashboard-ready CSV file:

`churn_dashboard_data_FINAL_10K.csv`

It is sorted by expected net benefit in descending order and can be used for further business reporting and dashboard development.

## Project Structure

```text
Customer-Churn-Retention-Intelligence/
│
├── customer_churn_business_dataset.csv
├── churn_dashboard_data_FINAL_10K.csv
├── Customer_Churn_Analysis.ipynb
├── README.md
└── requirements.txt
```

*Update the notebook and file names above to match your actual GitHub repository.*

## Installation and Setup

Clone the repository:

```bash
git clone <your-repository-url>
cd Customer-Churn-Retention-Intelligence
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook in Jupyter Notebook or Google Colab.

## Business Value

This project demonstrates how machine learning and business analytics can work together to:

- Identify customers who may be at risk of leaving.
- Understand factors influencing churn predictions.
- Estimate potential revenue exposure.
- Prioritize retention opportunities.
- Support data-driven customer retention decisions.

## Limitations and Assumptions

- Retention success rate of 30% is an assumed business input.
- Retention cost is assumed to be 20% of monthly fees.
- Future value uses a simplified 12-month revenue proxy, not a complete Customer Lifetime Value calculation.
- The 15% churn probability threshold is business-defined.
- Priority categories are based on predefined business rules.
- Financial estimates are directional and have not been validated through actual retention campaign outcomes.

## Future Enhancements

- Develop an interactive Power BI dashboard.
- Add individual customer-level SHAP explanations.
- Validate probability calibration.
- Optimize business thresholds using retention campaign outcomes.
- Incorporate actual retention costs and success rates.
- Explore additional models such as XGBoost.

## Author

**Kalyani Srivastava**

B.Tech – Information Technology

[LinkedIn](https://www.linkedin.com/in/kalyani-srivastava/) | [GitHub](https://github.com/srikalyani-23)

---

*Built to demonstrate the application of data analytics, machine learning, explainable AI, and business decision-making in customer retention.*
