# Real vs. Synthetic Data: Comparative Analysis and Visualization
**Final Lab Project Report — BS Data Analysis & Visualization (DAV)**

---

## Title Page

* **Project Title:** Real vs. Synthetic Data: Comparative Analysis and Visualization of Bank Telemarketing Campaigns
* **Course:** Data Analysis & Visualization (BS) — Semester Final Lab Project (100 Marks)
* **Dataset:** UCI Bank Marketing (Additional) Dataset (`bank-additional-full.csv`, Moro, Cortez & Rita, 2014)
* **Tools & Versions:** Python `3.10.0` (`pandas 2.3.3`, `numpy 2.2.6`, `scipy 1.15.3`, `scikit-learn 1.7.2`, `matplotlib 3.10.9`, `seaborn 0.13.2`, `sdv 2.2.0`) & Microsoft Power BI Desktop (`2.160.776.0`)
* **Repository:** `https://github.com/AreeshNadeem/dav_lab_project`

---

## Abstract

Financial institutions rely heavily on predictive analytics and business intelligence dashboards to optimize customer outreach, yet strict data privacy rules limit raw customer data sharing. Synthetic tabular data offers a privacy-preserving alternative only if it faithfully reproduces real-world statistical distributions, multivariate dependencies, domain invariants, and analytical conclusions without memorizing sensitive records.

In this study, we evaluate a real-world benchmark of **41,176 cleaned outbound phone marketing records** from the UCI Bank Marketing dataset against a **41,176-row synthetic twin** generated via a **6-stratum conditional Gaussian Copula synthesizer (SDV 2.2.0)** and an **82,352-row pooled Combined dataset**. Earlier single-table synthesis exposed critical failure modes—specifically smearing the `pdays = 999` sentinel code into `25,389` invalid intermediate day values (`28–998`), producing thousands of `previous`/`poutcome` logical contradictions, collapsing bimodal `euribor3m` from `3.62%` to `2.70%`, and attenuating `poutcome = success` conversion from `65.11%` to `17.18%`. By separating `previously_contacted` history invariants and stratifying across `(y, previously_contacted, euribor3m_regime)`, our improved generator eliminates **100% of logical contradictions (`0` invalid rows)**, achieves **zero exact duplicate rows (`0.00%`, mean DCR `= 0.2080`)**, preserves pairwise correlations with **MAE `= 0.0349`** (`emp_var_rate` vs `euribor3m`: `r = 0.972` real vs `0.953` synthetic), aligns K-Means clustering (**Silhouette `0.4285` vs `0.4113`**), and achieves **Random Forest feature-importance rank correlation $\rho = 0.8667$**. Nevertheless, honest evaluation reveals persistent Beta-marginal smoothing on discrete stepped macroeconomic indicators (`euribor3m KS = 0.2868`) and tail compression on call `duration` (`max 2,597s` synthetic vs `4,918s` real). We conclude that synthetic data is strongly effective for exploratory visualization, dashboard prototyping, and initial model ranking, while real data remains indispensable for exact macroeconomic step modeling and high-stakes production underwriting.

---

## 1. Introduction & Background

Direct telemarketing remains a major customer-acquisition channel in retail banking, yet campaign efficiency hinges on balancing outreach intensity against customer fatigue and macroeconomic cycles. Analyzing historical call logs (`age`, `job`, `duration`, `campaign`, `poutcome`, `euribor3m`, `y`) enables banks to target likely term-deposit subscribers (`y = yes`). However, client financial disclosures (`default`, `housing`, `loan`) fall under strict confidentiality constraints.

Synthetic Data Generation (SDG) addresses this challenge by fitting statistical or generative models to cleaned empirical data and sampling artificial records that mirror population behavior without exposing real individuals. This project implements a complete, reproducible Python + Power BI comparative pipeline across **Real (`N = 41,176`)**, **Synthetic (`N = 41,176`)**, and **Combined (`N = 82,352`)** scenarios.

---

## 2. Dataset Description & Preprocessing

