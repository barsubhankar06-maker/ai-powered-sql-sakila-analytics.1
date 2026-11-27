# AI-Powered SQL Data Management & Analytics (Sakila BI)

A comprehensive Business Intelligence SQL portfolio project built around the **Sakila DVD Rental Database** (compatible with **SQLize.online** MySQL and verified locally via a SQLite relational mirror).

## Project Architecture

```text
ai_sql_sakila_project/
├── sql/
│   └── sakila_bi_analytics.sql      # Complete 7-section BI SQL script (SQLize.online ready)
├── data/
│   └── sakila_demo.db               # 11-table relational SQLite mirror of Sakila
├── src/
│   └── run_sakila_analytics.py      # Local runner executing all 7 SQL queries
├── dashboard/
│   └── sakila_bi_dashboard.html     # Self-contained BI Dashboard & Interactive SQL Simulator
├── outputs/
│   ├── 01_cleaned_customers.csv ... 07_top_vip_customers.csv
│   ├── top_films_revenue.png
│   ├── pricing_buckets.png
│   └── regional_revenue.png
├── requirements.txt
└── README.md
```

## Key SQL Capabilities Demonstrated

1. **Text Cleaning & Standardization (`TRIM`, `UPPER`, `LOWER`, `CONCAT`):** Formats inconsistent customer names and emails into clean title-case and lowercase strings.
2. **Pricing Buckets (`CASE WHEN`):** Segments 600 rental payments ($2,765.00 total revenue) into **Budget (< $2.00)**, **Standard ($2.00–$4.99)**, and **Premium (>= $5.00)** tiers.
3. **Wildcard Filtering (`LIKE` / `NOT LIKE`):** Excludes internal test/archive accounts (`TEST%`, `%test%`, `%Deleted scene%`) before aggregation.
4. **Multi-Table BI Aggregations (`JOIN`, `GROUP BY`, `HAVING`, `SUM`, `COUNT`, `AVG`):**
   - **Top-Performing Film:** `GLADIATOR WESTWARD` ($188.23 across 27 rentals)
   - **Top Regional Market:** `United Kingdom` ($574.28 across 15 active customers)

## How to Run

### Option 1: Cloud (`SQLize.online`)
1. Open [SQLize.online](https://sqlize.online/) and select the **Sakila (MySQL)** database.
2. Paste any section (or the full script) from `sql/sakila_bi_analytics.sql` and execute.

### Option 2: Local Python Verification
```bash
pip install -r requirements.txt
python src/run_sakila_analytics.py
```
Open `dashboard/sakila_bi_dashboard.html` in any browser to inspect the visual report and interactive SQL filter simulator.
