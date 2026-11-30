# Power BI Dashboard Setup & DAX Measures Guide

This document provides complete instructions for building the Power BI dashboard for the **Bank Marketing Real vs. Synthetic Comparative Analysis** project (Member 3 component).

---

## 1. Data Connection & Preparation

1. **Open Power BI Desktop**.
2. Click **Get Data** $\rightarrow$ **Text/CSV**.
3. Select `data/combined/combined.csv` from the repository root:
   - Path: `c:\Users\DELL\Desktop\dav_lab_project\data\combined\combined.csv`
4. In the preview window, confirm delimiter is **Comma (`,`)** and encoding is **UTF-8**.
5. Click **Transform Data** (Power Query Editor):
   - Verify column data types:
     - Numeric columns: `age`, `duration`, `campaign`, `pdays`, `previous`, `emp_var_rate`, `cons_price_idx`, `cons_conf_idx`, `euribor3m`, `nr_employed`, `duration_min` $\rightarrow$ **Decimal Number** or **Whole Number**.
     - Categorical columns: `job`, `marital`, `education`, `default`, `housing`, `loan`, `contact`, `month`, `day_of_week`, `poutcome`, `y`, `age_group`, `previously_contacted`, `Data_Source` $\rightarrow$ **Text**.
   - Confirm table name is `combined` (or rename it to `CombinedData`).
6. Click **Close & Apply**.

---

## 2. Mandatory DAX Measures (6+ Core Metrics)

Create a dedicated measures table or add these measures directly to the `combined` table. 
To create a measures table: **Home** $\rightarrow$ **Enter Data** $\rightarrow$ Name it `_Measures` $\rightarrow$ Click **Load**.

### Measure 1: Total Record Count
```dax
Record Count = COUNTROWS('combined')
```

### Measure 2: Mean Call Duration (Seconds)
```dax
Mean Duration = AVERAGE('combined'[duration])
```

### Measure 3: Median Call Duration (Seconds)
```dax
Median Duration = MEDIAN('combined'[duration])
```

### Measure 4: Duration Standard Deviation
```dax
StdDev Duration = STDEV.P('combined'[duration])
```

### Measure 5: Duration Variance
```dax
Var Duration = VAR.P('combined'[duration])
```

### Measure 6: Min & Max Duration
```dax
Min Duration = MIN('combined'[duration])
```
```dax
Max Duration = MAX('combined'[duration])
```

### Measure 7: Term Deposit Subscription Rate (%)
```dax
Subscription Rate (%) = 
DIVIDE(
    CALCULATE(COUNTROWS('combined'), 'combined'[y] = "yes"),
    COUNTROWS('combined'),
    0
) * 100
```

### Measure 8: Mean 3-Month Euribor Rate
```dax
Mean Euribor3m = AVERAGE('combined'[euribor3m])
```

### Measure 9: Mean Client Age
```dax
Mean Age = AVERAGE('combined'[age])
```

### Measure 10: Previous Contact Rate (%)
```dax
Previous Contact Rate (%) = 
DIVIDE(
    CALCULATE(COUNTROWS('combined'), 'combined'[previously_contacted] = "yes"),
    COUNTROWS('combined'),
    0
) * 100
```

---

## 3. Power BI Multi-Page Dashboard Architecture

Build 4 interactive dashboard pages matching the project rubric:

### Page 1: Scenario 1 — Real Data Analysis
* **Page Filter:** Set visual-level or page-level filter: `Data_Source` = `"Real"`.
* **KPI Cards (Top Banner):**
  - Card 1: `Record Count` (41,176)
  - Card 2: `Subscription Rate (%)` (11.27%)
  - Card 3: `Mean Duration` (258.3 sec / 4.31 min)
  - Card 4: `Mean Euribor3m` (3.62%)
