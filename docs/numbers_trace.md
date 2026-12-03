# Numbers trace (Phase 8)

> Every number that appears in `README.md` and `reports/findings_memo.md`, with the file it comes from and the exact value there. Written 2026-12-04. Nothing here was estimated by hand: each value is a cell in a query or notebook output, a row count of one, or a definition in `docs/metrics.md`.
>
> **Used in:** R = README.md, M = reports/findings_memo.md. **Rounding:** "exact" means the number is written as it appears in the source; anything else says how it was rounded.
>
> Not traced (not findings): numbers inside file names, commands, code blocks and links (e.g. `01_data_profiling.ipynb`, `sql/05_retention.sql`, `-3.11`), and numbered-list markers (1., 2., 3.).

## A. Data figures

| # | As written | Meaning | Source (file → row → column) | Exact source value | Rounding | Used in |
|---|---|---|---|---|---|---|
| 1 | 97.85% | Cohort customers with delivered orders on one calendar date only (never returned on a later day) | `outputs/phase4/q05_01_headline.csv` → only row → `one_time_pct` | `97.85` | exact | R, M |
| 2 | 93,094 | Customers whose first delivered order is in the analysis window | `outputs/phase4/q05_01_headline.csv` → only row → `cohort_customers` | `93094` | exact | R |
| 3 | 1.98% | 180-day repeat rate (1,112 of 56,188 eligible customers) | `outputs/phase4/q05_01_headline.csv` → only row → `repeat_rate_180d_pct` | `1.98` | exact | R, M |
| 4 | 2.12% | 180-day repeat rate of customers whose first review was 5 stars | `outputs/phase4/q07_08_repeat_by_first_review.csv` → `first_review_score = 5` → `repeat_rate_180d_pct` | `2.12` | exact | R, M |
| 5 | 0.011 | McFadden pseudo R² of logistic Model A (first-order factors → 180-day repeat) | `docs/claims_evidence.md` → claim 7 → Key numbers | `0.011` | exact (as in source; also in `docs/decisions_log.md`, Phase 5 logistic row) | R, M |
| 6 | 14,533 | Customers in the "Promising high-value one-timers" segment | `outputs/phase4/q06_01_segment_summary.csv` → `Promising high-value one-timers` → `customers` | `14533` | exact | R, M |
| 7 | 29.48% | That segment's share of product revenue | `outputs/phase4/q06_01_segment_summary.csv` → `Promising high-value one-timers` → `pct_revenue` | `29.48` | exact | R, M |
| 8 | 74 days | Median days from first to second purchase (lifetime repeaters, right-censored) | `outputs/phase4/q05_02_time_to_second.csv` → `median (days)` → `days` | `74.0` | exact (trailing .0 dropped) | R, M |
| 9 | 62.42% | Bad-review (1–2 star) rate of late orders | `outputs/phase5/q10_01_bad_review_gap.csv` → `2 late` → `bad_review_rate_pct` | `62.42` | exact | R, M |
| 10 | 9.25% | Bad-review rate of on-time orders | `outputs/phase5/q10_01_bad_review_gap.csv` → `1 on time` → `bad_review_rate_pct` | `9.25` | exact | R, M |
| 11 | about 3,391 | Excess bad reviews linked to lateness (ESTIMATE) | `outputs/phase5/q10_05_excess_total.csv` → only row → `excess_bad_reviews` | `3391.2` | rounded to a whole review, written "about" | R, M |
| 12 | 27.73% | Excess bad reviews as a share of all 12,228 bad reviews (ESTIMATE) | `outputs/phase5/q10_05_excess_total.csv` → only row → `excess_share_of_all_bad_reviews_pct` | `27.73` | exact | R, M |
| 13 | 50.73% | RJ + SP share of the national excess (ESTIMATE) | `outputs/phase5/q10_02_excess_bad_reviews_by_state.csv` → rank 2 (SP) → `cumulative_share_of_national_excess_pct` | `50.73` | exact | R, M |
| 14 | 21.06% | SP → RJ route share of the national excess (ESTIMATE) | `outputs/phase5/q10_04_excess_bad_reviews_by_route.csv` → `SP -> RJ` → `share_of_national_excess_pct` | `21.06` | exact | R, M |
| 15 | top 20 sellers | Number of sellers in the ranked excess table | `outputs/phase5/q10_03_excess_bad_reviews_by_seller.csv` → last row → `excess_rank` | `20` | exact | R, M |
| 16 | 24.78% | Top 20 sellers' cumulative share of the national excess (ESTIMATE) | `outputs/phase5/q10_03_excess_bad_reviews_by_seller.csv` → rank 20 → `cumulative_share_of_national_excess_pct` | `24.78` | exact | R, M |
| 17 | 8.07% | Late rate, cross-state orders | `outputs/phase4/q07_03_same_vs_cross_state.csv` → `cross state` → `late_pct` | `8.07` | exact | R, M |
| 18 | 4.51% | Late rate, same-state orders | `outputs/phase4/q07_03_same_vs_cross_state.csv` → `same state` → `late_pct` | `4.51` | exact | R, M |
| 19 | 784 | Lifetime "repeaters" whose only extra order was on the same day as the first | `outputs/phase4/q05_01_headline.csv` → only row → `same_day_only_lifetime` | `784` | exact | R |
| 20 | 644 | Same, within 180 days | `outputs/phase4/q05_01_headline.csv` → only row → `same_day_only_180d` | `644` | exact | R |
| 21 | 551 rows | Duplicate review rows removed (one review per order) | `outputs/phase2_profile_summary.csv` → `reviews_rows_repeating_order_id` → `value` | `551` | exact (= 99,224 − 98,673 in `outputs/phase2_cleaning_summary.csv`) | R |
| 22 | 261,831 rows | Exact-duplicate geolocation rows removed | `outputs/phase2_profile_summary.csv` → `fully_duplicated_rows_geolocation` → `value` | `261831` | exact | R |
| 23 | 114 | Automated quality checks, all passed | `outputs/phase3_quality_checks.csv` → row count; `passed` = True in all rows | `114` | exact (count of rows) | R |
| 24 | 15 tests | Tests in the Holm family | `outputs/phase5/test_results.csv` → row count | `15` | exact (count of rows) | R |
| 25 | p = 0.062 | Two-proportion z-test, late vs on-time first order, 180-day repeat (T2a) | `outputs/phase5/test_results.csv` → `T2a` → `p_value` | `0.0615` | rounded to 3 decimals (as in `docs/claims_evidence.md` claim 5) | R, M |
| 26 | about 0.60 percentage points | Minimum detectable gap at 80% power (late rate lower than on time) | `outputs/phase5/power_analysis.csv` → only row → `mde_gap_lower_pp` | `0.5986` | rounded to 2 decimals, written "about" | R, M |
| 27 | 1.58% | 180-day repeat rate, late first orders | `outputs/phase4/q07_07_repeat_by_first_order_late.csv` → `on time vs late`, `2 late` → `repeat_rate_180d_pct` | `1.58` | exact | M |
| 28 | 2.01% | 180-day repeat rate, on-time first orders | `outputs/phase4/q07_07_repeat_by_first_order_late.csv` → `on time vs late`, `1 on time` → `repeat_rate_180d_pct` | `2.01` | exact | M |
| 29 | Holm p = 0.19 | State differences in 180-day repeat rate (T8a), after Holm correction | `outputs/phase5/test_results.csv` → `T8a` → `p_holm` | `0.191` | rounded to 2 decimals (as in `docs/claims_evidence.md` claim 10) | M |
| 30 | 1%, 2%, 5% | Assumed campaign conversion rates (assumptions, not measurements) | `outputs/phase4/q09_05_impact_second_purchase_campaign.csv` → `assumed_conversion_pct` | `1` / `2` / `5` | exact | M |
| 31 | 145.3 | Extra repeat customers at 1% (ESTIMATE) | `outputs/phase4/q09_05_impact_second_purchase_campaign.csv` → `assumed_conversion_pct = 1` → `extra_repeaters_estimate` | `145.3` | exact | M |
| 32 | 290.7 | Extra repeat customers at 2% (ESTIMATE) | same file → `assumed_conversion_pct = 2` → `extra_repeaters_estimate` | `290.7` | exact | M |
| 33 | 726.7 | Extra repeat customers at 5% (ESTIMATE) | same file → `assumed_conversion_pct = 5` → `extra_repeaters_estimate` | `726.7` | exact | M |
| 34 | R$13,065.17 | Extra product revenue at 1% (ESTIMATE) | same file → `assumed_conversion_pct = 1` → `extra_product_revenue_estimate` | `13065.17` | exact | M |
| 35 | R$26,130.33 | Extra product revenue at 2% (ESTIMATE) | same file → `assumed_conversion_pct = 2` → `extra_product_revenue_estimate` | `26130.33` | exact | M |
| 36 | R$65,325.84 | Extra product revenue at 5% (ESTIMATE) | same file → `assumed_conversion_pct = 5` → `extra_product_revenue_estimate` | `65325.84` | exact | M |
| 37 | R$89.90 | Median second-visit product value of all 1,112 180-day repeaters | `outputs/phase4/q09_05_impact_second_purchase_campaign.csv` → any row → `median_second_visit_value` | `89.9` | exact (written to 2 decimals) | M |
| 38 | 714.2 | Excess bad reviews on the SP → RJ route (ESTIMATE) | `outputs/phase5/q10_04_excess_bad_reviews_by_route.csv` → `SP -> RJ` → `excess_bad_reviews` | `714.2` | exact | M |
| 39 | 14.13% | Late rate, orders placed February 2018 | `outputs/phase4/q07_04_monthly_late_trend.csv` → `2018-02-01` → `late_pct` | `14.13` | exact | M |
| 40 | 18.96% | Late rate, orders placed March 2018 | `outputs/phase4/q07_04_monthly_late_trend.csv` → `2018-03-01` → `late_pct` | `18.96` | exact | M |
| 41 | Three views; over 60 seconds → 0.2 seconds; more than 15 minutes | Query performance fixes (`v_customers`, `v_orders`, `report.dim_customer`) | `docs/decisions_log.md` → Phase 4A rows "window functions only" and "DISTINCT ON"; Phase 6 row "UNION ALL" | `exceeded a 60 s timeout` / `0.2 s` / `> 15 minutes` | exact | R |