### 2.1 Dataset Selection & Verification
We selected the **UCI Bank Marketing (`bank-additional-full.csv`)** dataset (Moro, Cortez & Rita, 2014; `https://archive.ics.uci.edu/dataset/222/bank+marketing`). The untouched raw file (`data/original/bank-additional-full.csv`) contains **`41,188` records** and **`21` original columns** (`10` numeric, `11` categorical), exceeding every project minimum (`>= 3,000` rows, `>= 10` attributes, `>= 6` numeric, `>= 4` categorical). Full column definitions and the five analytical questions are documented in [`dataset_documentation.md`](dataset_documentation.md).

### 2.2 Preprocessing Pipeline & Audit Log
All cleaning was performed in [`01_exploration_preprocessing.ipynb`](../notebooks/01_exploration_preprocessing.ipynb) using portable repository-relative paths, producing [`cleaned_real.csv`](../data/cleaned/cleaned_real.csv) (`41,176 × 24`) and [`preprocessing_log.csv`](../data/cleaned/preprocessing_log.csv):

| Step | Action Taken | Rows Affected | Justification |
|---|---|---:|---|
| **Duplicates** | Dropped exact duplicate rows | `12` | Exact duplicates add zero information and bias counts |
| **Names & Labels** | Replaced `.` with `_` in headers/labels; lowercased & trimmed text | `41,176` | Dots break Power BI DAX and SDV naming rules |
| **Unknown Labels** | Retained `'unknown'` as an explicit category (`0` true NaNs) | `10,698` | Non-disclosure (e.g., `20.87%` in `default`) is informative; mode imputation invents data |
| **Data Types** | Converted 11 text columns to `category` dtype | `41,176` | Accurate schema for analysis and SDV synthesis |
| **Outliers (IQR)** | Capped `campaign` at upper IQR fence (`6`) | `2,406` | Rare extremes up to `56` calls distort distributions; capping preserves rows |
| **Outliers Kept** | Retained `duration`, `age`, `pdays=999`, `previous`, macro indices | `0` | Long calls (`<= 4,918s`) and ages (`<= 98`) are genuine; `999` is a sentinel code |
| **Derived Features** | Engineered `age_group`, `previously_contacted`, `duration_min` | `41,176` | Domain banding and flags recomputed deterministically after synthesis |

![Figure 1: Boxplots of Real Numeric Features Before Outlier Capping](../figures/real/boxplots_before_outliers.png)
*Figure 1: IQR outlier screening across all 10 original numeric columns in the real dataset (`campaign` capped at 6; genuine `duration` and `age` tails preserved; `pdays = 999` identified as a sentinel code).*

---

## 3. Synthetic Data Generation Methodology

### 3.1 Failure Analysis of Naive Synthesis & Method Comparison
In [`02_synthetic_generation.ipynb`](../notebooks/02_synthetic_generation.ipynb), we benchmarked multiple generative designs (`SEED = 42`) and identified why naive single-table synthesis failed:

1. **Naive Single-Table `GaussianCopula(default_distribution='beta')`:** Treating `pdays = 999` as a continuous variable smeared the spike into **`25,389` invalid intermediate rows (`28–998`)**, inflated `previously_contacted = yes` from `3.68%` to `61.66%`, created **`3,902` rows where `previous == 0` yet `poutcome != 'nonexistent'`** (plus `3,776` rows with `previous > 0` yet `poutcome == 'nonexistent'`), collapsed bimodal `euribor3m` from `3.62` down to `2.70`, weakened `emp_var_rate` vs `euribor3m` correlation (`0.972` $\rightarrow$ `0.714`), and attenuated `student` (`31.43%` $\rightarrow$ `12.63%`) and `poutcome = success` (`65.11%` $\rightarrow$ `17.18%`) conversion rates.
2. **`default_distribution='gaussian_kde'`:** Failed on large strata (`N = 35,989`) due to `copulas.univariate.gaussian_kde` allocating an $O(N^2)$ `9.65 GiB` matrix during CDF transformation.
3. **`TVAESynthesizer` (`50` epochs):** Improved `euribor3m` (`3.52`) and macro correlation (`0.889`), but suffered minority-class mode collapse—halving target subscription `y = yes` from `11.27%` to `5.89%` and inflating `student` conversion to `87.50%`.

