# Olist Retention Analysis

Almost nobody buys from Olist twice, and a better first order alone won't change that. The two things worth doing are re-engaging the right one-time customers and making delivery reliable to protect reviews.

![Executive overview page of the Power BI dashboard](dashboard/page1_executive_overview.png)

## The business question

Olist is a Brazilian e-commerce marketplace. Almost all of its customers buy once and never come back. I wanted to know why, and what Olist should fix first, using the public Olist order data (SQL, Python statistics and a Power BI dashboard).

## Key findings

- **Repeat buying is very rare.** 97.85% of the 93,094 customers who first bought in the analysis window never ordered again on a later day. Only 1.98% came back within 180 days.
- **It isn't the first experience.** Customers who gave their first order 5 stars repeated at 2.12%, about the same as everyone else. In a logistic regression, everything about the first order (lateness, delivery time, freight, value, category, state, review) explains almost none of who returns (pseudo R² 0.011).
- **A small group carries a lot of value.** "Promising high-value one-timers" are 14,533 recent, high-spending customers who bought once. Together they account for 29.48% of product revenue. Returning customers came back after a median of 74 days.
- **Late delivery wrecks reviews.** Late orders get a 1–2 star review 62.42% of the time, against 9.25% for orders that arrive on time. By my estimate that is about 3,391 extra bad reviews, 27.73% of all bad reviews (ESTIMATE).
- **The damage is concentrated.** RJ and SP customers hold 50.73% of those excess bad reviews, the SP → RJ route alone 21.06%, and the top 20 sellers 24.78% (ESTIMATE). Orders shipped across state lines are late 8.07% of the time, compared with 4.51% within the same state.

## Recommendations

**Lever 1: win the second purchase on purpose.** Retention is structural, so better first orders will not fix it by themselves.
- Run a second-purchase campaign aimed at the 14,533 "Promising high-value one-timers", timed between day 30 and day 90 after the first order, with offers matched to the category they bought.
- Run it as an A/B test with a hold-out group, so the real conversion rate is measured instead of assumed.

**Lever 2: delivery reliability, for reputation.** Lateness drives bad reviews, which hurt every seller on the platform.
- Start with the SP → RJ route and deliveries into RJ and SP, where most excess bad reviews sit.
- Agree a delivery SLA with the top 20 sellers by excess bad reviews, and track their late rate monthly.

## Dashboard

The Power BI report has four pages. A [PDF export](dashboard/olist_retention.pdf) is in the repo, along with the [.pbix file](dashboard/olist-retention.pbix).

**Executive overview:** headline KPIs, orders and revenue by month, bad reviews on time vs late, and the two levers.
![Executive overview](dashboard/page1_executive_overview.png)

**Retention:** cohort retention grid, repeat rate by first review score and by category, time to second purchase, and customer segments.
![Retention](dashboard/page2_retention.png)

**Delivery and reviews:** how the bad-review rate climbs with days late, the monthly late rate, and same-state vs cross-state shipping.
![Delivery and reviews](dashboard/page3_delivery_reviews.png)

**Where to act:** the states, routes and sellers with the most excess bad reviews, the campaign what-if, and the verdict on every claim I tested.
![Where to act](dashboard/page4_where_to_act.png)

## How I approached it

```mermaid
flowchart LR
    A[Raw Kaggle CSVs] --> B[pandas: profiling and cleaning]
    B --> C[PostgreSQL clean schema<br/>keys and CHECK constraints]
    C --> D[analysis views<br/>one definition per metric]
    D --> E[report star schema]
    E --> F[Power BI dashboard]
    D --> G[Python statistical tests]
```

A few things worth pointing out:

