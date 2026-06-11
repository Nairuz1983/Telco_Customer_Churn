# 📉 Telco Customer Churn Prediction

### Predicting Customer Churn and Translating Data into Retention Strategy

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Model](https://img.shields.io/badge/Final%20Model-Logistic%20Regression-green)
![SMOTE](https://img.shields.io/badge/Class%20Imbalance-SMOTE-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 🚀 Project Summary

Customer churn is a major business challenge for telecom companies.
When customers leave, the company loses revenue and may spend more to acquire new customers.

This project analyzes telecom customer data to understand churn patterns and build a machine learning model that helps identify customers who are more likely to leave.

The focus of this project is not only prediction, but also interpretation:

> **Why are customers leaving, and what can the business do about it?**

---

## 🎯 Business Objective

The main objective is to support customer retention by answering:

* Which customer segments are more likely to churn?
* What factors are strongly associated with churn?
* Can machine learning help detect high-risk customers?
* How can insights be translated into practical retention actions?

---

## 🧩 Dataset Overview

The dataset includes customer-level information such as:

| Category              | Examples                                        |
| --------------------- | ----------------------------------------------- |
| Demographics          | Gender, Senior Citizen, Partner, Dependents     |
| Customer Relationship | Tenure, Contract Type                           |
| Services              | Internet Service, Online Security, Tech Support |
| Billing               | Monthly Charges, Total Charges, Payment Method  |
| Target                | Churn                                           |

**Target Variable:**
`Churn` — whether the customer left the company or not.

---

## 🧠 Project Workflow

```text
1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Grouping
5. Data Preparation
6. Class Imbalance Handling
7. Model Training
8. Model Evaluation
9. Feature Selection
10. Business Recommendations
```

---

## 🔍 Key Business Insights

### 1. Short-tenure customers are more likely to churn

Customers with lower tenure showed a higher tendency to leave.
This suggests that the first months of the customer relationship are critical.

### 2. Month-to-month contracts have higher churn

Customers with monthly contracts are less committed compared to customers with one-year or two-year contracts.

### 3. Higher monthly charges are associated with churn

Customers paying higher monthly fees showed higher churn tendency, which may indicate price sensitivity or unmet expectations.

### 4. Lack of support services matters

Customers without **Tech Support** or **Online Security** were more likely to churn.

### 5. Payment behavior is important

Customers using electronic check showed higher churn compared to customers using automatic payment methods.

---

## 🤖 Modeling Approach

This project tested multiple machine learning models:

| Model               | SMOTE | Purpose                          |
| ------------------- | ----- | -------------------------------- |
| Logistic Regression | No    | Baseline interpretable model     |
| Logistic Regression | Yes   | Improve churn detection          |
| Random Forest       | No    | Non-linear benchmark             |
| Random Forest       | Yes   | Improve minority class detection |

Because churned customers were fewer than non-churned customers, **SMOTE** was applied to handle class imbalance and improve the detection of customers likely to churn.

---

## 📊 Model Evaluation Focus

In churn prediction, accuracy alone is not enough.

A model may achieve good accuracy but still miss many customers who are likely to leave.

For this reason, the project focused strongly on:

* **Recall for churn customers**
* **F1-score**
* **Confusion Matrix**
* **Precision-Recall trade-off**

The business priority was to reduce missed churn customers because failing to detect them may lead to revenue loss.

---

## ✅ Final Model

The final selected model was:

## **Logistic Regression + SMOTE + Selected Features**

This model was selected because it provided the best balance between:

* Detecting churn customers
* Interpretability
* Simplicity
* Business usefulness

---

## 🔎 Feature Selection

Feature importance was analyzed using **Logistic Regression coefficients**.

A threshold-based feature selection approach was applied to reduce unnecessary features while maintaining strong model performance.

This step helped create a model that is:

* Easier to interpret
* Less complex
* Focused on meaningful signals
* More useful for business decision-making

---

## 💼 Business Recommendations

Based on the analysis, the following actions may help reduce churn:

### 1. Strengthen early customer onboarding

Customers with short tenure are more likely to churn.
The company should provide stronger onboarding and early support during the first months.

### 2. Encourage long-term contracts

Month-to-month customers showed higher churn.
Offering discounts or loyalty benefits may encourage customers to switch to longer contracts.

### 3. Improve perceived service value

Customers paying higher monthly charges may expect better service quality.
Flexible plans or personalized offers may help reduce churn risk.

### 4. Promote Tech Support and Online Security

Customers without support and security services showed higher churn.
Bundling these services may increase customer satisfaction and retention.

### 5. Target high-risk segments

Retention campaigns should focus on customers with:

* Short tenure
* Month-to-month contracts
* High monthly charges
* No Tech Support
* No Online Security
* Electronic check payment method

---

## 📌 Project Impact

This project demonstrates how machine learning can support customer retention by moving from:

```text
Raw Data → Business Understanding → Predictive Modeling → Actionable Recommendations
```

The main value is not only predicting churn, but helping the business understand:

* Where churn risk is concentrated
* Which customers need attention
* What factors may be addressed to improve retention

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn
* Jupyter Notebook

---

## 📁 Repository Structure

```text
Telco-Customer-Churn-Prediction/
│
├── Telco_Customer_Churn.ipynb
├── README.md
├── data/
│   └── telco_customer_churn.csv
│
└── images/
    ├── churn_distribution.png
    ├── churn_by_contract.png
    ├── feature_importance.png
    └── confusion_matrix.png
```

---

## 📷 Suggested Visuals

Recommended visuals to include in this repository:

* Churn distribution
* Churn by contract type
* Tenure by churn
* Monthly charges by churn
* Feature importance
* Confusion matrix comparison

---

## 🌱 Key Learnings

This project helped me understand that a data science project is not only about training a model.

It is about:

* Asking the right business question
* Understanding the data before modeling
* Choosing evaluation metrics based on business needs
* Interpreting model results
* Turning insights into decisions

The biggest lesson:

> A good machine learning model does not only predict.
> It helps the business decide what to do next.

---

## 🔮 Future Improvements

Possible next steps:

* Tune the classification threshold based on business cost
* Add SHAP analysis for model explainability
* Build an interactive dashboard
* Deploy the model as a simple web application
* Compare additional models such as XGBoost or LightGBM

---

## 👩‍💻 Author

**Nairuz Samieh Kadalem**
Data Science & Data Analytics Learning Journey

---
