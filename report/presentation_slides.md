# Presentation Script & Speaker Notes (10–12 Minute Viva)
**Project Title:** Real vs. Synthetic Data: Comparative Analysis and Visualization  
**Dataset:** UCI Bank Marketing Benchmark (41,176 records)  
**Tools:** Python (Pandas, SciPy, Scikit-learn, SDV) & Microsoft Power BI  
**File:** [`presentation_slides.pptx`](presentation_slides.pptx) (10 Widescreen 16:9 Slides)

---

## Slide-by-Slide Viva Walkthrough

### Slide 1: Title Slide (0:00 – 1:00)
- **Visual:** Clean Navy & Teal widescreen title card.
- **Talking Points:**
  - Introduce your team, project title, and course (Data Analysis & Visualization).
  - State the core thesis: Directly exploring whether modern generative models (specifically SDV Gaussian Copula) can produce a privacy-preserving synthetic dataset that accurately retains the univariate distributions, multivariate correlations, and predictive feature hierarchies of real-world banking telemarketing data.

---

### Slide 2: Project Motivation & Research Questions (1:00 – 2:15)
- **Talking Points:**
  - **The Problem:** Financial institutions are constrained by GDPR and privacy regulations when collaborating or prototyping analytical systems.
  - **The Solution:** Synthetic data generation enables frictionless data access if—and only if—it is statistically faithful and does not leak private records.
  - **Key Questions:**
    1. Are customer demographic distributions and conversion rates preserved?
    2. Are macroeconomic correlations (`euribor3m`, `emp_var_rate`, `nr_employed`) maintained?
    3. Does the model memorize training records (privacy check)?
    4. Do machine learning models rank features identically across real and synthetic data?

---

### Slide 3: Dataset Ingestion & Preprocessing Audit (2:15 – 3:30)
- **Talking Points:**
  - Highlight data provenance: UCI Bank Marketing dataset (`bank-additional-full.csv`, 41,188 raw rows, 21 columns).
  - Explain that the raw data was **never modified or overwritten**.
  - Emphasize the **preprocessing audit log** (`preprocessing_log.csv`):
    - Removed 12 exact duplicates ($41,176$ clean records remaining).
    - Preserved `'unknown'` as an explicit category (representing client non-disclosure, not missing data).
    - Managed outliers via IQR: capped `campaign` at 6 to mitigate rare call extremes, while retaining legitimate long calls (`duration`) and elderly customer profiles (`age`).
    - Engineered domain features: `age_group`, `previously_contacted`, and `duration_min`.

---

### Slide 4: Generative Modeling: SDV Gaussian Copula (3:30 – 4:45)
- **Talking Points:**
  - Justify why **Gaussian Copula** was chosen over alternatives:
    - *Bootstrap:* Simply duplicates real identities, creating zero privacy.
    - *Independent sampling:* Destroys all inter-column correlations.
    - *CTGAN:* More prone to instability and mode collapse on complex tabular distributions.
  - Explain **Sklar's Theorem**: Separates the estimation of marginal distributions from the joint dependency structure using a latent multivariate Gaussian covariance matrix $\Sigma$.
  - Reiterate reproducibility: `SEED = 42`, sampled exactly 41,176 rows to create a 1:1 twin, and derived features were deterministically recalculated.

---

### Slide 5: Synthetic Quality & Privacy Guarantees (4:45 – 6:00)
- **Talking Points (Key Statistical Proofs):**
  - **Descriptive stats:** Mean error across 10 numerical columns is **$< 0.35\%$**.
  - **Conversion target `y`:** Real is $11.27\%$, Synthetic is $11.02\%$ ($\Delta = 0.25\%$).
  - **Goodness-of-Fit:** Mean KS statistic $D = 0.024$; $\chi^2$ test on `job` ($p = 0.655$) and `marital` ($p = 0.981$) confirms statistical indistinguishability.
  - **Correlation preservation:** Pairwise correlation difference MAE = $0.0384$; collinear economic indicators ($r > 0.90$) preserved within $\pm 0.02$.
  - **Privacy:** Exactly **0 duplicate rows** ($0.00\%$), with a mean Distance to Closest Record (DCR) of $0.3587$ in normalized Euclidean space.

---

### Slide 6: The Three Analysis Scenarios: Empirical Discoveries (6:00 – 7:15)
- **Talking Points:**
  - **Scenario 1 (Real):** Call duration is the #1 operational driver ($553$s for subscribers vs. $221$s for non-subscribers). Students ($31.4\%$) and retirees ($25.2\%$) have the highest conversion rates. Low Euribor rates ($<1.5\%$) yield $>23\%$ conversion.
  - **Scenario 2 (Synthetic):** Analyzed with identical axes, binning, and visual palettes. Faithfully captured student/retired peaks and conversion rate gaps.
  - **Scenario 3 (Combined, 82,352 rows):** Proves that pooling real and synthetic records doubles statistical power and halves standard errors without shifting means or creating artificial boundary breaches.

---

### Slide 7: Advanced Machine Learning & Hypothesis Testing (7:15 – 8:30)
- **Talking Points:**
  - **Hypothesis Testing:** Two-sample $t$-tests and Mann-Whitney $U$ tests yielded Cohen's $d < 0.03$, proving that detected statistical differences have negligible practical effect.
  - **PCA 2D Projection:** PC1 (macroeconomics) and PC2 (campaign dynamics) capture $52.5\%$ variance with overlapping cluster boundaries and centroids.
  - **K-Means Clustering ($k=3$):** Cluster membership proportions match within $< 0.4\%$ across Economic Boom, Downturn, and High Contact clusters.
  - **Random Forest Feature Importance:** Top 3 predictors (`duration`, `nr_employed`, `euribor3m`) are identical in rank; Spearman's rank correlation $\rho = 0.818$ ($p = 0.0038$).

---

### Slide 8: Power BI Dashboard Architecture & DAX Implementation (8:30 – 9:45)
- **Talking Points:**
  - Review the data model: loaded `combined.csv` with `Data_Source` (`Real` vs. `Synthetic`) as the primary slicer.
  - Highlight the **10 custom DAX measures** (Mean, Median, StdDev, Variance, Min, Max, Subscription Rate %, Euribor Mean, Age Mean).
  - Walk through the 4 dashboard pages:
    1. *Scenario 1: Real Data Analysis*
    2. *Scenario 2: Synthetic Data Analysis*
    3. *Scenario 3: Combined Data Analysis*
    4. *Comparative Dashboard (Side-by-Side Small Multiples & Metric Matrix)*

---

### Slide 9: Critical Evaluation & Limitations (9:45 – 10:45)
- **Talking Points (Answering the Viva Questions Honestly):**
  - **Most different column:** `duration` (Gaussian latent space slightly smooths extreme long-tail conversations $>3,000$ seconds).
  - **Best matching column:** `marital` ($p = 0.981$) and subscription target `y` ($\Delta = 0.25\%$).
  - **Generative limitations:** Gaussian copulas struggle with multi-modal clusters and heavy-tailed extreme outliers.
  - **Can synthetic data replace real data?** Yes for exploratory analysis, dashboard prototyping, and machine learning pipelines; no for strict regulatory auditing or causal underwriting.

---

### Slide 10: Conclusion & Live Demonstration (10:45 – 12:00)
- **Talking Points:**
  - Summarize that all deliverables are complete: 8 executed notebooks, 27 figures, audit log, comprehensive report, DAX measures, and slides.
  - Invite the examiners to view the live Power BI dashboard demonstration and begin the Q&A / viva discussion.
