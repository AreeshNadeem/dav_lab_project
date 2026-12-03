# Power BI Dashboard Setup & DAX Measures Guide

This document provides complete instructions for building and updating the Power BI dashboard ([bank_marketing_dashboard.pbix](bank_marketing_dashboard.pbix)) for the **Bank Marketing Real vs. Synthetic Comparative Analysis** project (Member 3 component).

> **IMPORTANT AFTER UPDATING NOTEBOOK 02:**  
> Because `data/combined/combined.csv` was regenerated with the fixed 6-stratum conditional Gaussian Copula synthetic data, open `bank_marketing_dashboard.pbix` in Power BI Desktop and click **Home → Refresh** so your dashboard pulls the updated synthetic records (`0` contradictions, `3.574%` mean Euribor, `11.27%` target rate).

---

## 1. Data Connection & Preparation

1. Open **Microsoft Power BI Desktop** (Version `2.160.776.0`, Release `2026.11`).
2. Click **Get Data → Text/CSV** and select `data/combined/combined.csv` (`82,352` rows, `25` columns).
3. Confirm delimiter **Comma (`,`)** and encoding **UTF-8**, then click **Transform Data** (Power Query Editor):
   - Verify column data types:
     - **Whole Number:** `age`, `duration`, `campaign`, `pdays`, `previous`, `Record_ID`, `Month_Order`, `Day_Order`, `Age_Group_Order`
     - **Decimal Number:** `emp_var_rate`, `cons_price_idx`, `cons_conf_idx`, `euribor3m`, `nr_employed`, `duration_min`
     - **Text:** `job`, `marital`, `education`, `default`, `housing`, `loan`, `contact`, `month`, `day_of_week`, `poutcome`, `y`, `age_group`, `previously_contacted`, `Data_Source`
   - Add an **Index Column (From 1)** named `Record_ID` so Scatter charts plot distinct client rows.
   - Add `Month_Order`, `Day_Order`, and `Age_Group_Order` conditional columns and set **Sort by column** in Report/Data view so `month`, `day_of_week`, and `age_group` never sort alphabetically.
4. Click **Close & Apply**.
5. Right-click `age`, `duration`, and `euribor3m` in the Data pane → **New group → Bin** to create native Power BI histograms.

---

## 2. Mandatory DAX Measures (`_Measures` Table)

Create an empty table via **Home → Enter Data** named `_Measures`, add these 12 measures, and hide `Column1`:

```dax
Record Count = COUNTROWS('combined')

Mean Duration (s) = AVERAGE('combined'[duration])

Median Duration (s) = MEDIAN('combined'[duration])

StdDev Duration (s) = STDEV.P('combined'[duration])

Variance Duration = VAR.P('combined'[duration])

Min Duration (s) = MIN('combined'[duration])

Max Duration (s) = MAX('combined'[duration])

Subscription Rate (%) = 
DIVIDE(
    CALCULATE(COUNTROWS('combined'), 'combined'[y] = "yes"),
    COUNTROWS('combined'),
    0
) * 100

Mean Age = AVERAGE('combined'[age])

Mean Euribor3m = AVERAGE('combined'[euribor3m])

Mean Campaign Contacts = AVERAGE('combined'[campaign])

Previous Contact Rate (%) = 
DIVIDE(
    CALCULATE(COUNTROWS('combined'), 'combined'[previously_contacted] = "yes"),
    COUNTROWS('combined'),
    0
) * 100
```

### Exact Reference Numbers After Refresh (Verify Against Python Notebooks)

| Measure | Real (`Data_Source = Real`) | Synthetic (`Data_Source = Synthetic`) | Combined (All) |
|---|---:|---:|---:|
| `Record Count` | `41,176` | `41,176` | `82,352` |
| `Subscription Rate (%)` | `11.27%` | `11.27%` | `11.27%` |
| `Mean Duration (s)` | `258.32` | `259.81` | `259.06` |
| `Median Duration (s)` | `180.00` | `194.00` | `186.00` |
| `StdDev Duration (s)` | `259.30` | `238.27` | `249.01` |
| `Variance Duration` | `67,237.62` | `56,773.61` | `62,006.17` |
| `Min / Max Duration (s)` | `0 / 4,918` | `0 / 2,597` | `0 / 4,918` |
| `Mean Age` | `40.02` | `40.04` | `40.03` |
| `Mean Euribor3m` | `3.621` | `3.574` | `3.598` |
| `Previous Contact Rate (%)` | `3.68%` | `3.68%` | `3.68%` |

---

## 3. Power BI 4-Page Layout & Fix Checklist

