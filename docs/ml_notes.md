# Optional ML extension notes

## Purpose and data contract

The task classifies CVD_ANY in the BRFSS 2023 complete-case sample. CVD_ANY is a respondent's self-reported history of ever being told they had a heart attack, angina/coronary heart disease, or stroke. It is not a future CVD outcome. The positive share is 12.35% in the unweighted frozen sample.

The frozen file SHA-256 is 90f7fac9e1a57e2ed0dd89878a476b51056af2dc79996408e6de2ddc751b881d; see docs/d3_outputs/ml_data_contract.md for the definition and source handoff. X contains exactly: HTN_FLAG, CHOL_FLAG, DIABETES_FLAG, OBESITY_FLAG, SMOKING_FLAG, INACTIVE_FLAG, _AGE80, _SEX. No MI / CHD / stroke component or derived outcome field is included. RiskCount and survey design fields are excluded.

## Split and models

An 80/20 stratified train/test split used seed 42. The classification threshold is 0.50 for both models. Logistic Regression used standardized features, maximum 2,000 iterations and no class weighting. Random Forest: min_samples_leaf was tuned on a 50,000-row training subsample (validation average precision over [10, 50]); the selected model (n_estimators=30, max_depth=8, min_samples_leaf=50, max_features='sqrt', max_samples=0.75) was then fit on the full training split of 257,582 rows. The test set was held aside until final evaluation. All metrics below are unweighted and describe this random holdout, not a weighted population estimate.

## Held-out results

Test rows: 64,396; test positive cases: 7,953 (12.35%).

| Model | threshold | accuracy | precision | recall | F1 | ROC-AUC | average precision | test rows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.500 | 0.876 | 0.477 | 0.031 | 0.059 | 0.793 | 0.325 | 64,396 |
| Random Forest | 0.500 | 0.877 | 0.531 | 0.002 | 0.004 | 0.795 | 0.325 | 64,396 |

## What the default threshold shows

At the fixed 0.50 threshold, Logistic Regression recall is 3.1% and Random Forest recall is 0.2%; both miss most positive test labels. Accuracy (87.6% and 87.7%) is close to the all-negative majority-class accuracy of 87.6%. ROC-AUC describes ranking, not whether the default labels are suitable for screening. This run does not support a screening use.

Confusion matrices: [PNG](../figures/ml_confusion_matrix.png) and [SVG](../figures/ml_confusion_matrix.svg). Rows are observed labels and columns are predicted labels.

## Reading the models: thresholds, coefficients and importance

**Threshold grid (Logistic Regression, held-out test set).** The 0.50 default is a poor operating point for a 12% outcome. The grid below is only a fixed set of thresholds used to read the trade-off; no threshold was selected on the test set.

| threshold | share flagged | precision | recall |
|---|---:|---:|---:|
| 0.50 | 0.8% | 0.477 | 0.031 |
| 0.30 | 10.1% | 0.374 | 0.305 |
| 0.20 | 22.9% | 0.305 | 0.566 |
| 0.15 | 32.0% | 0.271 | 0.702 |
| 0.12 | 39.7% | 0.246 | 0.792 |
| 0.10 | 45.1% | 0.230 | 0.840 |

At a threshold of 0.12, close to the base rate, the model flags 39.7% of the test sample and finds 79.2% of reported-CVD cases, but only 24.6% of those flagged report CVD (about 4.1 people flagged per true case). Ranking quality is real (average precision 0.325 against a base rate of 12.35%) but modest, so the model cannot pick out individuals.

**Coefficients (standardized Logistic Regression).** Associations in this survey, not causes.

| feature | one SD of the input | odds ratio per +1 SD |
|---|---:|---:|
| _AGE80 | 16.81 | 2.40 |
| HTN_FLAG | 0.50 | 1.42 |
| CHOL_FLAG | 0.49 | 1.29 |
| DIABETES_FLAG | 0.36 | 1.23 |
| SMOKING_FLAG | 0.31 | 1.21 |
| INACTIVE_FLAG | 0.42 | 1.20 |
| OBESITY_FLAG | 0.47 | 1.02 |
| _SEX | 0.50 | 0.78 |

**Permutation importance.** In the Logistic Regression the largest drop in test ROC-AUC comes from _AGE80 (0.136), about 5.1 times the next input, HTN_FLAG (0.027). The input with the largest odds ratio per standard deviation is _AGE80 (2.40). Figure: [PNG](../figures/ml_interpretation.png) and [SVG](../figures/ml_interpretation.svg).

This agrees with the D3 finding that the priority groups are mainly older groups: the model's ranking is driven mostly by age, with the other indicators adding smaller amounts.

## Limitations and use

* This is classification of a same-survey, already-reported diagnosis history. The survey is cross-sectional; it gives no event timing. Current indicators may have been measured after diagnosis. The model does not estimate future disease, diagnose anyone, validate screening or support care decisions.
* Outcomes and indicators are self-reported or derived from self-reported answers. Measurement error and the project's simplified definitions remain.
* Complete-case selection removes respondents with unknown outcome, age or any of the six indicators. The retained sample is older and has higher reported-CVD prevalence than excluded respondents, so the result may not represent people missing those fields.
* The split and metrics are unweighted; the holdout is drawn from the same 2023 survey sample. There is no external, future-year or geography-based validation, no calibration assessment, and no subgroup fairness analysis. Accuracy, precision and recall depend on sample and threshold.
* _AGE80, _SEX and health status are sensitive predictors. Do not use this model to determine access to care or outreach eligibility. No race/ethnicity feature or subgroup validation is included.

This is an optional educational extension. It does not replace the survey-weighted D3 analysis, required core charts or recommendation. Given the 3.1% and 0.2% recall at the fixed threshold, the team presents it last, after the required parts, as a bonus that supports ranking groups rather than screening individuals; the full tables are in the slide appendix (A3).
