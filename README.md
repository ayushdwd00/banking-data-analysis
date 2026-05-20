# 🏦 Banking Data Analysis Report

![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualisation-4C72B0)
![YData](https://img.shields.io/badge/YData-Profiling%20Report-purple)

An end-to-end Python project that performs **exploratory data analysis (EDA)** on a simulated banking customer dataset, covering data cleaning, outlier handling, feature engineering, and visual exploration — with an automated **HTML profiling report** generated via YData Profiling.

---

## 📊 Overview

This project simulates a real-world banking dataset of 500 customers and walks through the full analytics pipeline:

- Data generation & structure inspection
- Missing value detection & imputation
- Duplicate removal & type casting
- Outlier handling using the IQR method
- Feature engineering (Loan-to-Balance Ratio)
- Visual exploration with Matplotlib & Seaborn
- Automated profiling report export using YData Profiling

---

## 📄 Key Metrics

| Metric | Value |
|--------|-------|
| Total Customers | 500 |
| Features | 14 |
| Branches | 5 (Mumbai, Delhi, Pune, Nagpur, Bangalore) |
| Account Types | Savings, Current, Salary |
| Credit Score Range | 300 – 900 |
| Balance Range | ₹10,000 – ₹10,00,000 |

---

## 📈 Charts Included

| Chart | Type | Description |
|-------|------|-------------|
| Missing Value Matrix | Matrix | Visualises missing data patterns using Missingno |
| Correlation Heatmap | Heatmap | Pearson correlation across all numeric features |
| Balance Distribution | Histogram + KDE | Spread and skew of customer balances |
| Loan Amount Outliers | Box Plot | Detects outliers in loan amounts |
| Average Balance by Branch | Bar Chart | Compares average balance across branches |
| Transaction Trend | Line Chart | Avg transaction amount vs transaction count |
| Credit Score vs Loan Amount | Scatter Plot | Relationship by account type |
| Account Type Distribution | Pie Chart | Share of Savings / Current / Salary accounts |

---

## 📁 Project Structure

```
banking-data-analysis/
│
├── report.ipynb                  # Main notebook — EDA, cleaning, charts, profiling
├── README.md                     # Project documentation
├── requirements.txt              # Python dependencies
├── .gitignore                    # Git ignore rules
```

---

## 🗂️ Dataset Features

Synthetically generated dataset with 500 banking customers:

| Column | Description |
|--------|-------------|
| `customer_id` | Unique customer identifier |
| `customer_name` | Placeholder customer name |
| `age` | Age of the customer (21–70) |
| `gender` | Male / Female |
| `account_type` | Savings / Current / Salary |
| `branch` | Home branch of the customer |
| `balance` | Current account balance (₹) |
| `transaction_amount` | Latest transaction amount (₹) |
| `loan_amount` | Outstanding loan amount (₹) |
| `credit_score` | Credit score (300–900) |
| `internet_banking` | Internet banking enabled: Yes / No |
| `mobile_banking` | Mobile banking enabled: Yes / No |
| `transaction_count` | Number of transactions made |
| `customer_satisfaction` | Satisfaction score (1–10) |
| `loan_balance_ratio` | Engineered: Loan Amount / (Balance + 1) |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/banking-data-analysis.git
cd banking-data-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open `report.ipynb` in Jupyter / VS Code and run all cells top to bottom.

The profiling cell automatically generates `Banking_Profile_Report.html` in your working directory.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data manipulation & cleaning |
| `numpy` | Numerical operations & data generation |
| `matplotlib` | Static chart creation |
| `seaborn` | Statistical visualisations |
| `missingno` | Missing value visualisation |
| `ydata-profiling` | Automated HTML profiling report |

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
missingno
ydata-profiling
reportlab
plotly
openpyxl
```

Install all at once:
```bash
pip install -r requirements.txt
```

---

## 👤 Author

**Your Name**  
[GitHub](https://github.com/YOUR_USERNAME) · [LinkedIn](https://linkedin.com/in/YOUR_USERNAME)

---

## 📃 License

This project is open source under the [MIT License](LICENSE).