- **Data traps handled.** Olist creates a new `customer_id` for every order, so I count people by `customer_unique_id`. A second order on the same day is a split basket, not a return visit, and treating it as one would have overstated repeaters (784 lifetime, 644 within 180 days). Duplicate reviews (551 rows) and duplicate geolocation points (261,831 rows) were removed before any join.
- **Right-censoring.** A customer who bought last month hasn't had time to come back yet. Repeat rates only count customers with a full 180 days of follow-up (first order on or before 4 March 2018).
- **Quality checks.** 114 automated SQL checks compare the database, views and report layer with the Python outputs. All pass.
- **Statistics, not just averages.** Every test reports an effect size with a 95% confidence interval. P-values are adjusted with the Holm method across the 15 tests, and a power analysis shows what the data could and could not detect.
- **A hypothesis the data rejected.** I started out expecting late delivery to be a main reason customers don't return. It isn't significant (p = 0.062), and a power analysis puts the smallest gap this data could reliably detect at about 0.60 percentage points. A large effect is unlikely; a small one can't be ruled out.
- **Query performance.** Three views were too slow as first written, because PostgreSQL guessed row counts badly and chose nested-loop joins. Rewriting them with window functions, `DISTINCT ON` and a `UNION ALL` pattern took one query from over 60 seconds to 0.2 seconds, and another from more than 15 minutes to normal run time.
- **Only supported findings on the dashboard.** Claims that failed their tests (state differences in repeat rate, freight share as a driver) are shown as verdicts, not as findings.

## Repo structure

```
olist-retention-analysis/
├── data/raw/            Kaggle CSVs (not committed)
├── data/processed/      cleaned CSVs from notebook 02 (not committed)
├── notebooks/           profiling, cleaning and statistical tests
├── sql/                 numbered scripts: schema, checks, views, analysis, report layer
├── src/                 Python helpers: DB connection, loader, check and query runners
├── outputs/             every result table as CSV
├── dashboard/           Power BI file, PDF export and page screenshots
├── reports/             findings memo
└── docs/                metric definitions, decisions log, claims and evidence,
                         numbers trace, data dictionary, Power BI guide, learning notes
```

## How to reproduce

**Prerequisites:** Python 3.11, PostgreSQL (I used version 17) and Power BI Desktop, on Windows.

**Setup** (Windows Command Prompt, from the repo folder):

```cmd
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m ipykernel install --sys-prefix --name olist-venv --display-name "Python 3.11 (olist .venv)"
copy .env.example .env
```

Then:
1. Fill in your PostgreSQL details in `.env`, and create an empty database called `olist` (in pgAdmin, or with `createdb -U postgres olist`).
2. Download the dataset from Kaggle (link below) and unzip the CSVs into `data\raw\`.

**Run order:**

```cmd
.venv\Scripts\python -m nbconvert --to notebook --execute --inplace notebooks\01_data_profiling.ipynb
.venv\Scripts\python -m nbconvert --to notebook --execute --inplace notebooks\02_cleaning.ipynb
.venv\Scripts\python -m src.load_to_postgres
.venv\Scripts\python -m src.run_quality_checks
.venv\Scripts\python -m src.run_analysis sql/05_retention.sql sql/06_rfm.sql sql/07_delivery_reviews.sql sql/08_pricing_freight.sql sql/09_prioritisation.sql sql/10_review_impact.sql
.venv\Scripts\python -m nbconvert --to notebook --execute --inplace notebooks\03_statistical_tests.ipynb
```

The loader creates the `clean` tables and the `analysis` and `report` views. Finally, open `dashboard/olist-retention.pbix` in Power BI Desktop and click **Refresh**; it will ask for your PostgreSQL login.

## Limitations

- **Observational data.** These are associations, not proven causes. Lateness is the obvious explanation for bad reviews, but no experiment was run.
- **Estimates rest on assumptions.** Figures marked ESTIMATE assume, for example, that late orders would otherwise have been reviewed like on-time ones. The assumptions are written next to each estimate in `docs/metrics.md` and the output files.
- **Distance is a proxy.** "Same state" vs "cross state" stands in for distance; no kilometres were measured.
- **Data ends in August 2018.** The analysis window is January 2017 to August 2018, because 2016 is sparse and the last weeks of the extract are incomplete.
- **Right-censoring.** Only customers with 180 days of follow-up count in repeat rates, and the time-to-second-purchase figures lean towards short gaps because recent customers could only show short ones.

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle. See the dataset page for licence terms. The raw files are not included in this repo.

## Contact

Netal Agarwal · [GitHub](https://github.com/Netal-Agarwal) · [LinkedIn](https://www.linkedin.com/in/netal-agarwal/)
