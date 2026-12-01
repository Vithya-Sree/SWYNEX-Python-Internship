# Telecom Customer Churn - Data Cleaning & Preparation

## Overview
This repository contains the data cleaning workflow and cleaned dataset for the public **Maven Analytics Telecom Customer Churn** dataset (7,043 rows, 38 columns).

## Cleaning & Data Quality Steps Applied

1. **Duplicate Records:** Checked using `df.duplicated().sum()`. No duplicate records were found (0 duplicates).
2. **Missing Value Treatment:**
   - **Categorical Offer:** Filled 3,877 missing values in `Offer` with `'No Offer'`.
   - **Exit Feedback:** Filled 5,174 missing values in `Churn Category` and `Churn Reason` with `'No Churn'` for active customers.
   - **Phone Add-ons:** Filled 682 missing values in `Multiple Lines` with `'No Phone Service'`.
   - **Internet Add-ons:** Filled 1,526 missing values across `Internet Type`, `Online Security`, `Online Backup`, `Device Protection Plan`, `Premium Tech Support`, `Streaming TV`, `Streaming Movies`, `Streaming Music`, and `Unlimited Data` with `'No Internet Service'`.
   - **Numerical Charges:** Filled missing values in `Avg Monthly Long Distance Charges` and `Avg Monthly GB Download` with `0`.
3. **Data Quality Verification:** Verified using `df_clean.isnull().sum().sum()`, confirming zero missing values remain across all 38 columns.
