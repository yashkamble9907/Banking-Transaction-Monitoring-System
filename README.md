# 🏦 Banking Transaction Monitoring System

<p align="center"><strong>SQL · Python · Power BI</strong><br/>
Transaction trends • Channel performance • Status monitoring • Rule-based risk review</p>

An end-to-end analytics project that monitors banking transactions: a MySQL schema and analytical queries, a Python pipeline for data-quality checks and KPI summaries, and a Power BI dashboard for operations and risk teams. Built on a **synthetic** dataset of 500 customers and 10,000 transactions.

**Business question:** how are transaction volumes moving across months and channels, and which transactions need manual risk review?

![Power BI dashboard](assets/dashboard.jpeg)

## 🔍 Key findings (from the dashboard)
- **10,000 transactions worth ₹20.55M** in 2025, with a **93.2 % success rate**; 489 failed (4.9 %), and the rest were reversed.
- **UPI is the dominant channel** (~4,000 transactions, about 2× debit card); ATM is the least used.
- Volume is seasonal: **peaks in March–April and July**, with **dips in February and November**, which is useful for staffing and capacity planning.
- The status breakdown and transaction-level table let operations investigate failed and reversed transactions; the SQL layer also pulls rule-flagged transactions for manual review.

## 🛠 What's inside
| Layer | Work done |
|---|---|
| **SQL (MySQL)** | Database and table schema with indexes; queries for monthly trends, channel KPIs, status split, top customers and flagged transactions |
| **Python (Pandas)** | De-duplication and type/null checks; monthly, channel and risk summaries exported to `data/processed/`; charts |
| **Power BI** | KPI cards (total, value, successful, failed), status donut, channel and monthly trend charts, transaction detail table ([DAX measures](powerbi/dax_measures.txt), [build guide](powerbi/dashboard_build_guide.md)) |
| **Notebook** | Exploratory analysis in `notebooks/banking_transaction_analysis.ipynb` |

## 🗂️ Structure
```text
sql/            01_create_database.sql · 02_create_tables.sql · 03_analysis_queries.sql
python/         analysis.py
notebooks/      banking_transaction_analysis.ipynb
powerbi/        dax_measures.txt · dashboard_build_guide.md
data/processed/ monthly_transaction_summary.csv · channel_summary.csv · risk_flag_summary.csv
assets/         dashboard.jpeg
```

## ▶️ Run it
```bash
pip install pandas matplotlib
# place customers.csv and transactions.csv in data/raw/
python python/analysis.py
```
For SQL: run the three scripts in `sql/` in order in MySQL Workbench, importing the raw CSVs after step 2.

## ⚠️ Notes
The data is synthetic. `risk_flag` comes from simple illustrative rules; it is not a trained fraud model.

## 👤 Author
**Yash Kamble**, Chemical Engineering, IIT (ISM) Dhanbad · [LinkedIn](https://www.linkedin.com/in/yash-kamble-b92661287/)
