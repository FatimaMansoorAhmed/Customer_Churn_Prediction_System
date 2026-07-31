# 🔄 Customer Churn Prediction (Random Forest)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An end-to-end Machine Learning pipeline using a **Random Forest Classifier** to predict customer churn. By identifying high-risk customers before they cancel their subscriptions, businesses can deploy targeted retention strategies, reduce customer acquisition costs, and maximize Customer Lifetime Value (CLV).

---

## 📌 Project Overview

Customer turnover (churn) is a critical metric for subscription-based businesses. Acquiring new customers is often significantly more expensive than retaining existing ones. 

This project analyzes customer demographic, behavioral, and transactional data to train a **Random Forest Classifier** that identifies whether a customer will churn (`1`) or stay (`0`).

### Key Business Goals
* **Early Detection:** Identify at-risk customers early using ensemble decision-making.
* **Feature Importance:** Discover which key factors (e.g., tenure, monthly charges, contract type) drive churn the most.
* **Targeted Retention:** Enable marketing and support teams to offer proactive promotions to high-risk customers.

---

## 🛠️ Tech Stack

* **Language:** Python
* **Data Processing:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (RandomForestClassifier, StandardScaler, OneHotEncoder)
* **Visualization:** `matplotlib`, `seaborn`
* **Model Evaluation:** `Confusion Matrix`, `ROC-AUC Curve`, `Classification Report`

---

## 🌲 Why Random Forest?

Random Forest was chosen as the primary model for this task due to several advantages:
1. **Handles Non-Linear Relationships:** Captures complex interactions between customer tenure, pricing, and service usage.
2. **Robust Against Overfitting:** By combining multiple decision trees (ensemble learning), it generalizes well to unseen customer data.
3. **Feature Importance Insights:** Provides explicit rankings of which attributes contribute most to customer churn.

---

