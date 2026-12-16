# Telecom Customer Churn — Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project analyzes a telecom dataset of **7,043 customers** across **21 features** to uncover the key drivers behind customer churn and provide actionable retention strategies.

## 🎯 Objectives
* **Data Cleaning:** Fix data types, missing values, and duplicates.
* **Churn Analysis:** Identify churn patterns across demographics, tenure, internet services, and billing methods.
* **Recommendations:** Suggest practical steps to improve customer retention.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`
* **Tool:** Jupyter Notebook

## 📂 Dataset Summary
* **Size:** 7,043 rows × 21 columns (`Customer Churn.csv`)
* **Demographics:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
* **Account & Billing:** `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
* **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `TechSupport`, `StreamingTV`, etc.
* **Target:** `Churn` (`Yes` / `No`)

## 🧹 Data Cleaning Steps
1. **Type Conversion:** Converted `TotalCharges` from `object` to `float64`.
2. **Missing Values:** Imputed **11 missing values** in `TotalCharges` with `0.0` (for new customers with `tenure = 0`).
3. **Duplicates:** Verified 0 duplicate rows and 0 duplicate `customerID` values.
4. **Label Mapping:** Converted `SeniorCitizen` values (`0`/`1`) to `No`/`Yes` for clarity.

## 📊 Key Insights

### 1. Overall & Demographics
* **Overall Churn:** **26.5%** (1,869 customers) churned, while **73.5%** (5,174) stayed.
* **Gender:** No significant impact (**26.9%** Female vs. **26.2%** Male).
* **Senior Citizens:** High churn rate of **~41.7%** compared to **~23.6%** for non-seniors.

### 2. Tenure & Contracts
* **Early Churn:** Churn peaks sharply in the **first 1–5 months** (especially Month 1). Long-term users (**70–72 months**) rarely churn.
* **Contracts:** **Month-to-month** users churn the most; **1-year** and **2-year** contracts show strong retention.

### 3. Internet Service (Fiber Optic vs. DSL)
* **Fiber Optic:** High churn rate of **~41.9%**, compared to **~19.0%** for DSL and **~7.4%** for no internet.
* **Price Factor:** Higher monthly charges make Fiber Optic users more likely to leave if service expectations aren't met.

### 4. Billing & Payment Methods
* **Paperless Billing:** Churn is nearly double (**~33.6%**) compared to paper bills (**~16.3%**).
* **Payment Method:** **Electronic Check** users have the highest churn (**~45.3%**), while auto-pay methods (**Bank Transfer** at **~16.7%**, **Credit Card** at **~15.2%**) show much lower attrition.

## 💡 Business Recommendations
1. **Improve Early Onboarding:** Offer welcome calls and setup support during the **first 90 days** to reduce Month 1–3 drop-offs.
2. **Bundle Fiber Optic Add-ons:** Include discounted `TechSupport` or `OnlineSecurity` with Fiber Optic plans to justify the higher cost.
3. **Promote Auto-Pay:** Offer small bill credits to shift **Electronic Check** users toward automatic Credit Card or Bank Transfer payments.
4. **Senior Support Plans:** Provide simplified billing and dedicated support for senior citizens.
5. **Encourage Longer Contracts:** Use promotional discounts to move month-to-month customers onto 1- or 2-year plans.

## 🚀 Future Scope
* Perform statistical testing (Chi-Square, ANOVA) to validate key churn drivers.
* Build predictive ML models (Logistic Regression, Random Forest, XGBoost) to flag high-risk customers.
