# 📊 Customer Churn Analysis

## 🔍 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on a telecom customer dataset to understand the key drivers of customer churn.  
By analyzing demographics, services used, contract types, and payment methods, we uncover patterns that explain why customers leave and provide **data-driven recommendations** to reduce churn.

---

## 📂 Dataset
- **File:** `Customer Churn.csv`  
- **Rows:** 7043  
- **Columns:** 21 (demographic, account, service, and churn-related features)  
- **Target Variable:** `Churn` (Yes / No)  

---

## ⚙️ Project Workflow
1. **Importing Libraries** – NumPy, Pandas, Matplotlib, Seaborn  
2. **Data Loading & Inspection** – Reading dataset, checking types, missing values  
3. **Data Cleaning** – Fixing `TotalCharges` type mismatch, converting `SeniorCitizen`  
4. **Exploratory Data Analysis (EDA):**
   - **Univariate Analysis** – Churn distribution, tenure, charges  
   - **Bivariate Analysis** – Churn by gender, senior citizens, contract type, payment method  
   - **Multivariate Analysis** – Services (Tech Support, Online Security, Internet type)  
5. **Insights & Findings** – Identifying churn drivers  
6. **Strategic Recommendations** – Reducing churn through actionable steps  

---

## 📊 Key Insights
- **Churn Rate:** ~26.5% (imbalanced dataset)  
- **Contract Type:** Month-to-month contracts have the highest churn risk  
- **Tenure:** Customers in the 12–48 month range churn the most  
- **Services:** Lack of Tech Support and Online Security strongly correlates with churn  
- **Payment Method:** Customers using Electronic check churn more  
- **Demographics:** Senior Citizens churn more, gender shows no major impact  

---

## 🚀 Recommendations
- **Promote Long-Term Contracts** – Offer loyalty discounts for 1–2 year commitments  
- **Improve Service Packages** – Bundle Tech Support & Online Security by default  
- **Address Payment Issues** – Investigate churn among Electronic check users  
- **Targeted Retention** – Focus on mid-tenure customers and senior citizens with personalized offers  

---

## 🛠️ Technologies Used
- **Python** – Data Cleaning & EDA  
- **Pandas** – Data manipulation  
- **NumPy** – Numerical operations  
- **Matplotlib & Seaborn** – Visualization  

---

## 📌 Conclusion
This analysis provides **actionable insights into customer retention strategies**.  
By implementing the recommended interventions, the company can effectively lower churn, improve customer satisfaction, and increase long-term profitability.

✨ Feel free to fork, contribute, or share suggestions to improve the analysis!  

---

## 📬 Contact
Want to collaborate or connect?  

- 🔗 [LinkedIn](https://www.linkedin.com/in/roniseikh)  
- 🐙 [GitHub](https://github.com/Roni-Seikh)  

---

> Data Cleaning & Analysis with ❤️ by **Roni Seikh**
