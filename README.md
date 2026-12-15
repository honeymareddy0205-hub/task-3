# Task 3 (task 33): SQL Challenge E-Commerce Analysis

**Objective:** Analyze ecommerce orders, product affinity, seller delivery, and lead conversion using SQLite.

**Tools:** SQLite 3.49.1, Python (free/open-source).

**Dataset:** `ecommerce.db` mirrors all 10 tables from `sql-challenge-e-commerce-data-analysis.ipynb` with realistic sample data: 65 customers, 15 sellers, 10 category translations, 22 products, 160 orders (2016–2018), 198 items, 160 payments, 150 reviews, 80 qualified leads, and 31 closed leads.

**Files:** `ecommerce.db`, `task3_queries.sql`, `answers.md`, `screenshots/` (10 PNGs), `task33_sql_challenge_analysis.xlsx`, `task3_submission.pdf`.

**How to Run:**
```bash
sqlite3 ecommerce.db < task3_queries.sql
```

**Key Findings:**
1. **Top cities:** São Paulo (R$ 10,877.82), Rio de Janeiro (R$ 5,981.52), Brasília (R$ 5,005.87).
2. **ARPU:** R$ 842.10 per paying unique user (44/50), R$ 741.04 overall.
3. **Lead funnel:** `organic_search` led conversion at 61.1% (11/18).
