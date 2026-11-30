# Real vs. Synthetic Data: Comparative Analysis and Visualization
**Course:** Data Analysis & Visualization (DAV Lab Project)  
**Dataset:** Bank Marketing (UCI Machine Learning Repository, Moro et al., 2014)  
**Target Variable:** `y` (Term Deposit Subscription: `yes` / `no`)  

---

## 1. Project Overview
This project evaluates the fidelity, statistical representation, and analytical utility of synthetic tabular data compared against real-world direct marketing data from a Portuguese banking institution. 

Using **SDV Gaussian Copula**, a synthetic replica of the cleaned real dataset was generated. Three distinct data scenarios are modeled and visualized:
1. **Scenario 1: Real Dataset** (`data/cleaned/cleaned_real.csv`, $N = 41,176$)
2. **Scenario 2: Synthetic Dataset** (`data/synthetic/synthetic.csv`, $N = 41,176$)
3. **Scenario 3: Combined Dataset** (`data/combined/combined.csv`, $N = 82,352$)

Both **Python** (for preprocessing, modeling, and statistical testing) and **Microsoft Power BI** (for interactive dashboards, DAX measures, and scenario slicers) are utilized across the pipeline.

---

## 2. Repository & File Organization
```
dav_lab_project/
├── data/
│   ├── original/
│   │   ├── bank-additional-full.csv         # Untouched raw dataset (41,188 rows, sep=';')
│   │   └── bank-additional-names.txt        # Official attribute definitions & metadata
│   ├── cleaned/
│   │   ├── cleaned_real.csv                 # Cleaned real dataset (41,176 rows, 24 columns)
│   │   └── preprocessing_log.csv            # Preprocessing audit log (7 logged decisions)
│   ├── synthetic/
│   │   ├── synthetic.csv                    # Generated synthetic dataset (41,176 rows, 24 cols)
│   │   ├── metadata.json                    # Exported SDV single-table metadata schema
│   │   └── generation_summary.json          # Synthesis runtime & parameter audit
│   └── combined/
│       └── combined.csv                     # Master appended dataset with Data_Source flag (82,352 rows)
├── notebooks/
│   ├── 01_exploration_preprocessing.ipynb   # Step 1: Exploration, cleaning, feature engineering
│   ├── 02_synthetic_generation.ipynb        # Step 2: SDV Gaussian Copula training & sampling
│   ├── 03_quality_evaluation.ipynb          # Step 3: Statistical fidelity & KS/Chi-sq tests (Member 2)
│   ├── 04_scenario1_real.ipynb              # Step 4: Scenario 1 - Real data analysis (Member 2)
│   ├── 05_scenario2_synthetic.ipynb         # Step 5: Scenario 2 - Synthetic data analysis (Member 2)
│   ├── 06_scenario3_combined.ipynb          # Step 6: Scenario 3 - Combined data analysis (Member 3)
│   ├── 07_comparative_analysis.ipynb        # Step 7: 3-way comparative statistics (Member 3)
│   └── 08_advanced_analysis.ipynb           # Step 8: Hypothesis tests, PCA, Clustering (Member 2)
├── figures/
│   ├── real/
│   │   └── boxplots_before_outliers.png     # Outlier boxplots before capping
│   ├── synthetic/
│   │   └── real_vs_synthetic_preview.png    # 6-panel fidelity comparison plot
│   ├── combined/                            # Combined scenario visuals
│   └── comparative/                         # Cross-scenario comparative charts
├── powerbi/
│   ├── report.pbix                          # Interactive 4-page dashboard (Real, Synthetic, Combined, Comparison)
│   └── report.pdf                           # PDF export of Power BI dashboards
└── report/
    └── dataset_documentation.md             # Formal dataset documentation page
```

---

## 3. Work Breakdown & Status

| Member | Assigned Scope | Key Deliverables | Status |
|---|---|---|---|
| **Member 1** | **Dataset Selection, Preprocessing, Synthetic Generation, Combined CSV, Documentation** | • `01_exploration_preprocessing.ipynb`<br>• `cleaned_real.csv` & `preprocessing_log.csv`<br>• `02_synthetic_generation.ipynb`<br>• `synthetic.csv` & `combined.csv`<br>• `dataset_documentation.md` & `README.md` | **COMPLETED (100%)** |
| **Member 2** | Synthetic Quality Evaluation, Scenarios 1 & 2 (Real & Synthetic), Advanced Analysis | • `03_quality_evaluation.ipynb`<br>• `04_scenario1_real.ipynb`<br>• `05_scenario2_synthetic.ipynb`<br>• `08_advanced_analysis.ipynb` (t-test/Mann-Whitney, PCA, K-Means) | Unblocked (Ready to start) |
| **Member 3** | Scenario 3 (Combined), Comparative Analysis, Power BI Dashboards | • `06_scenario3_combined.ipynb`<br>• `07_comparative_analysis.ipynb`<br>• `powerbi/report.pbix` (DAX measures, slicers, cards) | Unblocked (Ready to start) |

---

## 4. Environment & How to Run

### Requirements
- **Python Version:** 3.10+
- **Installed Packages:**
  ```bash
  pip install pandas numpy scipy scikit-learn matplotlib seaborn sdv
  ```
- **Power BI:** Microsoft Power BI Desktop

### Reproducing the Pipeline
1. **Run Notebook 01:**
   Opens `notebooks/01_exploration_preprocessing.ipynb`. Reads `data/original/bank-additional-full.csv`, drops 12 duplicates, standardizes column and category labels, handles `pdays=999` and `unknown`, caps `campaign` at 6, engineers `age_group`, `previously_contacted`, and `duration_min`, and exports `cleaned_real.csv`.
2. **Run Notebook 02:**
   Opens `notebooks/02_synthetic_generation.ipynb`. Detects metadata, trains `GaussianCopulaSynthesizer` (`SEED = 42`), samples 41,176 records, regenerates derived features via `add_derived()`, validates boundaries, and exports `synthetic.csv` and `combined.csv`.
3. **Downstream Handoff:**
   Members 2 and 3 now have all three clean, validated CSV files available in `data/cleaned/`, `data/synthetic/`, and `data/combined/`.

---

## 5. Dataset Summary

| Metric | Real (Cleaned) | Synthetic (SDV) | Combined |
|---|---|---|---|
| **Row Count** | 41,176 | 41,176 | 82,352 |
| **Column Count** | 24 | 24 | 25 (`Data_Source` added) |
| **Target Rate (`y = yes`)** | 11.27% | 11.02% | 11.14% |
| **Exact Duplicate Overlap** | N/A | 0 rows (0.00%) | N/A |
| **Missing / NaN Values** | 0 | 0 | 0 |
