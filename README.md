# Telco Customer Churn Analysis

## 1. Business Scenario
As a Junior Data Analyst for a telecommunications company experiencing an increase in subscription cancellations, my objective is to analyze customer data to understand why customers are leaving and how to retain them. The goal of this project is to identify patterns associated with cancellations and recommend data-driven strategies to improve customer retention.

## 2. Main Business Question
> **Why are customers leaving the business, which customers are most likely to churn, and what retention strategies should the company prioritise?**

*Why this matters:* Acquiring new customers is significantly more costly than retaining existing ones, and high churn directly impacts recurring revenue.

## 3. Dataset
* **Source:** [IBM Telco Customer Churn Dataset](https://kaggle.com)
* **Contents:** Customer demographics, subscribed services, contract types, account charges, and churn status.

## 4. Key Questions & Analytical Scope

| Business Question | Focus Area |
| :--- | :--- |
| What percentage of customers leave? | Churn Rate |
| Which contracts have the highest churn? | Contract Analysis |
| Are expensive subscriptions associated with churn? | Monthly Charges |
| How long do customers stay? | Customer Tenure |
| Which services are associated with retention? | Service Analysis |
| Which customer groups have higher churn? | Customer Segmentation |
| What factors are associated with cancellations? | Churn Drivers |

## 5. Tools & Technologies
* **Python & Pandas:** Data cleaning, manipulation, and exploratory data analysis (EDA).
* **SQL:** Querying and investigating customer behavior patterns.
* **Matplotlib & Seaborn:** Static data visualization and statistical plotting.
* **Power BI:** Interactive executive dashboard for stakeholder reporting.
* **Scikit-learn:** Predictive modeling for churn risk estimation.

## 6. Analysis Roadmap

### A. Customer Retention Metrics
* Calculate total customers, total customers lost, and total customers retained.
* Determine the overall churn rate.
* Compute the average customer tenure.

### B. Contract Analysis
* Compare churn frequency between month-to-month contracts and long-term (one-year/two-year) contracts.

### C. Revenue Analysis
* Calculate the average monthly charges of churned customers vs. retained customers.
* Quantify the total recurring revenue lost due to churn.
* Identify customer segments with higher monthly charges and evaluate whether pricing patterns drive cancellations.

### D. Customer Behavior
* Analyze the relationship between customer tenure and cancellation timelines.
* Investigate churn rates across different internet service types (DSL, Fiber optic, None).
* Evaluate the impact of payment methods (e.g., electronic check vs. automatic payments) on churn.
* Assess how add-on services (e.g., tech support, online security) influence customer retention.

### E. Predictive Analysis
* Build and evaluate machine learning classification models to estimate individual customer churn risk using:
  * Logistic Regression
  * Decision Tree
  * Random Forest

---

## 📁 Project Structure 


## 🚀 Key Findings & Recommendations 

