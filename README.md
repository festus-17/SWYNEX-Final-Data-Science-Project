# Pima Indians Diabetes: End-to-End Data Science Project

SWYNEX Technologies Data Science Internship. This project combines Tasks 1 to 3 into one documented notebook: problem statement, data preparation, EDA, modeling and conclusions.

## Problem statement
Can we predict whether a patient has diabetes from eight routine medical measurements? In screening, missing a sick patient is worse than a false alarm, so **recall** is the key metric. The goal is an honest baseline model that beats a dummy "always no" model.

## Dataset
- **Pima Indians Diabetes Database** (UCI / Kaggle, originally NIDDK): 768 women aged 21+, 8 measurements and a binary `Outcome` (1 = diabetes, 35% of patients).
- `data/raw.csv`: the original data. The whole project starts from this file.
- `data/clean.csv`: my first cleaned file (Task 1). It is only used in the leakage check.

## What the notebook covers
1. **Problem statement** and success criteria
2. **Data preparation:** impossible zeros treated as missing, duplicates and range checks, documented assumptions
3. **EDA:** class balance, distributions, statistical tests (Mann-Whitney U, Cohen's d), correlations, risk bands, Pregnancies/Age confounding
4. **Modeling:** stratified split, dummy baseline, Logistic Regression pipeline, metrics, cross-validation, feature importance, threshold tuning, leakage check
5. **Conclusions:** results, recommendations, limitations and next steps

## Key insights
| # | Insight | Evidence |
|---|---|---|
| 1 | Glucose is the strongest predictor | Diabetes rate 7% (<100), 28% (100-125), 59% (126+) |
| 2 | BMI sharply separates risk | 7% (normal) vs 46% (obese) |
| 3 | Age is non-linear; Pregnancies is tied to Age | Rate peaks at 41-50 (57%); correlation 0.54 |
| 4 | Classes are imbalanced (65% / 35%) | Always predicting "no" gives 65% accuracy |
| 5 | Insulin and SkinThickness are mostly missing | 49% and 30% |

## Results (test set, 154 patients)

| Metric | Dummy | Logistic Regression |
|---|---|---|
| Accuracy | 0.649 | 0.734 |
| Precision | 0.000 | 0.603 |
| Recall | 0.000 | 0.704 |
| F1 | 0.000 | 0.650 |
| ROC-AUC | 0.500 | 0.813 |

- **5-fold CV:** ROC-AUC 0.844 +/- 0.016, recall 0.701 +/- 0.039.
- **Threshold:** lowering the cut-off from 0.5 to 0.3 raises recall from 0.70 to 0.89 (precision 0.60 to 0.55).
- **Leakage check:** the first cleaned file (missing values filled using Outcome) inflates recall from 0.70 to 0.80.

## Limitations
- Moderate performance: 16 of 54 diabetic patients are missed at the default threshold.
- Small dataset and small test set.
- One population (Pima Indian women aged 21+).
- Insulin (~49%) and SkinThickness (~30%) are mostly missing.
- Linear model, but Age is non-linear.
- Associations only, not causation.

## Project structure
```
data/raw.csv                          original data
data/clean.csv                        first cleaned file (leakage check only)
notebooks/pima_diabetes_project.ipynb full project (executed, with outputs)
figures/                              12 saved charts
requirements.txt
README.md
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `notebooks/pima_diabetes_project.ipynb` and choose Run All.

## Author
Festus Otchere, [github.com/festus-17](https://github.com/festus-17)