### 3.2 Final 6-Stratum Conditional SDV Gaussian Copula Design
To preserve both **domain invariants** and **macroeconomic/target dependencies**, we partitioned the cleaned dataset into **6 homogeneous strata**:
- For never-recently-contacted clients (`previously_contacted == 'no'`, `pdays = 999`), we split by target `y` (`yes`/`no`) and macroeconomic interest-rate regime (`euribor3m >= 2.5%` 2008 high-rate era vs `< 2.5%` 2009–2010 low-rate era): `no_no_high` (`26,311`), `no_no_low` (`9,678`), `yes_no_low` (`2,336`), and `yes_no_high` (`1,336`). Inside `pdays = 999`, we preserved the empirical distinction between `previous == 0` (`poutcome = 'nonexistent'`, `35,551` real rows) and `previous >= 1` (`poutcome = 'failure'`, `4,110` real rows).
- For recently contacted clients (`previously_contacted == 'yes'`, `pdays` in `0–27`, `previous >= 1`, `poutcome` in `{'failure', 'success'}`), we modeled `yes_yes_all` (`967`) and `no_yes_all` (`548`).

Each stratum was fit with `sdv.single_table.GaussianCopulaSynthesizer(default_distribution='beta', enforce_min_max_values=True, enforce_rounding=True)` using `SEED = 42`, sampled 1:1 (`41,176` total rows), post-checked for exact invariant compliance, and tagged alongside Real rows into [`combined.csv`](../data/combined/combined.csv) (`82,352 × 25`).

![Figure 2: Real vs. Improved Synthetic Distribution Preview](../figures/synthetic/real_vs_synthetic_preview.png)
*Figure 2: Preview comparison showing tight alignment on `age`, `duration`, bimodal `euribor3m`, and `poutcome` proportions after 6-stratum conditional synthesis.*

---

## 4. Synthetic Data Quality & Privacy Evaluation

Evaluated systematically in [`03_quality_evaluation.ipynb`](../notebooks/03_quality_evaluation.ipynb):

### 4.1 Descriptive Statistics & Goodness-of-Fit
Table 1 compares all 11 numeric attributes alongside two-sample Kolmogorov–Smirnov (KS) tests and normalized Wasserstein distances:

| Feature | Real Mean | Synth Mean | Mean Err (%) | Real Std | Synth Std | KS Stat | Norm Wasserstein |
|---|---:|---:|---:|---:|---:|---:|---:|
| `age` | `40.02` | `40.04` | `+0.04%` | `10.42` | `10.16` | `0.0490` | `0.0808` |
| `duration` | `258.32` | `259.81` | `+0.58%` | `259.31` | `238.28` | `0.0414` | `0.0616` |
| `campaign` | `2.28` | `2.27` | `-0.35%` | `1.55` | `1.54` | `0.0027` | `0.0050` |
| `pdays` | `962.46` | `962.46` | `0.00%` | `186.94` | `186.95` | `0.0038` | `0.0001` |
| `previous` | `0.17` | `0.17` | `-1.16%` | `0.49` | `0.48` | `0.0022` | `0.0099` |
| `emp_var_rate` | `0.08` | `0.03` | `-68.36%` | `1.57` | `1.66` | `0.1130` | `0.0881` |
| `cons_price_idx` | `93.58` | `93.48` | `-0.11%` | `0.58` | `0.69` | `0.2085` | `0.3423` |
| `cons_conf_idx` | `-40.50` | `-40.79` | `-0.70%` | `4.63` | `5.71` | `0.2323` | `0.3622` |
| `euribor3m` | `3.62` | `3.57` | `-1.30%` | `1.73` | `1.70` | `0.2868` | `0.0612` |
| `nr_employed` | `5167.03` | `5161.18` | `-0.11%` | `72.25` | `73.07` | `0.2663` | `0.0895` |

