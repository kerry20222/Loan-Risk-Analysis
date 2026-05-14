# 🏦 Banking and Loan Risk Dashboard

## 📖 Project Overview

This project is an interactive **Banking and Loan Risk Analytics Dashboard** built using **Microsoft Power BI**. The dashboard provides a comprehensive analysis of loan portfolios, helping financial institutions monitor credit risk, assess borrower financial health, and identify geographic lending patterns. It transforms raw lending data into actionable insights to improve risk management and decision-making.

---

## ❓ Problem Statement

For financial institutions, managing a diverse loan portfolio involves identifying high-risk borrowers and understanding the factors that lead to loan defaults. Manually tracking these variables across thousands of applications is inefficient.

This dashboard aims to solve that problem by visualizing key risk indicators, allowing stakeholders to:

- 📉 Monitor loan status and default rates.
- 💳 Evaluate the relationship between credit grades and interest rates.
- 💰 Assess borrower Debt-to-Income (DTI) ratios and annual income levels.
- 🌍 Identify geographic regions with higher concentrations of risky loans.
- 📊 Analyze the impact of employment length and home ownership on repayment.

---

## 📌 Key Metrics

The dashboard tracks several critical performance and risk indicators:

- 💵 **Total Loan Amount** – The aggregate value of all funded loans.
- 📉 **Average Interest Rate** – The mean rate across different loan grades.
- 🤝 **Loan Status Distribution** – Breakdown of *Fully Paid* vs. *Charged Off* loans.
- 📈 **Average DTI** – Assessing the average debt burden of the borrower pool.

---

## ✨ Dashboard Features

### 🧮 Executive Summary KPI Cards
Displays high-level totals including total loan volume, average installments, and overall portfolio health.

### 📉 Credit Risk Analysis
Visualizes the distribution of loan grades (A–G) and sub-grades to identify where the highest risk resides.

### 🏠 Borrower Financial Health
Analyzes how home ownership (*Rent, Mortgage, Own*) and annual income correlate with loan performance.

### 🗺️ Geographic Risk Map
A map-based visualization showing loan distribution and risk levels across different states or regions.

### 📅 Loan Term & Purpose Trends
Segments loans by their term (*36 vs. 60 months*) and the primary reason for the loan (*debt consolidation, credit card, home improvement,* etc.).

### 🎛️ Interactive Filters
Users can drill down into the data by:

- 📊 Grade / Sub-grade
- 🏠 Home Ownership Status
- 📅 Issue Year/Month
- 📍 Region/State

---

## 💡 Key Insights

- **Grade Impact:** Lower credit grades (*E, F, G*) show significantly higher interest rates and a higher propensity for *Charged Off* status.
- **DTI Correlation:** Borrowers with a high Debt-to-Income ratio represent a primary risk factor for payment installments.
- **Stability Factors:** Borrowers with *Mortgage* status and longer employment history (*10+ years*) generally show more stable repayment patterns.
- **Purpose Trends:** Debt consolidation is the most frequent reason for loan applications, often carrying different risk profiles than luxury-based loans.

---

## ⚠️ Limitations

- **Data Completeness:** Some fields, such as *Employment Title*, may contain missing or inconsistent entries.
- **Static Snapshot:** The analysis is based on historical Lending Club data and may not reflect real-time economic shifts.
- **Categorical Overlap:** Borrowers may fall into multiple risk categories, requiring careful interpretation of overlapping filters.

---

## 🛠️ Tools Used

- 📊 **Power BI** – For data visualization and dashboard design.
- 🔄 **Power Query** – For data cleaning, handling null values, and ETL processes.
- 🧠 **DAX (Data Analysis Expressions)** – For creating calculated columns and complex measures.

---

## 🖼️ Dashboard Preview

### Executive Overview
![Dashboard Screenshot](https://github.com/kerry20222/Loan-Risk-Analysis/blob/main/Images/Executive%20Overview.png)

### Borrower Financial Health
![Dashboard Screenshot](https://github.com/kerry20222/Loan-Risk-Analysis/blob/main/Images/Borrower%20Financial%20Health.png)

### Credit Risk
![Dashboard Screenshot](https://github.com/kerry20222/Loan-Risk-Analysis/blob/main/Images/Credit%20Risk.png)

### Geographic Risk
![Dashboard Screenshot](https://github.com/kerry20222/Loan-Risk-Analysis/blob/main/Images/Geographic%20Risk.png)

---

## 👤 Author

**Mulanga Precious**
