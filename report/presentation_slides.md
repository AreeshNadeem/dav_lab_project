# Presentation Script & Speaker Notes (10–12 Minute Viva)
**File:** [`presentation_slides.pptx`](presentation_slides.pptx) (10 Widescreen Slides with Embedded Charts)

---

### Slide 1: Title Slide (0:00 – 0:45)
* **Talking Points:** Introduce project title, dataset (`41,176` cleaned real, `41,176` synthetic, `82,352` combined), and toolchain (`Python 3.10.0` + `SDV 2.2.0` + `Power BI Desktop 2.160.776.0`).

### Slide 2: Dataset & Preprocessing Audit (0:45 – 2:00)
* **Visual:** `boxplots_before_outliers.png`
* **Talking Points:** Raw `41,188 × 21` untouched; `12` exact duplicates dropped; dots replaced with `_`; `'unknown'` retained across `10,698` rows because financial non-disclosure is informative; `campaign` capped at `6` (`2,406` rows) while valid `duration` (`<= 4,918s`) and `pdays = 999` sentinel kept.

### Slide 3: Fixing Notebook 02 Synthetic Generation (2:00 – 3:45)
* **Visual:** `real_vs_synthetic_preview.png`
* **Talking Points:** Explain the critical flaw we caught and fixed: naive single-table `GaussianCopula` smeared `pdays = 999` into `25,389` invalid `28–998` values, caused `3,902+` `previous`/`poutcome` contradictions, and collapsed bimodal `euribor3m` to `2.70%`. Testing `gaussian_kde` hit `9.65 GiB` memory limits on `35,989` rows and `TVAE` collapsed `y = yes` to `5.89%`. Switching to **6-stratum conditional `GaussianCopula`** (`y` × `previously_contacted` × `euribor3m >= 2.5%` regime) produced **0 contradictions** and **0 exact duplicates**.

### Slide 4: Quality & Privacy Evaluation (3:45 – 5:15)
* **Visuals:** `correlation_matrices_and_difference.png`, `privacy_dcr_distribution.png`
* **Talking Points:** Correlation `MAE = 0.0349` (`emp_var_rate` vs `euribor3m` `r = 0.972` vs `0.953`). `11/13` categorical columns pass $\chi^2$ (`p > 0.05`). Privacy check: **0 exact duplicates (`0.00%`)**, mean DCR = `0.2080`. Honestly note stepped macro KS (`euribor3m = 0.2868`).

### Slide 5: Scenarios 1 & 2 Side-by-Side (5:15 – 6:30)
* **Visuals:** `scenario1_bivariate_analysis.png`, `scenario2_bivariate_analysis.png`
* **Talking Points:** Identical scales and bins verify behavioral fidelity: duration median gap (`449s/164s` vs `455s/176s`), contact fatigue (`13.04% -> 8.70%` vs `13.20% -> 8.66%`), `poutcome = success` (`65.11%` vs `64.33%`), `student` (`31.43%` vs `30.43%`), and honest moderation on `60+` (`39.60%` vs `32.37%`).

### Slide 6: Scenario 3 Combined & OLS Slopes (6:30 – 7:45)
* **Visuals:** `three_way_fitted_relationship.png`, `scenario3_violin_plots.png`
* **Talking Points:** `82,352` rows preserve behavioral means (ANOVA `p > 0.39` on `age`, `duration`, `campaign`, `pdays`) with `0` new extremes; stepped macro variances widen slightly (`cons_conf_idx +26.33%`). OLS slopes (`0.881`, `0.932`, `0.906`) align cleanly.

### Slide 7: Advanced Analysis (7:45 – 9:00)
* **Visuals:** `advanced_pca_projection.png`, `advanced_clustering_comparison.png`, `advanced_feature_importance.png`
* **Talking Points:** Cohen's `|d| <= 0.156` across all 10 numeric features; PCA explains `52.54%` (`38.94% + 13.60%`); centroid-aligned K-Means Silhouette `0.4285` vs `0.4113` with cluster sizes matching within `0.04%`; Random Forest rank correlation $\rho = 0.8667$ (honestly noting macro vs `duration` split shift).

### Slide 8: Power BI Architecture & DAX (9:00 – 10:15)
* **Talking Points:** Walkthrough of `combined.csv` data model, `Record_ID`, chronological sort columns, histogram bins, `12` DAX measures, and 4 synchronized report pages.

### Slide 9 & 10: Critical Conclusions & Live Demo (10:15 – 12:00)
* **Talking Points:** Honest verdict on when synthetic data can/cannot replace real data, then transition to live Power BI Desktop demo.
