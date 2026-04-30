# 📉 Customer Churn Analysis — Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis project on Telecom Customer Churn data using Python. The goal is to identify key factors that influence customer churn and derive actionable business insights.

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `_TCA__1_.ipynb` | Jupyter Notebook with full EDA |
| `Customer_Churn.csv` | Dataset used for analysis |

---

## 🛠️ Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning & manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical plots |

---

## 🔍 EDA Workflow

### 1. Data Loading & Inspection
- Loaded `Customer_Churn.csv` using pandas
- Inspected data types, shape, and summary statistics (`df.info()`, `df.describe()`)

### 2. Data Cleaning
- Replaced blank spaces in `TotalCharges` with `0` and converted to `float`
- Checked for null values and duplicates
- Converted `SeniorCitizen` from binary (0/1) to readable labels (`Yes`/`No`)

### 3. Univariate & Bivariate Analysis

| Analysis | Visual Used |
|----------|------------|
| Overall churn distribution | Count plot + Pie chart |
| Churn by Gender | Count plot with hue |
| Churn by Senior Citizen | Stacked bar chart with % labels |
| Churn by Tenure | Histogram |
| Churn by Contract Type | Count plot |
| Churn by Services (9 features) | 3×3 subplot grid |
| Churn by Payment Method | Count plot |

---

## 📊 Key Insights

- **26.54%** of customers have churned
- **Senior citizens** churn at a significantly higher rate compared to non-seniors
- Customers with **Month-to-Month contracts** are far more likely to churn than those on 1- or 2-year contracts
- Customers who have been with the company for **only 1–2 months** churn the most; long-tenure customers tend to stay
- Customers **without value-added services** (Online Security, Tech Support, Device Protection, Online Backup) show a higher churn rate
- **Fiber optic** users churn more compared to DSL users
- Customers paying via **electronic check** are more likely to churn

---

## 📌 Dataset Features

| Feature | Description |
|---------|-------------|
| `customerID` | Unique customer identifier |
| `gender` | Male / Female |
| `SeniorCitizen` | Whether the customer is a senior citizen |
| `tenure` | Number of months with the company |
| `Contract` | Month-to-month / One year / Two year |
| `PaymentMethod` | Payment method used |
| `InternetService` | DSL / Fiber optic / No |
| `OnlineSecurity`, `TechSupport`, etc. | Value-added services subscribed |
| `MonthlyCharges` | Monthly billing amount |
| `TotalCharges` | Total amount charged |
| `Churn` | Target variable — Yes / No |

---

## 📄 License

This project is for educational and portfolio purposes.
