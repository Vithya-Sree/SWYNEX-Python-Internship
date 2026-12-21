# 📊 Telecom Customer Churn - Cleaning & Feature Engineering

## 📑 Project Overview
- **Datasets:** Maven Analytics Telecom Churn (7,043 rows) & Census Population (1,671 rows).
- **Task:** Identify missing values, duplicates, and incorrect types, clean the data, merge secondary data, and engineer business features.

---

## 🧹 Data Cleaning Summary

- **Duplicate Audit:** `0` duplicate rows found.
- **Missing Values:**
  - `Offer` $\rightarrow$ `'No Offer'` (3,877 rows)
  - `Churn Category` & `Churn Reason` $\rightarrow$ `'No Churn'` (5,174 active rows)
  - `Multiple Lines` $\rightarrow$ `'No Phone Service'` (682 rows)
  - `Internet Type` & 7 Add-ons $\rightarrow$ `'No Internet Service'` (1,526 rows)
  - Numerical Charges (`Long Distance`, `GB Download`) $\rightarrow$ `0`
- **Data Type Fixes:** Converted `Zip Code` to string (`str`) in both files for proper merging.
- **Data Merging:** Left-merged census population on `Zip Code` with city median fallback.

---

## ⚙️ Engineered Features

- **`Total_Subscribed_Addons`** (0–7 count) $\rightarrow$ **Service Stickiness**
- **`Surprise_Fee_Ratio`** (Extra Fees ÷ Total Revenue) $\rightarrow$ **Bill Shock Index**
- **`Household_Anchor_Score`** (Married + Dependents + Referrals) $\rightarrow$ **Family Ties**
- **`Tenure_Cohort`** (0–6m, 6–12m, 1–2y, 2–4y, 4y+) $\rightarrow$ **Lifecycle Risk**
- **`Area_Density_Type`** (Urban vs. Rural) $\rightarrow$ **Market Competition**

---

## Exploratory Data Analysis (EDA)

- **Early tenure risk:** Churn is highest in `0–6 Months` (**77.17%**) and falls to **9.51%** at `4+ Years`.
- **Service bundling:** Higher `Total_Subscribed_Addons` aligns with lower churn than single-service plans.
- **Household & area density:** Higher `Household_Anchor_Score` generally lowers churn (with a non-linear spike at score `2` flagged for follow-up); `High Density (Urban)` cohorts show higher churn pressure than `Low Density (Rural)`.
- **Root causes:** `Churn Category` and top 10 `Churn Reason` breakdowns separate competitive losses from service/billing issues.

---

## 🛠️ Tools Used
- **Language & Libraries:** Python 3.x, Pandas, NumPy
- **Environment:** Google Colab, GitHub
