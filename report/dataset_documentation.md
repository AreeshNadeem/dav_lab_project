# Dataset Documentation: Bank Marketing (Additional) Dataset

## 1. Overview
- **Title:** Bank Marketing (Additional) Dataset
- **Domain:** Finance / Banking (Direct Marketing)
- **Source:** UCI Machine Learning Repository
  - **Reference:** Moro, S., Cortez, P., & Rita, P. (2014). *A Data-Driven Approach to Predict the Success of Bank Telemarketing*. Decision Support Systems, 62, 22-31.
  - **Dataset URL:** [https://archive.ics.uci.edu/dataset/222/bank+marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **File Used:** `bank-additional-full.csv` (Original raw file kept strictly unmodified in `data/original/`)
- **Total Records:** 41,188 rows (Raw) | 41,176 rows (Cleaned, duplicates removed)
- **Total Attributes:** 21 original attributes (10 numeric, 11 categorical) + 3 derived attributes (engineered during preprocessing)

---

## 2. Business Purpose
The dataset describes direct marketing campaigns (phone calls) of a Portuguese banking institution from May 2008 to November 2010. The goal of these campaigns was to convince clients to subscribe to a bank term deposit. This dataset is used to analyze which client profiles, marketing contact dynamics, and macroeconomic indicators relate to a client subscribing to a term deposit (`y = yes/no`).

---

## 3. Data Dictionary

### Original Attributes
| Column | Preprocessed Name | Data Type | Description (from `bank-additional-names.txt`) |
|---|---|---|---|
| `age` | `age` | Numeric (int64) | Age of the client (years) |
| `job` | `job` | Categorical | Type of job (`admin.`, `blue-collar`, `entrepreneur`, `housemaid`, `management`, `retired`, `self-employed`, `services`, `student`, `technician`, `unemployed`, `unknown`) |
| `marital` | `marital` | Categorical | Marital status (`divorced`, `married`, `single`, `unknown`; note: `divorced` means divorced or widowed) |
| `education` | `education` | Categorical | Education level (`basic.4y`, `basic.6y`, `basic.9y`, `high.school`, `illiterate`, `professional.course`, `university.degree`, `unknown`) |
| `default` | `default` | Categorical | Has credit in default? (`no`, `yes`, `unknown`) |
| `housing` | `housing` | Categorical | Has housing loan? (`no`, `yes`, `unknown`) |
| `loan` | `loan` | Categorical | Has personal loan? (`no`, `yes`, `unknown`) |
| `contact` | `contact` | Categorical | Contact communication type (`cellular`, `telephone`) |
| `month` | `month` | Categorical | Last contact month of year (`mar`, `apr`, `may`, `jun`, `jul`, `aug`, `sep`, `oct`, `nov`, `dec`) |
| `day_of_week` | `day_of_week` | Categorical | Last contact day of the week (`mon`, `tue`, `wed`, `thu`, `fri`) |
| `duration` | `duration` | Numeric (int64) | Last contact duration, in seconds. Highly predictive of benchmark outcome. |
| `campaign` | `campaign` | Numeric (int64) | Number of contacts performed during this campaign for this client |
| `pdays` | `pdays` | Numeric (int64) | Number of days that passed after the client was last contacted from a previous campaign (`999` means client was not previously contacted) |
| `previous` | `previous` | Numeric (int64) | Number of contacts performed before this campaign and for this client |
| `poutcome` | `poutcome` | Categorical | Outcome of the previous marketing campaign (`failure`, `nonexistent`, `success`) |
| `emp.var.rate` | `emp_var_rate` | Numeric (float64) | Employment variation rate - quarterly indicator |
| `cons.price.idx` | `cons_price_idx` | Numeric (float64) | Consumer price index - monthly indicator |
| `cons.conf.idx` | `cons_conf_idx` | Numeric (float64) | Consumer confidence index - monthly indicator |
| `euribor3m` | `euribor3m` | Numeric (float64) | Euribor 3 month rate - daily indicator |
| `nr.employed` | `nr_employed` | Numeric (float64) | Number of employees - quarterly indicator (in thousands) |
| `y` | `y` | Categorical | Has the client subscribed to a term deposit? (`yes`, `no` - Target Variable) |

### Engineered Attributes (Section 2, Step 4)
| Column | Data Type | Formula / Logic | Domain Significance |
|---|---|---|---|
| `age_group` | Categorical | Binned `age`: `<30`, `30-44`, `45-59`, `60+` | Captures life-stage differences in investment propensity |
| `previously_contacted` | Categorical | `yes` if `pdays != 999` else `no` | Separates first-time targets from recurring customer follow-ups |
| `duration_min` | Numeric (float64) | `round(duration / 60, 2)` | Standardizes call duration into human-interpretable minute units for Power BI |

---

## 4. Reason for Dataset Selection
1. **Size and Authenticity:** Public, benchmark dataset with 41,188 records (well above the 3,000-row minimum).
2. **Balanced Feature Space:** Features 10 continuous numeric features and 11 categorical features with varying cardinatlities (meeting the 6 numeric and 4 categorical requirements).
3. **Macroeconomic Indicators:** Contains time-varying macroeconomic signals (`euribor3m`, `emp_var_rate`, `cons_price_idx`) with high inter-correlations, providing a robust benchmark to test whether generative models (e.g. Gaussian Copula) preserve complex real-world covariance structures.
4. **Clear Target Metric:** A well-defined binary classification target (`y`) for evaluating predictive fidelity across real vs. synthetic regimes.

---

## 5. Analytical Questions
1. **Client Demographics:** Which client characteristics (age group, job category, education level, marital status) are most strongly associated with term deposit subscription?
2. **Campaign Dynamics:** How do call duration (`duration_min`) and repeated contact frequency (`campaign`) correlate with conversion success? At what contact threshold does conversion experience diminishing returns?
3. **Timing & Channel Efficiency:** Which months, weekdays, and contact channels (`cellular` vs. `telephone`) achieve the highest success rates?
4. **Macroeconomic Influence:** How do interest rates (`euribor3m`), employment growth (`emp_var_rate`), and consumer confidence (`cons_conf_idx`) influence consumer willingness to lock funds into term deposits?
5. **Historical Campaign Carryover:** Does prior campaign success (`poutcome = success`) significantly increase the probability of subscription in the current campaign?
