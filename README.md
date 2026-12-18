# Blood-Sample-Rejection-Analysis
# Overview
UHPDDTC's laboratory processes roughly 100 adult samples per week (~5,200 per full year) Monday through Friday.
Across January 2025 through December 19, 2026, the overall pre-analytical specimen rejection rate sits at 6.5%. 
That's roughly 6–7 adult repeat extractions per week.
Weekday records for late December 2026 (Dec 21–31) remain TBD.

# Problem Statement
Reduce the overall specimen rejection rate from 6.5% to under 3.0% 
(cutting adult re-draws from ~6–7/week to less than or equal to 3/week) 
and establish a clean closeout cutoff for pending end-of-December 2026 entries.

# Edit 
# Startup Diagnostic Lab: 2025–2026 Specimen Rejection Analysis

A concise data analytics capstone evaluating pre-analytical specimen rejections for a small startup diagnostic laboratory (**~100 adult samples/week**, **onsite Mon–Fri only**, **weekends off**), built for a **3-minute portfolio presentation**.

> **Reporting Cutoff Note:** Data covers **January 1, 2025 – December 19, 2026**. Remaining weekday entries for **December 21–31, 2026 are TBD** and scheduled for a single post-closeout append.

## 1. Problem Statement
Across **2025 through December 19, 2026**, the lab's overall specimen rejection rate is **6.5%** (~6–7 adult re-draws/week).

- **Baseline:** `6.5%` overall rejection rate (~6–7 re-draws/week)
- **Target:** `< 3.0%` overall rejection rate (≤ 3 re-draws/week)
- **Pending Window:** `Dec 21–31, 2026 (TBD)`

## 2. Data
- **Raw File:** `data/raw_lab_rejections_2025_2026_ytd.csv` (synthetic 2025–2026 weekday records through `2026-12-19`)
- **Cleaned File:** `data/cleaned_lab_rejections_2025_2026_ytd.csv`
- **Injected Data Issues (for cleaning demonstration):** Duplicate `specimen_id` values, mixed date formats (`YYYY-MM-DD` and `MM/DD/YYYY`), extra spaces/casing in `lab_section`, missing status/reason values, and accidental weekend entries.

## 3. Methodology
1. **Clean & Scope:** Standardize dates, enforce Mon–Fri filtering through `2026-12-19`, deduplicate IDs, normalize section labels, and handle missing values.
2. **Rate-First KPIs:** Compare **Rejection Rate (%)** and **Weekly Re-Draws** so partial 2026 volume does not distort 2025–2026 comparisons.
3. **Visualize:** Export charts to `images/` comparing baseline vs. target, weekday trends, and top rejection reasons.

## 4. Key Insights
- **Target Gap:** A **6.5%** rejection rate is more than double the **< 3.0%** objective.
- **Fair Partial-Year Framing:** Rates and weekly averages keep 2025–2026 comparisons accurate while **Dec 21–31, 2026** remains **TBD**.
- **Operational Hotspots:** Start-of-week check-ins (especially **Mondays**) and repeatable collection/handling errors (**hemolysis**, **clotting**, **insufficient volume**) drive most repeat visits.

## 5. Recommendations
1. **Pre-Draw & Tube-Mixing Checklist:** Standardize quick collection and inversion checks on adult draws.
2. **Monday Morning Prep Buffer:** Add brief setup/support for peak start-of-week check-ins.
3. **Logbook Controls & Closeout:** Use dropdowns, block weekend dates, and append **Dec 21–31, 2026** after year-end verification.

## Repository Structure
```text
lab-specimen-rejection-2025-2026/
├── README.md
├── data/
│   ├── raw_lab_rejections_2025_2026_ytd.csv
│   └── cleaned_lab_rejections_2025_2026_ytd.csv
├── notebooks_or_scripts/
│   ├── generate_lab_rejections_2025_2026.py
│   └── clean_and_analyze_2025_2026.py
└── images/
    ├── rejection_rate_vs_target.png
    ├── rejection_by_weekday.png
    └── top_rejection_reasons.png

