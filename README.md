# Real vs. Synthetic Data: Comparative Analysis and Visualization
**BS Data Analysis & Visualization (DAV) — Final Lab Project**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Dataset: UCI Bank Marketing](https://img.shields.io/badge/dataset-UCI%20Bank%20Marketing-green.svg)](https://archive.ics.uci.edu/dataset/222/bank+marketing)
[![SDV Synthetic Data](https://img.shields.io/badge/SDV-GaussianCopula-orange.svg)](https://docs.sdv.dev/sdv)

---

## 📌 Executive Summary

This project conducts an exhaustive comparative analysis between **real-world empirical data** and **synthetically generated data** using the **UCI Bank Marketing Dataset** (`bank-additional-full.csv`, 41,188 rows $\times$ 21 original features).

Using modern generative modeling (**SDV Gaussian Copula Synthesizer**), we generate a privacy-preserving synthetic twin, evaluate its statistical fidelity across univariate, bivariate, multivariate, and machine learning dimensions, and analyze three scenarios (**Scenario 1: Real Data**, **Scenario 2: Synthetic Data**, and **Scenario 3: Combined Data**).

---

## 📂 Repository Structure

```text
dav_lab_project/
├── data/
│   ├── original/             # Untouched raw dataset (bank-additional-full.csv)
│   ├── cleaned/              # Cleaned real dataset & preprocessing audit log
│   │   ├── cleaned_real.csv          # 41,176 rows x 24 columns
│   │   └── preprocessing_log.csv     # 7 documented preprocessing decisions
│   ├── synthetic/            # Synthetic data & SDV schema metadata
│   │   ├── synthetic.csv             # 41,176 rows x 24 columns
│   │   └── metadata.json             # SDV Single-table metadata definition
│   └── combined/             # Pooled dataset with 'Data_Source' discriminator
│       └── combined.csv              # 82,352 rows x 25 columns
├── figures/
│   ├── real/                 # Figures for Scenario 1 (Real Data)
│   ├── synthetic/            # Figures for Scenario 2 (Synthetic Data)
│   ├── combined/             # Figures for Scenario 3 (Combined Data)
│   └── comparative/          # Statistical and side-by-side comparison charts
├── notebooks/                # Executed Jupyter Notebooks (Member 1, 2 & 3)
│   ├── 01_exploration_preprocessing.ipynb # Data ingestion, cleaning, outlier handling
│   ├── 02_synthetic_generation.ipynb       # SDV Gaussian Copula fitting & sampling
│   ├── 03_quality_evaluation.ipynb         # KS tests, Chi-Square, correlations, DCR privacy
│   ├── 04_scenario1_real.ipynb             # Scenario 1 comprehensive visual analysis
│   ├── 05_scenario2_synthetic.ipynb        # Scenario 2 identical comparative visual analysis
│   ├── 06_scenario3_combined.ipynb         # Scenario 3 combined variance & group analysis
│   ├── 07_comparative_analysis.ipynb       # Comprehensive 3-way evaluation & 7 research questions
│   └── 08_advanced_analysis.ipynb          # Hypothesis testing, PCA, K-Means, Random Forest ML
├── powerbi/
│   └── dax_measures.md       # Complete DAX formulas and 4-page dashboard design guide
└── report/
    └── dataset_documentation.md # Detailed data dictionary, column metadata, research questions
```

---

## 👥 Team Work Allocation & Deliverables

### Member 1: Data Preparation & Synthetic Generation
- **Dataset Exploration & Preprocessing (`01_exploration_preprocessing.ipynb`)**:
  - Ingested 41,188 records; eliminated 12 exact duplicates ($41,176$ remaining).
  - Standardized column names and text fields (removed dots, lowercased).
  - Documented `unknown` categories as informative client non-disclosure flags.
  - Detected outliers using the IQR rule; capped excessive marketing calls (`campaign` capped at 6).
  - Engineered derived attributes: `age_group`, `previously_contacted`, and `duration_min`.
  - Output: [`data/cleaned/cleaned_real.csv`](data/cleaned/cleaned_real.csv) & [`data/cleaned/preprocessing_log.csv`](data/cleaned/preprocessing_log.csv).
- **Synthetic Data Generation (`02_synthetic_generation.ipynb`)**:
  - Fitted an SDV Gaussian Copula Synthesizer (`SEED=42`) over the 21 base attributes.
  - Sampled exactly 41,176 synthetic records and regenerated derived features.
  - Merged datasets with a `Data_Source` flag (`Real` vs. `Synthetic`).
  - Output: [`data/synthetic/synthetic.csv`](data/synthetic/synthetic.csv) and [`data/combined/combined.csv`](data/combined/combined.csv).
- **Dataset Documentation**: Completed [`report/dataset_documentation.md`](report/dataset_documentation.md).

### Member 2: Quality Evaluation & Scenarios 1 & 2
- **Quality Evaluation (`03_quality_evaluation.ipynb`)**:
  - Compared descriptive statistics (mean relative difference $< 3.5\%$).
  - Two-sample Kolmogorov-Smirnov (KS) tests and $\chi^2$ goodness-of-fit tests.
  - Correlation difference matrix evaluation ($\text{MAE} = 0.0384$).
  - Distance to Closest Record (DCR) privacy verification ($0$ exact matches, mean $\text{DCR} = 0.3587$).
- **Scenario 1: Real Data Visualizations (`04_scenario1_real.ipynb`)**:
  - Generated univariate, bivariate, multivariate, and seasonal charts with 5 distinct findings.
- **Scenario 2: Synthetic Data Visualizations (`05_scenario2_synthetic.ipynb`)**:
  - Replicated exact visual structures, axes, and scales on synthetic data; evaluated visual fidelity.
- **Advanced Analysis (`08_advanced_analysis.ipynb`)**:
  - Parametric ($t$-test) and non-parametric (Mann-Whitney $U$) hypothesis testing (Cohen's $d < 0.15$).
  - PCA 2D projection ($52.5\%$ variance explained) and K-Means clustering ($k=3$).
  - Random Forest feature importance alignment (Spearman's rank correlation $\rho = 0.818$).

### Member 3: Combined Scenario, Comparative Analysis & Power BI Architecture
- **Scenario 3: Combined Data Analysis (`06_scenario3_combined.ipynb`)**:
  - Examined the 82,352-record pooled dataset across demographic, behavioral, and macroeconomic features.
  - Verified stability of central tendencies and variances across groups; documented 5 findings.
- **Comparative Analysis & Synthesis (`07_comparative_analysis.ipynb`)**:
  - Master comparison table across all 3 scenarios.
  - Direct 3-way distribution overlays and parameter comparison plots.
  - Written answers to the 7 required comparative evaluation questions.
- **Power BI Dashboard Specification (`powerbi/dax_measures.md`)**:
  - Documented 10 DAX measures (Mean, Median, StdDev, Variance, Min, Max, Subscription Rate).
  - Complete layout specifications for the 4 interactive dashboard pages.

---

## 🔬 Key Statistical Findings

| Metric | Real Data | Synthetic Data | Combined Data | Assessment |
|---|---|---|---|---|
| **Record Count** | 41,176 | 41,176 | 82,352 | Exact 1:1 twin |
| **Mean Age (years)** | 40.02 | 39.99 | 40.00 | $\Delta = -0.07\%$ |
| **Mean Duration (sec)** | 258.28 | 256.36 | 257.32 | $\Delta = -0.74\%$ |
| **Mean Euribor 3M (%)** | 3.621 | 3.633 | 3.627 | $\Delta = +0.33\%$ |
| **Subscription Rate (`y=yes`)** | 11.27% | 11.02% | 11.14% | $\Delta = -0.25\%$ |
| **Correlation MAE** | — | 0.0384 | 0.0192 | Excellent preservation |
| **Privacy DCR (Exact Matches)** | — | 0 rows (0.00%) | — | Guaranteed privacy |

---

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AreeshNadeem/dav_lab_project.git
   cd dav_lab_project
   ```

2. **Set up Python environment:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # On Windows
   pip install pandas numpy matplotlib seaborn scipy scikit-learn sdv
   ```

3. **Execute Jupyter Notebooks:**
   Run the notebooks in `notebooks/` sequentially from `01` to `08`. All generated figures are saved to `figures/`.

4. **Power BI Dashboard:**
   Open Power BI Desktop, import `data/combined/combined.csv`, and follow [`powerbi/dax_measures.md`](powerbi/dax_measures.md) to build the 4 dashboard views.
