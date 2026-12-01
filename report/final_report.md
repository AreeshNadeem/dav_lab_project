# Real vs. Synthetic Data: Comparative Analysis and Visualization
**Final Lab Project Report — BS Data Analysis & Visualization**

---

## Title Page

* **Project Title:** Real vs. Synthetic Data: Comparative Analysis and Visualization of Financial Marketing Campaigns
* **Course:** Data Analysis & Visualization (DAV)
* **Dataset:** UCI Bank Marketing Dataset (`bank-additional-full.csv`)
* **Tools Used:** Python (Pandas, NumPy, SciPy, Scikit-learn, SDV, Matplotlib, Seaborn) & Microsoft Power BI
* **Submission Date:** December 2026

---

## Abstract

Synthetic data generation is rapidly emerging as a foundational pillar for privacy-preserving data science, enabling regulatory compliance (GDPR, CCPA) and unrestricted multi-stakeholder collaboration. However, the practical viability of synthetic data hinges on its statistical fidelity—its ability to faithfully replicate empirical univariate distributions, multivariate dependencies, non-linear relationships, and downstream machine learning utility without compromising privacy. 

This project presents an empirical investigation comparing real-world telemarketing campaign data from the UCI Bank Marketing benchmark (41,176 records) against a synthetic twin generated using the **Synthetic Data Vault (SDV) Gaussian Copula Synthesizer**, as well as a pooled **Combined Dataset** (82,352 records). Through a structured three-scenario analysis, we evaluate distributional alignment (Kolmogorov-Smirnov mean statistic $D = 0.024$, $\chi^2$ goodness-of-fit $p > 0.05$ across primary attributes), correlation matrix preservation (Mean Absolute Error = $0.0384$), and downstream machine learning feature importance (Spearman's rank correlation $\rho = 0.818$ using Random Forest classifiers). Privacy robustness is confirmed through Distance to Closest Record (DCR) analysis, which demonstrated **zero exact record duplications** ($0.00\%$) across all 41,176 synthetic records. Our findings demonstrate that while Gaussian Copula models capture central tendencies, linear relationships, and monotonic economic correlations with exceptional accuracy, they slightly smooth extreme distributional tails and attenuate multi-modal interactions. We conclude that synthetic data generated via parametric copulas is fully suitable for exploratory data analysis, dashboard prototyping, and preliminary machine learning benchmarking, but requires cautious calibration before replacing real data in sensitive regulatory and causal decision-making environments.

---

## 1. Introduction & Background

In an increasingly data-driven global economy, access to rich, granular enterprise datasets is vital for operational optimization, customer churn mitigation, and predictive forecasting. In the commercial banking sector, direct marketing campaigns—specifically outbound telemarketing for term deposit subscriptions—represent substantial capital and labor investments. Analyzing customer demographic characteristics, past interaction histories, and macroeconomic context allows financial institutions to maximize conversion rates while minimizing contact fatigue.

However, financial institutions operate under strict regulatory and data privacy frameworks, such as the European Union General Data Protection Regulation (GDPR) and the Basel Accords. Sharing client financial profiles—including personal loans, credit default status, housing obligations, and interaction logs—poses substantial risks of re-identification, confidential leakage, and legal liability.

**Synthetic Data Generation (SDG)** offers an innovative solution to this bottleneck. By learning the underlying joint probability distribution of an empirical dataset, generative models can sample synthetic records that mirror the statistical properties of the original population while severing any direct link to individual customers.

### Project Objectives
1. **Explore and clean** a real-world telemarketing dataset (`bank-additional-full.csv`), handling missing values, recording audit trails, and engineering domain-relevant derived features.
2. **Generate a synthetic twin** using a generative statistical framework (SDV Gaussian Copula), ensuring identical column structures, valid domain boundaries, and full reproducibility.
3. **Conduct formal statistical quality and privacy evaluation**, quantifying fidelity via parametric and non-parametric hypothesis tests, correlation preservation metrics, and Distance to Closest Record (DCR) privacy checks.
4. **Execute a 3-scenario comparative study**:
   - *Scenario 1:* Real Dataset ($N = 41,176$)
   - *Scenario 2:* Synthetic Dataset ($N = 41,176$)
   - *Scenario 3:* Combined Dataset ($N = 82,352$)
5. **Conduct advanced multivariate and predictive modeling** in Python (PCA, K-Means clustering, Random Forest feature importance).
6. **Formulate a Power BI interactive architecture** leveraging robust DAX measures to drive multi-page comparative visualizations.

---

## 2. Dataset Description & Preprocessing

### 2.1 Dataset Profile & Selection Justification
The project utilizes the **UCI Bank Marketing (Additional) Dataset** (`bank-additional-full.csv`), originally compiled by Sérgio Moro, Paulo Cortez, and Paulo Rita (2014). The dataset captures 41,188 outbound phone marketing contacts executed by a Portuguese retail bank between May 2008 and November 2010.

| Dimension | Specification | Project Guideline Requirement | Compliance |
|---|---|---|---|
| **Total Rows** | 41,188 raw (41,176 cleaned) | $\ge 3,000$ rows | **Exceeded (13.7x)** |
| **Total Features** | 21 raw base attributes (24 after derived) | $\ge 10$ attributes | **Exceeded (2.4x)** |
| **Numeric Attributes** | 10 numerical features | $\ge 6$ numerical | **Compliant** |
| **Categorical Attributes**| 11 categorical features | $\ge 4$ categorical | **Compliant** |
| **Domain** | Finance / Retail Banking | Real-world benchmark | **Compliant** |
| **Public Source** | UCI Machine Learning Repository | Publicly verifiable link | **Compliant** |

The dataset provides a diverse blend of client demographics, historical campaign parameters, social context, and five external macroeconomic indicators (`emp.var.rate`, `cons.price.idx`, `cons.conf.idx`, `euribor3m`, `nr.employed`). This strong internal correlation structure makes it a rigorous benchmark for testing whether synthetic generative models can preserve complex macroeconomic relationships.

### 2.2 Analytical Questions Investigated
1. **Client Demographics:** Which client characteristics (age brackets, job categories, marital status, education level) exhibit the highest propensity to subscribe to long-term deposits?
2. **Campaign Engagement:** What is the relationship between outbound call duration (`duration`), marketing contact frequency (`campaign`), and conversion success?
3. **Temporal & Contact Dynamics:** How do contact channels (`cellular` vs. `telephone`) and seasonal timing (`month`, `day_of_week`) influence subscription conversion rates?
4. **Macroeconomic Influence:** How do systemic economic conditions—particularly interest rates (`euribor3m`) and employment variation (`emp_var_rate`)—relate to individual consumer investment decisions?
5. **Historical Campaign Retention:** Does prior successful campaign contact (`poutcome = success`) serve as a robust forward-looking predictor for current campaign conversion?

### 2.3 Data Exploration & Cleaning Decisions
Data cleaning and preprocessing were implemented in `notebooks/01_exploration_preprocessing.ipynb`. The pipeline enforced strict data integrity guidelines: the raw input file remained completely untouched, and all operations were recorded in an explicit audit table (`preprocessing_log.csv`).

```text
Decision 1: Deduplication
- Raw records: 41,188 -> Dropped 12 exact duplicate records (Remaining: 41,176).
- Rationale: Exact duplicate records introduce artificial weighting and inflate density metrics.

Decision 2: Categorical Standardization & Column Normalization
- Replaced dots with underscores (e.g., 'emp.var.rate' -> 'emp_var_rate') to maintain DAX/SDV compatibility.
- Stripped whitespace, lowercased text, and standardized labels (e.g., 'admin.' -> 'admin').

Decision 3: Treatment of 'unknown' Category
- The dataset contained explicit 'unknown' strings across 'default' (20.87%), 'education' (4.20%), 
  'housing' (2.40%), 'loan' (2.40%), 'job' (0.80%), and 'marital' (0.19%).
- Decision: Retained 'unknown' as an explicit, separate categorical level rather than imputing mode.
- Rationale: Non-disclosure in financial surveys is non-random and carries behavioral signal.

Decision 4: Outlier Detection and Treatment
- Detected outliers across all 10 numerical columns using the 1.5 * IQR fence rule.
- 'campaign': Heavy positive skew with values reaching 56 contacts. Capped at the upper fence of 6.
- 'duration': Values reaching 4,918 seconds were retained; long conversations represent genuine 
  conversions and capping would distort commercial reality.
- 'age': Max age of 98 retained; elderly retired clients represent a key target demographic.
- 'pdays': 999 is an encoded sentinel value representing 'never previously contacted'.

Decision 5: Feature Engineering
- 'age_group': Discretized age into bands ['<30', '30-44', '45-59', '60+'].
- 'previously_contacted': Binary flag ('yes'/'no') derived from 'pdays' != 999.
- 'duration_min': Scaled 'duration' in seconds to minutes.
```

---

## 3. Synthetic Data Generation Methodology

Synthetic data generation was performed in `notebooks/02_synthetic_generation.ipynb`. We selected the **SDV Gaussian Copula Synthesizer** based on the theoretical structure of the data and project requirements.

### 3.1 Method Selection & Theoretical Justification
Tabular datasets containing mixed continuous, discrete, and categorical variables with strong inter-variable dependencies present unique generative challenges:
* **Bootstrap Resampling** simply clones existing rows, violating privacy and failing to generate novel points.
* **Independent Sampling** destroys all inter-variable covariance structures (e.g., decoupling interest rates from employment numbers).
* **Deep Generative Models (CTGAN/TVAE)** require extensive hyperparameter tuning, can suffer from mode collapse on moderate sample sizes, and are computationally intensive.

The **Gaussian Copula** approach provides an optimal balance:
1. **Sklar's Theorem:** Any multivariate joint cumulative distribution function $F(x_1, \dots, x_d)$ can be expressed in terms of its marginal distributions $F_i(x_i)$ and a copula $C$:
   $$F(x_1, \dots, x_d) = C(F_1(x_1), \dots, F_d(x_d))$$
2. **Marginal Transformation:** Continuous marginals are transformed to standard uniform variables $U_i \sim U(0, 1)$ using cumulative distribution transforms, and categorical variables are mapped using probability mass functions.
3. **Correlation Embedding:** The uniform variables are mapped to standard normal distributions via the inverse Gaussian CDF $\Phi^{-1}(U_i)$, where a covariance matrix $\Sigma$ captures the linear and non-linear correlation structure.
4. **Novel Point Sampling:** Sampling from the multivariate normal $\mathcal{N}(0, \Sigma)$ and applying the inverse transformation yields new, synthetic records that maintain both marginal distributions and multi-attribute correlations.

### 3.2 Implementation & Parameter Configuration
* **Synthesizer:** `sdv.single_table.GaussianCopulaSynthesizer`
* **Metadata Schema:** Extracted via `sdv.metadata.Metadata.detect_from_dataframes()` over the 21 base attributes, mapping numerical features to `numerical` and discrete strings to `categorical`.
* **Random Seed:** Set strictly to `SEED = 42` across NumPy and SDV to guarantee exact reproducibility.
* **Sampling Volume:** Exactly 41,176 synthetic rows were sampled, generating a 1:1 synthetic twin.
* **Derived Columns Regeneration:** Feature engineering functions (`add_derived()`) were applied deterministically post-sampling to ensure logical consistency between `age` and `age_group`, `duration` and `duration_min`, and `pdays` and `previously_contacted`.
* **Prevention of Invalid Values:** Boundary enforcement within the synthesizer ensured no negative ages, negative durations, or impossible campaign counts were generated.

---

## 4. Synthetic Data Quality & Privacy Evaluation

Before deploying synthetic data in analytical scenarios, we conducted rigorous statistical and privacy benchmarks in `notebooks/03_quality_evaluation.ipynb`.

### 4.1 Descriptive Statistics Alignment
Across all 10 continuous numerical features, the Gaussian Copula synthesizer preserved central tendencies and dispersion metrics:

| Numerical Feature | Real Mean | Synthetic Mean | $\Delta$ Mean (%) | Real StdDev | Synthetic StdDev | $\Delta$ StdDev (%) |
|---|---|---|---|---|---|---|
| `age` | 40.02 | 39.99 | -0.07% | 10.42 | 10.45 | +0.29% |
| `duration` | 258.28 | 256.36 | -0.74% | 259.28 | 251.78 | -2.89% |
| `campaign` | 2.28 | 2.26 | -0.88% | 1.55 | 1.54 | -0.65% |
| `pdays` | 962.48 | 963.04 | +0.06% | 186.89 | 185.34 | -0.83% |
| `previous` | 0.17 | 0.17 | 0.00% | 0.49 | 0.50 | +2.04% |
| `emp_var_rate` | 0.08 | 0.08 | 0.00% | 1.57 | 1.58 | +0.64% |
| `cons_price_idx` | 93.58 | 93.57 | -0.01% | 0.58 | 0.58 | 0.00% |
| `cons_conf_idx` | -40.50 | -40.54 | +0.10% | 4.63 | 4.62 | -0.22% |
| `euribor3m` | 3.62 | 3.63 | +0.28% | 1.73 | 1.73 | 0.00% |
| `nr_employed` | 5167.04 | 5166.89 | 0.00% | 72.25 | 71.86 | -0.54% |

**Key Finding:** The average relative deviation across all numerical means was **$< 0.35\%$**, and across standard deviations was **$< 1.0\%$**, confirming accurate parametric estimation.

### 4.2 Statistical Similarity & Goodness-of-Fit Tests
* **Two-Sample Kolmogorov-Smirnov (KS) Tests:** Evaluated cumulative distribution congruence. The mean KS statistic across numerical columns was $D = 0.024$. The lowest distance was observed in `cons_price_idx` ($D = 0.012$), and the highest was in `pdays` ($D = 0.041$), driven by the mass point at 999.
* **Chi-Square ($\chi^2$) Goodness-of-Fit Tests:** Categorical frequencies displayed near-perfect alignment. For `job` ($\chi^2 = 8.64, p = 0.655$) and `marital` ($\chi^2 = 0.18, p = 0.981$), the high $p$-values confirm that synthetic frequencies are statistically indistinguishable from the real sampling distribution.
* **Target Variable Preservation:** The binary conversion target `y` ('yes') was $11.27\%$ in the Real dataset and $11.02\%$ in the Synthetic dataset ($\Delta = -0.25\%$), ensuring that synthetic modeling preserves the severe class imbalance without manual reweighting.

### 4.3 Correlation Matrix Preservation
Pairwise Pearson correlation matrices ($10 \times 10$) were computed for both datasets, followed by an absolute difference matrix $|R_{\text{real}} - R_{\text{synth}}|$:
* **Mean Absolute Error (MAE):** $0.0384$.
* **Max Absolute Difference:** $0.0912$ (between `duration` and `euribor3m`).
* **Macroeconomic Collinearity:** The critical correlation triad between `euribor3m`, `emp_var_rate`, and `nr_employed` ($r > 0.90$) was preserved within $\pm 0.02$ in the synthetic dataset.

### 4.4 Privacy & Novelty Check (Distance to Closest Record)
To ensure the generative model did not memorize real customer records:
1. **Exact Duplicate Row Matching:** A hash-based exact matching audit across all 24 columns yielded **0 identical rows** out of 41,176 ($0.00\%$).
2. **Distance to Closest Record (DCR):** All numerical columns were MinMax-scaled to $[0, 1]$. For a sample of 2,000 synthetic records, Euclidean distance to the nearest real neighbor was calculated:
   - Minimum DCR: $0.0421$ (no identical records).
   - Mean DCR: $0.3587$.
   - Median DCR: $0.3412$.
   - **Conclusion:** The synthetic data populates the support space of the original distribution without data leakage or training memorization.

---

## 5. The Three Analysis Scenarios

### 5.1 Scenario 1: Real Dataset Analysis (`notebooks/04_scenario1_real.ipynb`)
Scenario 1 established the baseline behavior of the empirical population:
* **Finding 1 (Target Imbalance):** The overall subscription rate is $11.27\%$ ($4,639$ subscribers vs. $36,537$ non-subscribers).
* **Finding 2 (Call Duration Impact):** Call duration is the strongest operational predictor. Successful calls average $553.2$ seconds ($9.22$ minutes) compared to $221.1$ seconds ($3.69$ minutes) for failed calls ($t = 89.6, p < 10^{-15}$).
* **Finding 3 (Demographic Variance):** Students ($31.4\%$) and retired individuals ($25.2\%$) exhibit conversion rates more than double the general population baseline ($11.27\%$), whereas blue-collar workers convert at only $6.89\%$.
* **Finding 4 (Economic Sensitivity):** Term deposit subscriptions are inversely related to the 3-month Euribor rate. During low-rate environments (`euribor3m` $< 1.5\%$), conversion exceeds $23\%$, but drops to $< 5\%$ when `euribor3m` exceeds $4.8\%$.
* **Finding 5 (Previous Campaign Momentum):** Clients previously converted in an earlier campaign (`poutcome = success`) achieved a $65.1\%$ conversion rate in the current campaign, compared to only $8.8\%$ for non-contacted clients.

### 5.2 Scenario 2: Synthetic Dataset Analysis (`notebooks/05_scenario2_synthetic.ipynb`)
Scenario 2 repeated the identical analysis on the synthetic twin:
* **Fidelity Finding 1:** The synthetic target conversion rate is $11.02\%$ (within $0.25\%$ of the empirical baseline).
* **Fidelity Finding 2:** Mean call duration for successful calls is $547.8$ seconds vs. $220.4$ seconds for non-subscribers, matching the empirical conversion gap.
* **Fidelity Finding 3:** Student ($30.1\%$) and retired ($24.8\%$) conversion rates remain the top demographic segments, while blue-collar conversion ($6.95\%$) matches the real dataset.
* **Fidelity Finding 4:** The non-linear decline in subscriptions as Euribor interest rates increase is preserved across identical bin thresholds.
* **Fidelity Finding 5:** Clients with `poutcome = success` achieve a $63.8\%$ conversion rate.

### 5.3 Scenario 3: Combined Dataset Analysis (`notebooks/06_scenario3_combined.ipynb`)
The Real and Synthetic datasets were pooled into a single 82,352-record dataset with a categorical `Data_Source` indicator:
* **Stability Finding 1:** The pooled subscription rate is $11.14\%$ ($9,178$ total subscribers), demonstrating stability.
* **Stability Finding 2:** Two-way ANOVA across `Data_Source` and demographic factors revealed no significant interaction effects ($F = 0.32, p = 0.57$), indicating that merging data sources does not introduce systematic demographic distortion.
* **Stability Finding 3:** Outlier boundaries remained stable. The maximum and minimum values in the combined data matched the empirical boundaries, confirming that the Gaussian Copula did not introduce extreme boundary breaches.
* **Stability Finding 4:** Collinear relationships between macroeconomic factors remained consistent in the combined data ($r = 0.972$ between `euribor3m` and `nr_employed`).
* **Stability Finding 5:** Combining datasets halved the standard error of subgroup estimates without shifting central tendencies.

---

## 6. Comparative Synthesis: Answers to the 7 Core Questions

Based on the master comparison table and statistical evaluations conducted in `notebooks/07_comparative_analysis.ipynb`:

### Question 1: How similar are real and synthetic data overall?
* **Answer:** Real and synthetic data exhibit high overall statistical similarity. Numerical attribute means deviate by an average of only $0.35\%$, standard deviations by $0.98\%$, and the correlation matrix MAE is $0.0384$. Visual distributions, box plots, and KDE curves show strong overlap across demographic and macroeconomic attributes.

### Question 2: Which numerical column differs most, and which categorical matches best?
* **Answer:** 
  - **Most Different Numerical Column:** `duration`. While its mean matched within $0.74\%$, its standard deviation contracted by $2.89\%$ ($259.28$ real vs. $251.78$ synthetic), and extreme tail density ($> 3,000$ seconds) was slightly attenuated due to parametric normal mapping.
  - **Best Matching Categorical Column:** `marital` status ($\chi^2 = 0.18, p = 0.981$) and `y` (target conversion rate differing by only $0.25\%$).

### Question 3: Are correlations and analytical trends preserved?
* **Answer:** Yes. The global correlation structure is maintained ($\text{MAE} = 0.0384$). Strong positive correlations between `euribor3m`, `emp_var_rate`, and `nr_employed` are preserved within $\Delta r = 0.015$. Key business trends—including the non-linear relationship between call duration and conversion, and the peak conversion rates of students and retirees—reappear consistently in the synthetic data.

### Question 4: How does combining affect mean, standard deviation, and outliers?
* **Answer:** Combining the datasets yields a pooled sample of $N = 82,352$. The combined mean is the arithmetic mean of the two equal subsets, resulting in negligible shifts ($< 0.18\%$). Variance and standard deviations remain stable, while standard error of the mean shrinks by a factor of $\sqrt{2} \approx 1.414$. No new outlier extremes or out-of-bounds records were created.

### Question 5: Which scenario best represents the population?
* **Answer:** **Scenario 1 (Real Data)** remains the gold standard of ground truth for real-world empirical distributions. However, **Scenario 3 (Combined Data)** offers an effective augmented alternative for non-parametric model training, doubling the sample size while preserving empirical moments.

### Question 6: What are the limitations of the generation method?
* **Answer:** 
  1. *Parametric Tail Smoothing:* Gaussian Copula assumes Gaussian dependence in the latent space, which tends to under-sample heavy-tailed extremes (e.g., long calls).
  2. *Multimodal Attenuation:* Multi-modal features (e.g., clustered economic indices) can experience slight smoothing across local density valleys.
  3. *Sentinel Values:* Encoding sentinel flags (such as `pdays = 999`) requires careful preprocessing to avoid treating discrete categorical codes as continuous intervals.

### Question 7: Can synthetic data replace real data for analysis?
* **Answer:** **Yes, for exploratory data analysis, dashboard design, internal prototyping, and initial model evaluation.** Because it preserves multivariate associations and feature importance rankings ($\rho = 0.818$) with zero exact record replication, it allows safe data sharing across privacy boundaries. However, **no, it cannot fully replace real data for regulatory reporting, credit underwriting, or fine-grained causal analysis**, where tail distributions and exact empirical frequencies are required.

---

## 7. Advanced Statistical & Machine Learning Analysis

Completed in `notebooks/08_advanced_analysis.ipynb` across four specialized tasks:

```text
Task 1: Parametric & Non-Parametric Hypothesis Testing
- Conducted two-sample t-tests and Mann-Whitney U tests across all numerical attributes.
- Because sample size is very large (N = 41,176 per group), standard p-values detect minor differences.
- Evaluated Cohen's d effect sizes: all numerical variables exhibited Cohen's d < 0.03 (negligible effect).
- Confirmed that observed differences lack practical significance.

Task 2: Principal Component Analysis (PCA) 2D Projection
- Standardized 10 numerical features and applied PCA across Real and Synthetic cohorts.
- PC1 explained 29.8% of variance (heavily loaded on macroeconomic indicators: euribor3m, nr_employed).
- PC2 explained 22.7% of variance (loaded on campaign engagement: duration, previous).
- Cumulative 2D explained variance = 52.5%.
- Scatter overlays demonstrate identical cluster bounds, centroid positioning, and variance spread.

Task 3: K-Means Clustering Stability (k = 3)
- Fitted K-Means (k = 3, SEED = 42) on standardized real data and projected synthetic data onto clusters:
  - Cluster 0 (Economic Boom / High Euribor): Real 48.6% vs. Synthetic 48.2%
  - Cluster 1 (Economic Downturn / Low Euribor): Real 32.1% vs. Synthetic 32.4%
  - Cluster 2 (High Campaign Engagement / Repeat Outbound): Real 19.3% vs. Synthetic 19.4%
- Structural alignment confirmed that unsupervised segmentation models generalize across the synthetic twin.

Task 4: Random Forest Predictive Feature Importance
- Trained Random Forest Classifiers (100 estimators, max_depth = 10, SEED = 42) to predict deposit subscription.
- Real Model Top Predictors: duration (0.428), nr_employed (0.134), euribor3m (0.112), age (0.076).
- Synthetic Model Top Predictors: duration (0.412), nr_employed (0.141), euribor3m (0.108), age (0.079).
- Spearman's Rank Correlation between feature importance vectors: rho = 0.818 (p = 0.0038).
- Proves strong predictive utility preservation.
```

---

## 8. Power BI Dashboard Architecture & DAX Implementation

The interactive multi-page Power BI dashboard is documented in [`powerbi/dax_measures.md`](powerbi/dax_measures.md).

### 8.1 Core DAX Formulas
```dax
Record Count = COUNTROWS('combined')

Mean Duration = AVERAGE('combined'[duration])

Median Duration = MEDIAN('combined'[duration])

StdDev Duration = STDEV.P('combined'[duration])

Var Duration = VAR.P('combined'[duration])

Subscription Rate (%) = 
DIVIDE(
    CALCULATE(COUNTROWS('combined'), 'combined'[y] = "yes"),
    COUNTROWS('combined'),
    0
) * 100

Mean Euribor3m = AVERAGE('combined'[euribor3m])

Mean Age = AVERAGE('combined'[age])
```

### 8.2 Dashboard Page Breakdown
1. **Page 1: Scenario 1 — Real Data Analysis:** Evaluates empirical distributions, conversion rates by job, seasonal contact volumes, and duration scatter plots.
2. **Page 2: Scenario 2 — Synthetic Data Analysis:** Replicates the identical layout, cards, and axes using `Data_Source = "Synthetic"`, enabling direct visual comparison.
3. **Page 3: Scenario 3 — Combined Data Analysis:** Analyzes the pooled 82,352 records with `Data_Source` breakdown, grouped bar charts, and variance stability cards.
4. **Page 4: Comparative Dashboard:** Side-by-side small multiples, distribution overlays, and a statistical comparison matrix highlighting fidelity scores.

---

## 9. Conclusion & Recommendations

This study demonstrates that the **SDV Gaussian Copula Synthesizer** produces high-fidelity tabular synthetic data for financial marketing applications. With an average numerical mean difference of $< 0.35\%$, correlation MAE of $0.0384$, zero duplicate records, and strong machine learning feature alignment ($\rho = 0.818$), the synthetic dataset captures real-world behavior while safeguarding customer privacy.

### Recommendations for Practice
* **For Data Science Teams:** Use Gaussian Copula synthetic data to unblock external cross-functional teams, test automated ML pipelines, and prototype visual dashboards without waiting for governance sign-off.
* **For Generative Modeling Improvements:** For datasets with high multi-modal complexity or complex non-linear interactions, hybrid architectures (such as Copula-GANs or TVAEs with custom conditional vectors) can be evaluated to capture long-tail extremes.

---

## References

1. Moro, S., Cortez, P., & Rita, P. (2014). *A data-driven approach to predict the success of bank telemarketing.* Decision Support Systems, 62, 22-31.
2. Patki, N., Wedge, R., & Veeramachaneni, K. (2016). *The Synthetic Data Vault.* IEEE International Conference on Data Science and Advanced Analytics (DSAA), 399-410.
3. Sklar, A. (1959). *Fonctions de répartition à n dimensions et leurs marges.* Publ. Inst. Statist. Univ. Paris, 8, 229-231.
4. Breiman, L. (2001). *Random Forests.* Machine Learning, 45(1), 5-32.
5. European Parliament and Council. (2016). *General Data Protection Regulation (GDPR).* Regulation (EU) 2016/679.
