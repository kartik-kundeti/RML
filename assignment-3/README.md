# Individual Assignment 3 – DNSC 6330 Responsible Machine Learning

## Purpose of the Analysis

This notebook conducts a formal disparate impact audit on the COMPAS recidivism risk score prediction model. Building directly on the models trained in Assignments 1 and 2, the audit applies three structured tasks: AIR and Marginal Effect computation using both manual calculations and the solas-ai library, intersectional fairness analysis across race-sex subgroups, and FPR/FNR disparity testing with statistical significance tests.

## What the Notebook Does

The analysis is organized into four tasks.

The first task covers AIR and Marginal Effect (ME) computation. Selection rates (the probability of being predicted low-risk) are computed for each racial group. AIR is calculated as the ratio of each group's selection rate to the Caucasian reference group's selection rate. ME is the absolute difference. Results are computed both manually and cross-validated using the `solas-ai` library to ensure correctness. Groups with AIR below the EEOC 0.80 threshold are flagged as legally actionable.

The second task covers intersectional fairness analysis. Race and sex are combined into joint subgroups (e.g., African-American Male, Caucasian Female) to detect disparities that race-only or sex-only analysis might obscure. AIR is computed for each intersectional group relative to Caucasian Males as the reference. Groups with fewer than 30 observations are flagged and excluded from substantive conclusions.

The third task covers FPR and FNR disparity testing. False positive rates and false negative rates are computed by race for both the Logistic Regression and Gradient Boosted Tree models. Two-sided z-tests from `statsmodels` are used to assess whether disparities relative to the Caucasian baseline are statistically significant at p < 0.05.

The fourth task covers visualization. A publication-quality horizontal bar chart displays FPR and FNR by race for the GBT model, with African-American defendants highlighted, a Caucasian reference line, and significance stars on statistically significant bars.

## Key Findings

African-American male defendants are cleared (predicted low-risk) at only 52.7% of the rate of Caucasian male defendants, well below the EEOC 0.80 threshold. Both African-American males (AIR = 0.527) and African-American females (AIR = 0.643) fall below the threshold, indicating the disparity is driven by race rather than sex alone. FPR disparities for African-American defendants are statistically significant under both models.

## Python Libraries Used

* `pandas`, `numpy` — data manipulation and metric calculations
* `scikit-learn` — model training and evaluation (`LogisticRegression`, `GradientBoostingClassifier`)
* `solas-ai` (`solas\_disparity`) — AIR and ME computation with pairwise comparison tables
* `statsmodels` — two-sided z-tests for FPR and FNR disparity (`proportions\_ztest`)
* `matplotlib` — bar chart visualization of error rate disparities

## Instructions for Reproducing Results

**Step 1:** Open the notebook in Google Colab or a local Jupyter environment with Python 3.

**Step 2:** Install required libraries if not already present:

```
pip install solas-ai statsmodels
```

**Step 3:** No manual data download is needed. The COMPAS dataset is loaded directly from ProPublica's GitHub repository via URL.

**Step 4:** Run all cells from top to bottom. All random states are fixed to 42 to ensure reproducibility.

## Data Source

ProPublica COMPAS Analysis - Broward County two-year recidivism cohort.  
URL: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`