## B. Definitions, dates and parameters

| # | As written | Meaning | Source | Rounding | Used in |
|---|---|---|---|---|---|
| 42 | 180 days / 180-day | Fixed follow-up window for repeat buying | `docs/metrics.md` metric 5 | exact | R, M |
| 43 | 4 March 2018 | Last first-order date with a full 180 days of follow-up | `docs/metrics.md` metric 5 (`2018-03-04`) | exact | R |
| 44 | January 2017 to August 2018; data ends in August 2018; 2016 is sparse | Analysis window, and why 2016 is left out | `docs/metrics.md` metric 11 (2017-01-01 to 2018-08-31; "2016 is sparse") | exact | R, M |
| 45 | 1–2 star | Definition of a bad review | `docs/metrics.md` metric 25 | exact | R, M |
| 46 | 5 stars | First review score group (see #4) | `outputs/phase4/q07_08_repeat_by_first_review.csv` → `first_review_score = 5` | exact | R, M |
| 47 | 95% confidence interval | CI level used for every test | `docs/metrics.md` metric 27 | exact | R |
| 48 | day 30 and day 90 | Recommended contact window. A judgement, not a finding: it matches the `31-90 days` bucket of `q05_02` (25.30% of repeaters) and brackets the 74-day median (#8). | `outputs/phase4/q05_02_time_to_second.csv` → bucket labels | n/a | R, M |
| 49 | four pages | Pages in the Power BI report | `dashboard/olist_retention.pdf`; `docs/powerbi/build_guide.md` §5 | exact | R |
| 50 | Python 3.11, PostgreSQL 17 | Software versions used | `CLAUDE.md` (Stack) | exact | R |
| 51 | 4 December 2026 | Memo date (date written, not a data figure) | n/a | n/a | M |

## C. Numbers removed or changed while writing

- "~30% of revenue" (from the Phase 8 brief) → written as the exact **29.48%** (#7).
- "mostly in the 30–90 day window" (brief) → not supported by `q05_02` (≤30 days 29.84%, 31–90 days 25.30%). Rewritten as a recommendation with the 74-day median (#8, #48); no bucket percentages are quoted in the two documents.
- "~51%" and "~21%" and "~25%" (brief) → written as the exact 50.73%, 21.06% and 24.78%.
- "power analysis: MDE ~0.6 pp" → written "about 0.60 percentage points" from `0.5986` (#26).
