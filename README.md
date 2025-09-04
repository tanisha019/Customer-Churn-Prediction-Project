# Customer Churn Prediction

## Problem Statement
Customer churn is one of the most critical challenges faced by subscription-based businesses. Retaining existing customers is often more cost-effective than acquiring new ones, making churn prediction an essential business tool.  

This project leverages data from **7,043 customers** of a telecommunications company in California (Q2 2022).  
Each record contains information on customer demographics, location, tenure, subscribed services, and their status in that quarter (🔻 *churned*, ✅ *stayed*, or ➕ *joined*).  

To complement this, a **Zip Code Population** dataset provides additional context on the estimated populations for California zip codes present in the churn dataset.

Our goal:  
**Predict whether a customer will churn, stay, or join the company based on their profile and service usage.**

---

## Dataset
- **Customer Churn Table**: 7,043 rows, each representing one customer.  
- **Zip Code Population Table**: Population estimates for California zip codes linked to customers.  

Key features include:  
- Demographics (gender, senior citizen, partner, dependents)  
- Services (phone, internet, online security, TV, etc.)  
- Contract details (tenure, payment method, monthly charges, total charges)  
- Outcome label: *Churned / Stayed / Joined*  

---

## Approach
We performed **data preprocessing, exploratory data analysis (EDA), feature engineering, and model building** to understand patterns behind churn and improve predictive performance.  

Models applied:  
| Model                 | Accuracy   |
|------------------------|-----------|
| Random Forest          | 78.11%    |
| Logistic Regression    | 78.28%    |
| Naive Bayes Gaussian   | 36.77%    |
| Decision Tree          | 77.29%    |
| XGBoost Classifier     | **80.86%** |

---

## Insights & Business Value
Predicting churn before it happens allows telecom companies to **act proactively**, such as:  
- Reaching out to high-risk customers with personalized offers.  
- Customer success teams addressing dissatisfaction or unmet needs.  
- Measuring churn rate as a key metric for **service quality** and **customer satisfaction**.  

By reducing churn, businesses can **retain more customers, increase lifetime value, and reduce acquisition costs**.

---

## Tech Stack
- **Python**  
- **Pandas, NumPy** (data manipulation)  
- **Matplotlib, Seaborn** (visualization)  
- **Scikit-learn** (ML models)  
- **XGBoost** (boosting algorithm for better accuracy)  

---

## Future Improvements
- Hyperparameter tuning for model optimization  
- SMOTE or class balancing to handle data imbalance  
- Deep Learning models (ANN, LSTM) for improved prediction  
- Deploy model via Flask/Django or Streamlit for business use  

---

 

---
⭐ If you found this project helpful, consider giving it a star!