* **Categorical Chi-Square Goodness-of-Fit ($\chi^2$):** **11 of 13** categorical features pass statistical equivalence (`p > 0.05`): `y` (`p = 1.000`), `previously_contacted` (`p = 1.000`), `contact` (`p = 0.9185`), `default` (`p = 0.8444`), `loan` (`p = 0.7729`), `marital` (`p = 0.6255`), `poutcome` (`p = 0.6426`), `day_of_week` (`p = 0.5699`), `job` (`p = 0.5607`), `education` (`p = 0.1278`), and `month` (`p = 0.1013`). Only `housing` (`p = 0.0086`) and derived `age_group` (`p < 0.0001`) exhibit minor deviations at $N = 41,176$.

![Figure 3: Numerical KDE Distribution Overlays (Real vs. Synthetic)](../figures/comparative/numerical_kde_overlays.png)
*Figure 3: KDE overlays highlighting tight behavioral fits (`age`, `duration`, `campaign`) alongside continuous Beta smoothing over discrete macroeconomic campaign-wave spikes (`euribor3m`, `cons_price_idx`, `nr_employed`).*

![Figure 4: Categorical Proportions Comparison (Real vs. Synthetic)](../figures/comparative/categorical_proportions_comparison.png)
*Figure 4: Side-by-side category percentages confirming faithful demographic, channel, seasonal, and outcome balance.*

### 4.2 Correlation Preservation & Privacy (DCR)
* **Correlation Matrix Similarity:** Pairwise correlation MAE across all 11 numeric attributes is **`0.0349`** (max pairwise discrepancy `= 0.2020`, Frobenius norm `= 0.6353`).
* **Privacy & Novelty Audit:** Cross-matching all 24 columns yielded **0 exact duplicate rows (`0.0000%`)** out of `41,176` records. In MinMax-normalized space `[0, 1]`, Mean Synthetic-to-Real Distance to Closest Record (DCR) is **`0.2080`** (median `= 0.1973`, min `= 0.0083 > 0`), safely above the Real-to-Real baseline mean (`0.0120`).

![Figure 5: Correlation Matrices and Absolute Difference Heatmap](../figures/comparative/correlation_matrices_and_difference.png)
*Figure 5: Side-by-side correlation heatmaps and absolute difference matrix (`MAE = 0.0349`).*

![Figure 6: Distance to Closest Record (DCR) Privacy Distribution](../figures/comparative/privacy_dcr_distribution.png)
*Figure 6: Synthetic-to-Real DCR distribution vs. Real-to-Real empirical baseline (`0` exact matches).*

---

## 5. The Three Analysis Scenarios

### 5.1 Scenario 1: Real Dataset (`41,176` rows, [`04_scenario1_real.ipynb`](../notebooks/04_scenario1_real.ipynb))
1. **Call Duration Dominance:** Subscribers average `553.3s` (median `449.0s`) vs `220.9s` (median `164.0s`) for non-subscribers.
2. **Contact Fatigue:** Subscription drops from `13.04%` (1st contact) to `11.46%` (2nd) and `8.70%` (`3+` contacts).
3. **Prior Success Multiplier:** `poutcome = success` converts at `65.11%` vs `14.23%` (`failure`) and `8.83%` (`nonexistent`).
4. **Macroeconomic Regime Effect:** Subscribers were reached at mean `euribor3m = 2.12%` vs `3.81%` for non-subscribers.
5. **Demographic Peaks:** Students (`31.43%`) and retired clients (`25.26%`) convert highest; age `60+` reaches `39.60%` and `<30` reaches `16.27%`, compared to `9.60%` (`30–44`) and `9.18%` (`45–59`).

![Figure 7: Scenario 1 (Real) Bivariate Drivers of Term Deposit Subscription](../figures/real/scenario1_bivariate_analysis.png)
*Figure 7: Key bivariate conversion drivers in the cleaned real dataset.*

