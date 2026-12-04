# Censoring in the heart failure clinical records

How many of these patients die within 180 days, and what does the follow-up column do to a classifier?

## Data
Heart Failure Clinical Records, UCI Machine Learning Repository (id 519), CC BY 4.0: 299 patients, 13 columns, no missing values. 96 patients died during follow-up. 107 left follow-up alive on or before day 180. The notebook downloads the file from UCI.

## Method
Kaplan-Meier survival with Greenwood intervals, a log-rank test across ejection fraction groups, a Cox model (Breslow ties, Newton's method) on age, ejection fraction and log serum creatinine, and ROC AUC from 5-fold cross-validation repeated 10 times. The survival estimators are written out in numpy.

## Death by day 180

| Approach | Estimate |
|---|---|
| Count early-censored patients as survivors | 29.8% |
| Drop early-censored patients | 46.4% |
| Kaplan-Meier (95% CI 28.8% to 41.1%) | 34.6% |

With no assumption about the censored patients, the risk can only be bounded between 29.8% and 65.6%.

![Kaplan-Meier curves](figures/02_km_by_ef.png)

By ejection fraction, estimated death by day 180 is 55.7% (30% or lower, 95% CI 44.7 to 67.4), 22.6% (31 to 44%, CI 15.8 to 31.6) and 28.3% (45% or higher, CI 18.0 to 42.7). Log-rank chi-square 31.3 on 2 df, p = 1.6e-07.

## Cox model

| Covariate | Hazard ratio (95% CI) |
|---|---|
| Age, per 10 years | 1.51 (1.26 to 1.80) |
| Ejection fraction, per 10 points | 0.65 (0.53 to 0.80) |
| Serum creatinine, per doubling | 1.95 (1.49 to 2.54) |

Refitting before and after day 44 gives ejection fraction hazard ratios of 0.84 and 0.45 (z for the difference 2.8). Proportional hazards looks doubtful for this covariate, so the single figure above is an average over time.

## The follow-up column

| Features | Logistic regression AUC | Random forest AUC |
|---|---|---|
| Clinical columns only | 0.77 | 0.79 |
| Clinical columns + time | 0.87 | 0.92 |
| Time alone | 0.84 | 0.85 |

`time` is known only after follow-up ends, and death ends follow-up early. A model that uses it cannot be applied on the day of a visit.

## Limits
299 patients from two hospitals in Faisalabad, Pakistan, followed in 2015. The survival estimates assume censoring is unrelated to risk, and the file does not say why follow-up ended. Late estimates rest on few patients. The ejection fraction cut points are a convenience, three covariates is a small model, and the proportional hazards check is rough. This is not a clinical tool.

## Files
- `heart_failure_censoring.ipynb`: executed notebook
- `figures/`: charts from the notebook
- `cards/`: summary graphics
- `estimates_180d.csv`, `km_by_ef.csv`, `cox_hazard_ratios.csv`, `auc_time_column.csv`

## Run it
```
pip install numpy pandas scipy matplotlib scikit-learn jupyter
jupyter notebook heart_failure_censoring.ipynb
```

## References
Dataset: https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records

Ahmad, T. et al. (2017). Survival analysis of heart failure patients: a case study. PLOS ONE 12(7): e0181001.

Chicco, D. and Jurman, G. (2020). Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. BMC Medical Informatics and Decision Making 20: 16.
