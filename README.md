[api_cohort_readme.md](https://github.com/user-attachments/files/35990328/api_cohort_readme.md)
# Live REST API Ingestion, Star-Schema SQL Cohort Retention & Unit Economics

An end-to-end analytics engineering and unit-economics case study pulling **1,000 live nested JSON records** from the public GitHub REST API (`dbt-labs/dbt-core`, Sep–Dec 2026), normalizing them into a **3-table SQLite Star Schema**, computing **SQL Cohort Retention (`Month 0` → `Month 3`)**, and modeling **LTV:CAC retention ROI** in Excel.

## Star-Schema Architecture
```mermaid
erDiagram
    dim_users ||--o{ fact_events : "user_id"
    dim_dates ||--o{ fact_events : "date_key"
    dim_users {
        int user_id PK
        string user_login
        string user_tier
    }
    dim_dates {
        string date_key PK
        string event_month
        int year
        int month
    }
    fact_events {
        int event_id PK
        int user_id FK
        string date_key FK
        string event_month
        string state
        int comments
    }
```

## Key Findings
* **Live REST API & Star-Schema ETL:** Paginated `1,000` nested JSON records (`297` unique contributors deduplicated on `user_id` across `4` monthly cohorts: `2026-09` to `2026-12`) into `dim_users`, `dim_dates`, and `fact_events`.
* **Month-1 Churn & Right-Censoring Caveat (`82.0%` Drop-Off):** Weighted retention drops from `100.0%` (`M0`, `n=297`) to **`18.0%`** (`M1`, `51/284`), `13.8%` (`M2`), and `11.7%` (`M3`). Because data was pulled on Dec 7, `2026-11` (`6.8%` M1) reflects a partial, right-censored observation window compared to full-month `2026-09` (`38.3%`) and `2026-10` (`17.4%`) cohorts.
* **Unit Economics & Retention ROI (Excel Model):** Applying an illustrative SaaS benchmark (`$49/mo` ARPU, `80%` gross margin, `$45` CAC) to live API retention rates yields a baseline 4-month Gross LTV of **`$56.23`** (`1.25x` LTV:CAC). Lifting Month-1 retention by **+5pp** (`18.0%` → `23.0%`) increases LTV to **`$60.97`** (`+$4.74`/user, or **+$4,740 per 1,000 acquired users**, `1.35x` LTV:CAC).

## Repository Files
* [api\_cohort\_retention\_etl.ipynb](https://www.google.com/search?q=api_cohort_retention_etl.ipynb) — Python REST API pagination, JSON normalization, SQLite Star Schema, and SQL `FIRST_VALUE` cohort query.
* [cohort\_retention\_summary.csv](https://www.google.com/search?q=cohort_retention_summary.csv) — SQL-generated cohort retention dataset.
* [api\_cohort\_unit\_economics.xlsx](https://www.google.com/search?q=api_cohort_unit_economics.xlsx) — 2-sheet Excel workbook with formula-driven cohort matrix, LTV:CAC sensitivity, and chart.
* [api\_cohort\_retention\_case\_study.pdf](https://www.google.com/search?q=api_cohort_retention_case_study.pdf) — 6-slide executive case study deck.