### 5.2 Scenario 2: Synthetic Dataset (`41,176` rows, [`05_scenario2_synthetic.ipynb`](../notebooks/05_scenario2_synthetic.ipynb))
Using identical bin widths, visual encodings, and axis scales:
1. **Duration Gap:** Synthetic subscribers record median `455.0s` (mean `558.9s`) vs `176.0s` (mean `221.8s`) for non-subscribers.
2. **Contact Fatigue:** Conversion declines identically across buckets: `13.20%` (1st), `11.22%` (2nd), `8.66%` (`3+`).
3. **Prior Outcome Retention:** `poutcome = success` converts at `64.33%`, `failure` at `14.26%`, `nonexistent` at `8.83%`, with `0` contradictory records.
4. **Rate Sensitivity:** Synthetic subscribers exhibit mean `euribor3m = 2.11%` vs `3.76%` for non-subscribers.
5. **Demographics:** Students convert at `30.43%` and retirees at `26.39%`, though the extreme `60+` age tail moderates slightly (`32.37%` vs `39.60%` real).

![Figure 8: Scenario 2 (Synthetic) Bivariate Drivers Using Identical Scales](../figures/synthetic/scenario2_bivariate_analysis.png)
*Figure 8: Scenario 2 synthetic bivariate patterns matching Scenario 1 scale settings.*

### 5.3 Scenario 3: Combined Dataset (`82,352` rows, [`06_scenario3_combined.ipynb`](../notebooks/06_scenario3_combined.ipynb))
Pooling Real and Synthetic with `Data_Source`:
1. **Behavioral Mean Stability:** Combined `age = 40.03` (One-Way ANOVA `F = 0.05, p = 0.818`), `duration = 259.06s` (`F = 0.74, p = 0.390`), `campaign = 2.27` (`F = 0.51, p = 0.473`), `pdays = 962.46` (`F = 0.00, p = 0.999`).
2. **Strict Outlier Containment:** Zero new `[min, max]` extremes across all 11 numeric variables. Behavioral variances stay tight (`age -2.51%`, `campaign -0.62%`), while Beta macro smoothing increases `cons_price_idx` (`+21.87%`, Levene `p < 0.001`) and `cons_conf_idx` (`+26.33%`, Levene `p < 0.001`) variance.
3. **Covariance Stability:** Combined `emp_var_rate` vs `euribor3m` correlation is `r = 0.961` (`0.972` real, `0.953` synthetic).
4. **Balanced Slicing:** Exact `11.27%` target balance and `~50/50` split across categories enable clean `Data_Source` filtering in Power BI.
5. **Augmentation Trade-off:** Pooling doubles subgroup counts for sparse visual slices without behavioral shift, while blending stepped real macro waves with smooth synthetic curves.

![Figure 9: Scenario 3 Combined Violin & Dispersion Comparison by Data_Source](../figures/combined/scenario3_violin_plots.png)
*Figure 9: Violin distributions comparing Real and Synthetic density shapes across numeric features.*

---

## 6. Three-Way Comparative Analysis

Synthesized in [`07_comparative_analysis.ipynb`](../notebooks/07_comparative_analysis.ipynb):

| Feature | Real Mean | Synth Mean | Comb Mean | Real Std | Synth Std | Comb Std |
|---|---:|---:|---:|---:|---:|---:|
| `age` | `40.02` | `40.04` | `40.03` | `10.42` | `10.16` | `10.29` |
| `duration` | `258.32` | `259.81` | `259.06` | `259.31` | `238.28` | `249.01` |
| `campaign` | `2.28` | `2.27` | `2.27` | `1.55` | `1.54` | `1.55` |
| `pdays` | `962.46` | `962.46` | `962.46` | `186.94` | `186.95` | `186.94` |
| `euribor3m` | `3.62` | `3.57` | `3.60` | `1.73` | `1.70` | `1.72` |
| `nr_employed` | `5167.03` | `5161.18` | `5164.11` | `72.25` | `73.07` | `72.72` |