* **Visual 1 (Donut Chart):** Subscription target `y` distribution (`yes` vs `no`).
* **Visual 2 (Clustered Column Chart):** Subscription rate by `job` category.
* **Visual 3 (Line / Area Chart):** Monthly trend of campaign volume and success rate (`month`).
* **Visual 4 (Scatter Plot):** `duration` vs `campaign` colored by `y`.
* **Visual 5 (Histogram / Clustered Bar):** Client count across `age_group`.
* **Slicers:** `job`, `education`, `marital`, `month`.

### Page 2: Scenario 2 — Synthetic Data Analysis
* **Page Filter:** Set visual-level or page-level filter: `Data_Source` = `"Synthetic"`.
* **KPI Cards (Top Banner):**
  - Card 1: `Record Count` (41,176)
  - Card 2: `Subscription Rate (%)` (11.02%)
  - Card 3: `Mean Duration` (256.4 sec / 4.27 min)
  - Card 4: `Mean Euribor3m` (3.63%)
* **Visuals 1 to 5:** Exact identical layout, visual types, axis scales, and formatting as Page 1.
* **Callout Box / Text Card:** Notes confirming synthetic fidelity (preservation of key trends like student/retired subscription peaks and economic correlation).
* **Slicers:** Identical slicers as Page 1 (`job`, `education`, `marital`, `month`).

### Page 3: Scenario 3 — Combined Data Analysis
* **Page Filter:** None (all 82,352 rows included).
* **KPI Cards (Top Banner):**
  - Card 1: `Record Count` (82,352)
  - Card 2: `Subscription Rate (%)` (11.14%)
  - Card 3: `Mean Duration` (257.3 sec)
  - Card 4: `Mean Age` (40.0 yrs)
* **Visual 1 (Stacked Column Chart):** Subscription counts by `age_group` with `Data_Source` in Legend.
* **Visual 2 (Grouped Bar Chart):** Average `duration` by `job` grouped by `Data_Source`.
* **Visual 3 (Line Chart):** Subscription Rate across `education` levels comparing Real vs Synthetic.
* **Visual 4 (Table / Matrix Visual):** Macroeconomic indicator averages (`euribor3m`, `emp_var_rate`, `cons_price_idx`) broken down by `Data_Source`.
* **Slicers:** `Data_Source` (buttons: All, Real, Synthetic), `poutcome`, `contact`.

### Page 4: Comparative Dashboard (Side-by-Side Evaluation)
* **Purpose:** Direct comparison visual pane.
* **Visual 1 (Small Multiples / 100% Stacked Bar):** Job proportion comparison:
  - Axis: `job`
  - Legend: `Data_Source`
  - Value: `Record Count`
* **Visual 2 (Clustered Column Chart):** Subscription Rate (%) side-by-side (`Real` vs `Synthetic`) across `month` or `education`.
* **Visual 3 (Matrix / Table Visual - Statistical Summary):**
  - Rows: Attributes (`age`, `duration`, `euribor3m`, `campaign`, `emp_var_rate`)
  - Columns: `Data_Source`
  - Values: `Mean`, `Median`, `StdDev`, `Min`, `Max`
* **Visual 4 (Key Takeaways / Card Callouts):**
  - Synthetic Fidelity Score: KS Test mean $D = 0.024$
  - Target Distribution Match: $\Delta = 0.25\%$
  - Privacy Safety: 0 exact row matches ($100\%$ privacy preservation)

---

## 4. Theme & Styling Best Practices

* **Palette:** Consistent palette across pages:
  - Real Data: Portuguese Navy Blue (`#1B365D` or `#004B87`)
  - Synthetic Data: Bright Teal / Cyan (`#00A3E0` or `#2E86AB`)
  - Combined / Target Yes: Forest Green (`#2E7D32` or `#4CAF50`)
  - Target No: Slate Grey (`#757575`)
* **Interactivity:** Ensure cross-filtering and drill-through are enabled between charts and slicers.
* **Exporting:** To submit, save as `powerbi/bank_marketing_dashboard.pbix` in the repository.