Ensure every visual fills its canvas cleanly (no tiny collapsed cards), uses clear titles + units, and avoids empty Python visual containers (insert saved PNGs via **Insert → Image** instead of live Python script visuals if Python runtime isn't linked in Power BI Options):

### Page 1: `Scenario 1 - Real`
* **Page-Level Filter:** `Data_Source = "Real"`
* **Top KPI Cards:** `Record Count` (`41,176`), `Subscription Rate (%)` (`11.27%`), `Mean Duration (s)` (`258.32`), `Mean Euribor3m` (`3.621`)
* **Left Slicers:** `job`, `education`, `marital`, `month`
* **6 Visuals (2×3 grid filling the canvas):**
  1. **Donut Chart:** `y` vs `Record Count`
  2. **Clustered Column Histogram:** `age (bins)` vs `Record Count` (Legend: `y`, locked Y-axis `0`–`12,000`)
  3. **Clustered Bar Chart:** `job` vs `Subscription Rate (%)` (locked X-axis `0`–`35%`)
  4. **Line & Stacked Column Chart:** `month` (`Month_Order`) → Columns: `Record Count`, Line: `Subscription Rate (%)`
  5. **Scatter Chart:** `campaign` (X) vs `Average of duration` (Y), Values: `Record_ID`, Legend: `y` (locked axes)
  6. **Inserted PNG Image (`Insert → Image`):** `figures/real/scenario1_multivariate_analysis.png` *(replaces any empty Py visual)*

### Page 2: `Scenario 2 - Synthetic` (Exact Mirrored Copy of Page 1)
* **Page-Level Filter:** `Data_Source = "Synthetic"`
* **Step:** Delete old mismatched Page 2, **Duplicate `Scenario 1 - Real`**, change page filter to `Synthetic`, update title, and swap the PNG image to `figures/synthetic/scenario2_multivariate_analysis.png`. This guarantees 100% identical layout and axis scales.

### Page 3: `Scenario 3 - Combined`
* **Page-Level Filter:** None (`82,352` rows)
* **Slicers:** `Data_Source` (Tile buttons), `poutcome`, `contact`, `age_group`
* **Visuals:**
  1. **Clustered Column Histogram:** `age (bins)` vs `Record Count` (Legend: `Data_Source`)
  2. **Clustered Bar Chart:** `job` vs `Mean Duration (s)` (Legend: `Data_Source`)
  3. **Line Chart:** `month` vs `Subscription Rate (%)` (Legend: `Data_Source`)
  4. **Scatter Chart:** `euribor3m` (X) vs `Average of duration` (Y), Values: `job` (or `Record_ID` with High-Density Sampling), Legend: `Data_Source`
  5. **Matrix Visual:** Rows = `Data_Source`; Values = `Record Count`, `Mean Duration (s)`, `Median Duration (s)`, `StdDev Duration (s)`, `Variance Duration`, `Min Duration (s)`, `Max Duration (s)`, `Subscription Rate (%)`
  6. **Inserted PNG Image:** `figures/combined/scenario3_violin_plots.png` or `scenario3_combined_correlation.png`

### Page 4: `Comparison` (Section 6 Complete Requirements)
* **Slicers:** `Data_Source` (Tile style), `y` (`yes`/`no`)
* **Required Section 6 Visuals:**
  1. **Three-Way Distribution Visual:** Clustered Column Histogram of `duration (bins)` or `age (bins)` with `Data_Source` in Legend
  2. **Mean, Median & StdDev Bar Chart:** `Data_Source` on Y-axis with `Mean Duration (s)`, `Median Duration (s)`, `StdDev Duration (s)` on X-axis
  3. **Comparative Box-Style Visual:** *Box and Whisker by MAQ Software* (AppSource) OR Column + Error Bars (`Median`, `Min`, `Max Duration`) OR inserted `figures/comparative/three_way_comparative_boxplots.png`
  4. **Categorical Distribution Comparison:** 100% Stacked Bar Chart (`job` on Y-axis, `Record Count` on X-axis, `Data_Source` in Legend)
  5. **Relationship Comparison:** Clustered/Line or Scatter comparison across `Data_Source` (or inserted `figures/comparative/three_way_fitted_relationship.png`)
  6. **Required Python Correlation Matrices Image:** Insert `figures/comparative/three_way_correlation_matrices.png` (and `figures/comparative/correlation_matrices_and_difference.png`)
  7. **Summary Callout Text Box (Verified Metrics Only):**  
     `Corr MAE: 0.0349 | Max Pair Diff: 0.2020 | Emp vs Euribor r: 0.972 (Real) vs 0.953 (Syn) | Exact Duplicates: 0 (0.00%) | RF Importance Rank Corr: 0.8667`

---

## 4. Theme & Export
* **Colors:** Real (`#1B365D`), Synthetic (`#00A3E0`), Target `yes` (`#2E7D32`), Target `no` (`#757575`).
* Save `.pbix` (`Ctrl + S`) and export all pages as PDF (**File → Export → Export to PDF**) to `powerbi/bank_marketing_dashboard.pdf`.