![Figure 10: Three-Way Fitted OLS Regression Comparison (Euribor vs. Employment Rate)](../figures/comparative/three_way_fitted_relationship.png)
*Figure 10: OLS slopes (`0.889` Real, `0.932` Synthetic, `0.900` Combined on 1,500-point sample; full-data slopes `0.881`, `0.932`, `0.906`).*

### Answers to the 7 Core Evaluation Questions
1. **Overall Similarity:** High behavioral, categorical (`11/13` pass $\chi^2$), correlation (`MAE = 0.0349`), and cluster (`Silhouette 0.4285 vs 0.4113`) fidelity, alongside honest step-smoothing differences on discrete macro indices.
2. **Most Different Numeric & Best Matching Categorical:** Numeric `euribor3m` differs most by KS (`0.2868`) due to Beta smoothing over stepped daily quotes (`duration` also truncates its right tail at `2,597s` vs `4,918s`); categorical `y` and `previously_contacted` match identically (`p = 1.000`), and among modeled categoricals `contact` (`p = 0.588`) and `default` (`p = 0.844`) / `poutcome` (`p = 0.643`) align closest.
3. **Correlations & Trends Preserved?** Yes (`MAE = 0.0349`, `emp_var_rate` vs `euribor3m` `r = 0.972` vs `0.953`, monthly trends `p = 0.101`, contact fatigue & `poutcome = success` multiplier intact).
4. **Effect of Combining:** Midpoint means (`age 40.03`, `duration 259.06s`), `0` new extremes, slight behavioral variance tightening, wider macro variance (`cons_conf_idx +26.33%`).
5. **Best Population Representative:** Scenario 1 (Real) remains authoritative ground truth; Scenario 2 provides a safe privacy proxy; Scenario 3 boosts statistical power for exploratory slicing.
6. **Method Limitations:** Beta smoothing over discrete macroeconomic waves (`KS 0.21–0.29`), extreme `duration` tail compression (`2,597s` vs `4,918s`), dependence on explicit domain stratification for `pdays=999`, and shifted tree feature weights (`euribor3m` vs `duration`).
7. **Can Synthetic Replace Real Data?** **Yes** for EDA, dashboard prototyping, privacy-safe sharing, and initial feature ranking ($\rho = 0.8667$). **No** for regulatory audits, macroeconomic step forecasting, or final production underwriting models.

---

## 7. Advanced Statistical & Machine Learning Analysis

Executed in [`08_advanced_analysis.ipynb`](../notebooks/08_advanced_analysis.ipynb):

1. **Hypothesis Testing & Effect Sizes:** Behavioral features show no significant t-test mean differences (`age p = 0.818`, `duration p = 0.390`, `campaign p = 0.473`, `pdays p = 0.999`, `previous p = 0.608`). Discrete macro variables show small p-values under $N = 41,176$, yet **Cohen's $|d| \le 0.156$ (`Negligible`) across all 10 numeric variables** (`cons_price_idx: -0.156`, `nr_employed: -0.081`, `euribor3m: -0.027`).
2. **Principal Component Analysis (PCA):** `PC1 = 38.94%` (macroeconomic axis: `euribor3m 0.490`, `emp_var_rate 0.488`, `nr_employed 0.470`) and `PC2 = 13.60%` (contact-history axis: `pdays 0.626`, `previous -0.471`), explaining **`52.54%` total variance** with tight 2D manifold overlap.
3. **Centroid-Aligned K-Means Clustering ($k = 3$):** Silhouette scores match closely (**`0.4285` Real vs `0.4113` Synthetic**), with aligned cluster proportions matching within `0.04%` (`Cluster 0: 29.14% vs 29.18%`, `Cluster 1: 67.12% vs 67.12%`, `Cluster 2: 3.74% vs 3.70%`).
4. **Random Forest Feature Importance:** Spearman importance rank correlation is **$\rho = 0.8667$**, though tree split weights shift from `duration` dominance in Real (`0.4452` Real vs `0.1967` Synthetic) toward `euribor3m` (`0.2899` Synthetic vs `0.1297` Real) and `cons_price_idx` (`0.1651` vs `0.0301`) due to regime stratification and synthetic duration tail compression.

