# Customer Churn Prediction

## Problem Statement
Customer churn is one of the most critical challenges faced by subscription-based businesses. Retaining existing customers is often more cost-effective than acquiring new ones, making churn prediction an essential business tool.  

This project analyzes customer churn for a California telecommunications provider using a rich, real-world dataset of 7,043 customers. It leverages statistical analysis, data visualization, and machine learning techniques to identify drivers of attrition and predict future churn, helping companies proactively retain valuable customers.

## Key Objectives:  
- Understand churn patterns across demographics, payments, and service usage
- Build robust predictive models to classify churn risk
- Deliver business recommendations for retention and targeting
---

## Data Insights

- Dataset contains detailed records: age, marital status, dependents, zip code, tenure, referrals, service details, offers, contract type, payment method, charges, and more.
- Exploratory analysis reveals key factors in retention: tenure, referrals, engagement, charge levels, and offer uptake.
- Most customers are low spenders, but a loyal segment drives revenue; popular offers and engagement features are mapped to retention outcomes.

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

## Business Impact

- Model helps segment customers by churn risk, guiding targeted loyalty campaigns and early intervention strategies.
- Feature importance analysis highlights actionable drivers behind churn, empowering teams to craft data-driven policies.

---

## Insights & Recommendations
**Customer Retention Strategies**:  
- **Target New Customers Early**: Focus retention efforts on customers with short tenure, as they have the highest churn risk and lower engagement.  
- **Promote Referral Programs**: Customers with more referrals are less likely to churn. Incentivize referrals to build a more loyal customer base.  
- **Personalize for High-Value Customers**: A minority of customers generate majority revenue. Use predictive analytics and personalized offers to retain them. 

**Offer Optimization**
- **Expand Popular Offers (B, E)**: Offers B and E have the highest adoption. Analyze their features, improve them further, and promote similar offers more widely.
- **Review Underused Offers**: Consider revising or discontinuing underperforming offers like C to optimize resources.

**Demographic-Focused Tactics**
- **Special Engagement for Older Customers**: Older customers tend to churn more. Tailor support, communication, and loyalty perks to address their preferences and needs.
- **Marital Status Drives Retention**: Married customers have higher retention rates. Develop campaigns and incentives targeted toward this segment.

**Data-Driven Actions**
- **Use Churn Prediction Model for Proactive Outreach**: Apply the XGBoost model to identify high-risk customers and address their concerns before they leave.
- **Monitor Key Drivers**: Track tenure, referrals, charges, dependent counts, and engagement features regularly—they are strong churn predictors.

**Business Process Improvements**
- **Feedback Collection**: Regularly gather feedback from churned customers, with structured surveys on dissatisfaction and competition.
- **Continuous Model Updates**: Retrain the prediction model as new data comes in to keep insights and targeted interventions current.

These recommendations are grounded in statistical analysis, machine learning predictions, and behavioral segmentation of your customers.
By reducing churn, businesses can **retain more customers, increase lifetime value, and reduce acquisition costs**.

---

## Tech Stack
- **Python**  
- **Pandas, NumPy** (data manipulation)  
- **Matplotlib, Seaborn** (visualization)  
- **Scikit-learn** (ML models)  
- **XGBoost** (boosting algorithm for better accuracy)  

---

**This project reflects a comprehensive workflow for solving business-critical customer churn problems, with technical rigor and clear practical outcomes—perfect for demonstrating machine learning, analytics, and business solution skills to employers.**

---

