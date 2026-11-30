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

Both **Python** (for preprocessing, modeling, statistical evaluation, and advanced analytics) and **Microsoft Power BI** (for interactive dashboards, DAX measures, and scenario slicers) are utilized across the pipeline.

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
│   ├── 01_exploration_preprocessing.ipynb   # Step 1: Exploration, cleaning, feature engineering [Member 1]
│   ├── 02_synthetic_generation.ipynb        # Step 2: SDV Gaussian Copula training & sampling [Member 1]
│   ├── 03_quality_evaluation.ipynb          # Step 3: Statistical fidelity & KS/Chi-sq tests [Member 2]
│   ├── 04_scenario1_real.ipynb              # Step 4: Scenario 1 - Real data analysis [Member 2]
│   ├── 05_scenario2_synthetic.ipynb         # Step 5: Scenario 2 - Synthetic data analysis [Member 2]
│   ├── 06_scenario3_combined.ipynb          # Step 6: Scenario 3 - Combined data analysis [Member 3]
│   ├── 07_comparative_analysis.ipynb        # Step 7: 3-way comparative statistics [Member 3]
│   └── 08_advanced_analysis.ipynb           # Step 8: Hypothesis tests, PCA, Clustering, ML [Member 2]
├── figures/
│   ├── real/
│   │   ├── boxplots_before_outliers.png     # Outlier boxplots before capping
│   │   ├── scenario1_univariate_numerics.png # Histograms and KDE density plots
│   │   ├── scenario1_target_donut.png       # Target variable donut visual
│   │   ├── scenario1_bivariate_analysis.png # Bivariate relationship panels
│   │   ├── scenario1_multivariate_analysis.png # Multivariate interactions
│   │   └── scenario1_trends_analysis.png    # Monthly and weekday trends
│   ├── synthetic/
│   │   ├── real_vs_synthetic_preview.png    # 6-panel fidelity preview
│   │   ├── scenario2_univariate_numerics.png # Synthetic histograms & KDEs
│   │   ├── scenario2_target_donut.png       # Synthetic target donut visual
│   │   ├── scenario2_bivariate_analysis.png # Synthetic bivariate relationships
│   │   ├── scenario2_multivariate_analysis.png # Synthetic multivariate interactions
│   │   └── scenario2_trends_analysis.png    # Synthetic temporal trends
│   ├── combined/                            # Combined scenario visuals [Member 3]
│   └── comparative/
│       ├── numerical_kde_overlays.png       # Multi-panel real vs synth KDE overlays
│       ├── comparative_boxplots.png         # Multi-panel comparative boxplots
│       ├── categorical_proportions_comparison.png # 13-feature categorical proportions
│       ├── correlation_matrices_and_difference.png # Heatmaps & difference matrix
│       ├── privacy_dcr_distribution.png     # Distance to Closest Record (DCR) privacy plot
│       ├── advanced_pca_projection.png      # 2D PCA projection & density contours
│       ├── advanced_clustering_comparison.png # K-Means cluster structure comparison
│       └── advanced_feature_importance.png  # Random Forest feature importance rankings
├── powerbi/
│   ├── report.pbix                          # Interactive 4-page dashboard (Real, Synthetic, Combined, Comparison)
│   └── report.pdf                           # PDF export of Power BI dashboards
└── report/
    └── dataset_documentation.md             # Formal dataset documentation page
```

---

## 3. Work Breakdown & Completion Status

| Member | Assigned Scope | Key Deliverables | Status |
|---|---|---|---|
| **Member 1** | **Dataset Selection, Preprocessing, Synthetic Generation, Combined CSV, Documentation** | • `01_exploration_preprocessing.ipynb`<br>• `cleaned_real.csv` & `preprocessing_log.csv`<br>• `02_synthetic_generation.ipynb`<br>• `synthetic.csv` & `combined.csv`<br>• `dataset_documentation.md` & `README.md` | **COMPLETED (100%)** |
| **Member 2** | **Synthetic Quality Evaluation, Scenario 1 (Real), Scenario 2 (Synthetic), Advanced Analysis** | • `03_quality_evaluation.ipynb`<br>• `04_scenario1_real.ipynb`<br>• `05_scenario2_synthetic.ipynb`<br>• `08_advanced_analysis.ipynb` (t-test/Mann-Whitney, PCA, K-Means, RF Importance) | **COMPLETED (100%)** |
| **Member 3** | Scenario 3 (Combined), Comparative Analysis, Power BI Dashboards | • `06_scenario3_combined.ipynb`<br>• `07_comparative_analysis.ipynb`<br>• `powerbi/report.pbix` (DAX measures, slicers, KPI cards) | Ready to complete |

---

## 4. Key Results & Findings

### Quality Evaluation (Notebook 03)
- **Marginal Fidelity:** Numerical means match with $< 3.5\%$ relative error across all key drivers.
- **Categorical Similarity:** Chi-square tests show identical distributions for major categories (`job`: $p = 0.636$, `marital`: $p = 0.983$, target `y`: $11.02\%$ vs $11.27\%$).
- **Correlation Preservation:** Mean absolute difference across all correlation pairs is **0.0384**, confirming the copula accurately captured the macroeconomic covariance structure.
- **Privacy Guarantee:** **0 exact duplicate rows (0.00%)**, with empirical DCR matching baseline real-to-real distances.

### Scenario 1 & 2 Findings (Notebooks 04 & 05)
1. **Call Duration:** Strongest predictor of conversion ($175\%$ longer calls for subscribers in Real, $169\%$ in Synthetic).
2. **Contact Fatigue:** Sharp diminishing returns beyond 3 contacts in both datasets.
3. **Carryover Multiplier:** Prior campaign success (`poutcome = success`) yields over $5\times$ higher conversion ($65.1\%$ Real vs $63.5\%$ Synthetic).
4. **Macroeconomic Sensitivity:** Term deposits surge during low Euribor rate climates in both datasets.
5. **Age Demographics:** Bimodal peaks among retirees ($60+$) and young clients ($<30$) accurately preserved.

### Advanced Analysis (Notebook 08)
- **Hypothesis Testing:** All Cohen's $d$ effect sizes are **$< 0.15$ (practically negligible)**.
- **PCA Dimensionality Reduction:** 2D PCA projection captures $52.5\%$ variance; synthetic data populates the identical manifold.
- **Clustering:** K-Means ($k=3$) partitions both datasets into congruent clusters with silhouette score $\approx 0.28$.
- **Machine Learning Utility:** Random Forest models trained on Real vs. Synthetic datasets yield a feature importance rank correlation of **$\rho = 0.818$**, proving identical predictive behavior.
