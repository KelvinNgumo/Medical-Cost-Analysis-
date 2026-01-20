# 🏥 Medical Cost Analysis: HealthSure Insurance

## 📋 Project Overview
**HealthSure** aims to optimize its insurance pricing strategy and risk management. This project utilizes statistical hypothesis testing and multiple linear regression to analyze a dataset of past customer medical costs.

**Objectives:**
* **Price premiums** accurately based on risk factors.
* **Identify high-risk segments** for targeted health interventions.
* **Design competitive policies** that are statistically grounded.

---

## 📊 The Data
The dataset contains demographics and lifestyle habits of past customers.

| Feature | Description |
| :--- | :--- |
| **`age`** | Age of the customer |
| **`sex`** | Gender of the customer |
| **`bmi`** | Body Mass Index (Indicator of obesity) |
| **`children`** | Number of children covered under the plan |
| **`smoker`** | Smoking status (Yes/No) |
| **`region`** | Residential area (NE, NW, SE, SW) |
| **`charges`** | Medical insurance costs billed (Target Variable) |

---

## 🔎 Key Analysis Questions
We will answer five critical business questions using the following statistical methods:

### 1. The Impact of Smoking
> **Question:** Do smokers incur significantly higher medical charges than non-smokers?
* **Method:** Two-sample T-test (or Mann-Whitney U if non-normal).

### 2. Regional Disparities
> **Question:** Is there a significant difference in average medical charges across different regions?
* **Method:** One-way ANOVA test.

### 3. BMI & Cost Correlation
> **Question:** Is there a statistically significant relationship between BMI and medical charges?
* **Method:** Pearson Correlation Coefficient & Scatter Plots.

### 4. Predictive Modeling
> **Question:** Can we predict medical charges using age, BMI, children, and smoking status?
* **Method:** Multiple Linear Regression Model ($R^2$, RMSE).

### 5. Multivariate Regional Analysis
> **Question:** How does region affect medical charges after controlling for age, BMI, smoking, and children?
* **Method:** Multivariate Regression (Coefficient interpretation).

---

## 🛠️ Technologies
* **Python** (Pandas, NumPy)
* **Visualization:** Matplotlib, Seaborn
* **Statistics:** SciPy, Statsmodels
* **Machine Learning:** Scikit-Learn

---
