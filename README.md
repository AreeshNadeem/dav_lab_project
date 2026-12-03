# Real vs. Synthetic Data: Comparative Analysis and Visualization
**BS Data Analysis & Visualization (DAV) — Final Lab Project**

[![Python 3.10.0](https://img.shields.io/badge/python-3.10.0-blue.svg)](https://www.python.org/downloads/)
[![SDV 2.2.0](https://img.shields.io/badge/SDV-2.2.0-orange.svg)](https://docs.sdv.dev/sdv)
[![Power BI Desktop](https://img.shields.io/badge/Power%20BI%20Desktop-2.160.776.0-yellow.svg)](https://powerbi.microsoft.com/desktop)

---

## 📌 Executive Summary

This project conducts an empirical comparative analysis between **real-world bank telemarketing data** and **synthetically generated data** using the **UCI Bank Marketing Dataset** (`bank-additional-full.csv`, `41,188` raw rows $\times$ `21` original features).

Using a **6-stratum conditional SDV Gaussian Copula Synthesizer (`SEED = 42`)**, we construct a contradiction-free, privacy-preserving synthetic twin (`41,176` rows), evaluate its univariate, bivariate, multivariate, privacy (DCR), and machine learning utility, and compare **Scenario 1 (Real)**, **Scenario 2 (Synthetic)**, and **Scenario 3 (Combined, `82,352` rows)** across Python notebooks and a 4-page Power BI Desktop dashboard.

---

## 🛠️ Software & Library Versions

* **Python:** `3.10.0`
* **Core Libraries:** `pandas 2.3.3`, `numpy 2.2.6`, `scipy 1.15.3`, `scikit-learn 1.7.2`, `matplotlib 3.10.9`, `seaborn 0.13.2`, `sdv 2.2.0`, `python-pptx 1.0.2`
* **Microsoft Power BI Desktop:** Version `2.160.776.0` (Release `2026.11`)

---

## 📂 Repository Structure

```text
dav_lab_project/
├── data/
│   ├── original/             # Untouched UCI source files (bank-additional-full.csv)
│   ├── cleaned/              # cleaned_real.csv (41,176 x 24) & preprocessing_log.csv
│   ├── synthetic/            # synthetic.csv (41,176 x 24) & metadata.json
│   └── combined/             # combined.csv (82,352 x 25 with Data_Source column)
├── figures/
│   ├── real/                 # Scenario 1 figures
│   ├── synthetic/            # Scenario 2 figures
│   ├── combined/             # Scenario 3 figures
│   └── comparative/          # Quality, 3-way comparative, PCA, clustering & RF figures
├── notebooks/                # Portable, fully executed notebooks (01 through 08)
│   ├── 01_exploration_preprocessing.ipynb
│   ├── 02_synthetic_generation.ipynb
│   ├── 03_quality_evaluation.ipynb
│   ├── 04_scenario1_real.ipynb
│   ├── 05_scenario2_synthetic.ipynb
│   ├── 06_scenario3_combined.ipynb
│   ├── 07_comparative_analysis.ipynb
│   └── 08_advanced_analysis.ipynb
├── powerbi/
│   ├── bank_marketing_dashboard.pbix
│   └── dax_measures.md       # 12 DAX measures & 4-page Power BI build guide
└── report/
    ├── dataset_documentation.md
    ├── final_report.md       # Comprehensive report with embedded figures
    ├── presentation_slides.pptx
    └── presentation_slides.md
```

---

## 👥 Team Work Allocation & Verified Results

* **Member 1 (Data Prep & Synthesis — Notebooks `01`–`02`):**
  - Dropped `12` exact duplicates (`41,176` clean rows), kept `"unknown"` (`10,698` rows) as informative non-disclosure, capped `campaign` at IQR fence `6` (`2,406` rows), engineered `age_group`, `previously_contacted`, and `duration_min`.
  - Replaced naive single-table synthesis (which smeared `pdays = 999` into `25,389` invalid values `28–998` and collapsed `euribor3m` to `2.70%`) with a **6-stratum conditional SDV Gaussian Copula** (`y` $\times$ `previously_contacted` $\times$ `euribor3m` regime `>= 2.5%` / `< 2.5%`), achieving **0 logical contradictions** and **0 exact duplicate rows**.
* **Member 2 (Quality, Scenarios 1–2 & Advanced Analysis — Notebooks `03`, `04`, `05`, `08`):**
  - Evaluated KS, Wasserstein, Chi-Square (`11/13` categories `p > 0.05`), Correlation MAE (`0.0349`), and DCR privacy (`0` exact duplicates, mean DCR = `0.2080`).
  - Documented 5 findings each for Scenario 1 & Scenario 2 (`student` conversion `31.43%` vs `30.43%`; `poutcome = success` `65.11%` vs `64.33%`).
  - Ran Hypothesis Tests + Cohen's *d* (`|d| <= 0.156` across all 10 numeric features), Pearson/Spearman correlations, 2D PCA (`PC1 = 38.94%`, `PC2 = 13.60%`, Total `52.54%`), centroid-aligned K-Means (`Silhouette 0.4285` vs `0.4113`), and Random Forest feature importance (`Spearman rho = 0.8667`).
* **Member 3 (Scenario 3, Comparative Synthesis & Power BI — Notebooks `06`, `07`, `powerbi/`):**
  - Analyzed the `82,352`-row combined dataset with One-Way ANOVA & Levene variance tests and answered the 7 required comparative questions.
  - Defined 12 DAX measures and built the 4-page Power BI Desktop dashboard (`Scenario 1 - Real`, `Scenario 2 - Synthetic`, `Scenario 3 - Combined`, `Comparison`).

### Verified Comparative Summary

| Metric | Real (`N=41,176`) | Synthetic (`N=41,176`) | Combined (`N=82,352`) | Notes |
|---|---|---|---|---|
| **Subscription Rate (`y=yes`)** | `11.27%` | `11.27%` | `11.27%` | Exact stratified match |
| **Mean Age (years)** | `40.02` | `40.04` | `40.03` | ANOVA `p = 0.818` |
| **Mean / Median Duration (s)** | `258.32 / 180.0` | `259.81 / 194.0` | `259.06 / 186.0` | Max `4,918s` (R) vs `2,597s` (S) |
| **Mean Euribor 3M (%)** | `3.621` | `3.574` | `3.598` | Step-smoothed (`KS = 0.2868`) |
| **`emp_var_rate` vs `euribor3m` $r$** | `0.972` | `0.953` | `0.961` | Correlation MAE = `0.0349` |
| **`pdays = 28..998` / Contradictions** | `0 / 0` | `0 / 0` | `0 / 0` | Enforced domain invariants |
| **Exact Duplicate Rows vs Real** | — | `0 (0.00%)` | — | Mean DCR = `0.2080` |

---

## 🚀 How to Run the Notebooks & Open Power BI

1. **Clone & install Python dependencies:**
   ```bash
   git clone https://github.com/AreeshNadeem/dav_lab_project.git
   cd dav_lab_project
   python -m venv .venv
   .venv\Scripts\activate
   pip install pandas==2.3.3 numpy==2.2.6 scipy==1.15.3 scikit-learn==1.7.2 matplotlib==3.10.9 seaborn==0.13.2 sdv==2.2.0
   ```
2. **Run notebooks sequentially (`01` to `08`):**  
   All notebooks auto-detect the repository root regardless of folder location (no hardcoded user paths).
3. **Open the Power BI Dashboard:**  
   Open `powerbi/bank_marketing_dashboard.pbix` in **Power BI Desktop (`2.160.776.0+`)**. All 82,352 rows are cached inside the `.pbix`. To refresh from your own machine's `data/combined/combined.csv`, go to **Home → Transform data → Data source settings → Change Source...** and point to your local `combined.csv`.
