# Arkadiy Osipov

I'm a financial analyst at VTB Group. Most of my work is FP&A, and I automate as much of it as I can with Python and SQL.

## About me

- **Finance.** I run budget vs. actual and P&L variance analysis, help prepare budgets and forecasts, and have modeled M&A deals (NPV, IRR).
- **Analytics and automation.** I moved five recurring reports to Python and SQL scripts, so they now take minutes instead of a couple of hours. I also evaluated a new promo mechanic with an A/B test, and the company rolled it out.
- **Business analysis.** Part-time, I work on the company's digital products, including an OTC bond marketplace and an investment platform. I gather requirements and write specs.
- **Data engineering.** I build ETL pipelines and data warehouses with PostgreSQL, ClickHouse, Airflow and Docker.
- **ML and AI.** On my own initiative I built ML models that predict overdue receivables of securities issuers, and the company uses them (ROC-AUC 0.88 for new issuers). Now I'm learning to build LLM apps: RAG and checking answer quality.
- **Education.** MSc student in Big Data Analytics at HSE University.

Outside work I travel, work out and watch a lot of hockey.

## Tools

**Analysis**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Data**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**BI and reporting**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logoColor=black)
![Superset](https://img.shields.io/badge/Apache_Superset-20A6C9?style=for-the-badge&logo=apachesuperset&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

## Projects

| Project | Problem | Stack | Result |
|---|---|---|---|
| [olist-marketplace-analytics](https://github.com/ArkadiyOs23/olist-marketplace-analytics) | Repeat purchases, order economics and the effect of late delivery on reviews | SQL (DuckDB), Python, statsmodels | 64% of late orders were reviewed before delivery, and 82% of those scores were bad. [Interactive dashboard](https://htmlpreview.github.io/?https://github.com/ArkadiyOs23/olist-marketplace-analytics/blob/main/docs/index.html) |
| [emitent_scoring](https://github.com/ArkadiyOs23/emitent_scoring) | Predicting overdue receivables risk for securities issuers from open data | Python, PostgreSQL, LightGBM, Streamlit | ETL from five sources; ROC-AUC 0.88 for new issuers; a check takes 15 to 25 seconds. You can run a demo on made-up companies |
| [Bank_Transactions_DWH](https://github.com/ArkadiyOs23/Bank_Transactions_DWH) | Data warehouse for analyzing bank transactions | Airflow, PostgreSQL, ClickHouse, Python, Docker | Monthly Airflow pipeline: cleans CSV files in PostgreSQL, loads ClickHouse, builds two data marts and compares totals in both databases |
| [Credit_Card_Fraud_Detection](https://github.com/ArkadiyOs23/Credit_Card_Fraud_Detection) | Detecting card fraud on highly imbalanced data | Python, scikit-learn, imbalanced-learn | Logistic regression found 90% of fraud with 0.7% false alarms on a balanced test sample |

## Currently working on

- Budget vs. actual analysis for a retail chain: revenue variance drivers, sales forecast and a dashboard
- AI assistant for financial reports: answers questions about company reports with source citations (RAG)

<details>
<summary><b>Education and courses</b></summary>

- HSE University, Faculty of Computer Science: MSc in Big Data Analytics (2026–2028)
- Financial University under the Government of the Russian Federation: BSc in Applied Informatics, Data Engineering track, with honors (2022–2026)
- Karpov.courses: Data Analyst specialization
- Financial University: professional retraining in data analysis and neural networks

</details>

## Contacts

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/arkadiy-osipov)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Mr_Osipov)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:osipovarkadiy1@gmail.com)