![Figure 11: 2D PCA Projection Overlap (Real vs. Synthetic)](../figures/comparative/advanced_pca_projection.png)
*Figure 11: PCA 2D manifold projection (`52.54%` variance explained).*

![Figure 12: Centroid-Aligned K-Means Clustering Comparison](../figures/comparative/advanced_clustering_comparison.png)
*Figure 12: K-Means cluster topology and aligned cluster proportions (`Silhouette 0.4285 vs 0.4113`).*

![Figure 13: Random Forest Feature Importance Comparison](../figures/comparative/advanced_feature_importance.png)
*Figure 13: Gini feature importance comparison (`Spearman rho = 0.8667`).*

---

## 8. Power BI Dashboard & DAX Implementation

Built in Microsoft Power BI Desktop (`2.160.776.0`) using [`combined.csv`](../data/combined/combined.csv) (`82,352` rows) and documented in [`powerbi/dax_measures.md`](../powerbi/dax_measures.md), incorporating **12 DAX measures** (`Record Count`, `Mean/Median/StdDev/Variance/Min/Max Duration`, `Subscription Rate (%)`, `Mean Age`, `Mean Euribor3m`, `Mean Campaign Contacts`, `Previous Contact Rate (%)`) and 4 interactive pages (`Scenario 1 - Real`, `Scenario 2 - Synthetic`, `Scenario 3 - Combined`, `Comparison`).

> **[Insert Power BI Page Screenshots Here Before PDF Export]:**  
> After clicking **Home → Refresh** and polishing the 4 pages in Power BI Desktop, capture screenshots of:
> - *Figure 14a: Power BI Page 1 — Scenario 1 (Real)*  
> - *Figure 14b: Power BI Page 2 — Scenario 2 (Synthetic)*  
> - *Figure 14c: Power BI Page 3 — Scenario 3 (Combined)*  
> - *Figure 14d: Power BI Page 4 — Comparative Dashboard*  
> Export this complete report with Power BI screenshots to a 15–25 page PDF (Times New Roman / Arial 12 pt) alongside `powerbi/bank_marketing_dashboard.pdf`.

---

## 9. Conclusion

Replacing naive single-table Gaussian Copula generation with a domain-constrained, 6-stratum conditional Gaussian Copula resolved `pdays = 999` sentinel smearing (`25,389` invalid rows $\rightarrow$ `0`), eliminated all `previous`/`poutcome` contradictions, preserved key demographic and prior-success patterns (`student 30.43% vs 31.43%`, `poutcome = success 64.33% vs 65.11%`), maintained low correlation MAE (`0.0349`), matched K-Means clustering (`Silhouette 0.4113 vs 0.4285`), and guaranteed zero duplicate records (`0.00%`, mean DCR `= 0.2080`). Honest assessment confirms strong suitability for privacy-safe analytics and dashboard prototyping, while stepped macroeconomic distributions (`euribor3m KS = 0.2868`) and call-duration tail compression require real data validation for production forecasting.

---

## References

1. Moro, S., Cortez, P., & Rita, P. (2014). *A data-driven approach to predict the success of bank telemarketing.* Decision Support Systems, 62, 22–31.
2. Patki, N., Wedge, R., & Veeramachaneni, K. (2016). *The Synthetic Data Vault.* IEEE International Conference on Data Science and Advanced Analytics (DSAA), 399–410.
3. Sklar, A. (1959). *Fonctions de répartition à n dimensions et leurs marges.* Publ. Inst. Statist. Univ. Paris, 8, 229–231.
4. Breiman, L. (2001). *Random Forests.* Machine Learning, 45(1), 5–32.
5. Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Lawrence Erlbaum Associates.
