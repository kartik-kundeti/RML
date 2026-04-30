# Individual Assignment 1 – DNSC 6330 Responsible Machine Learning

## Purpose of the Analysis

This notebook replicates the ProPublica COMPAS recidivism analysis by translating the full analytical workflow from R into Python. The analysis includes exploratory data analysis (EDA), data preprocessing, feature construction, logistic regression modeling, and model evaluation.

## What the Notebook Does

The analysis proceeds in four stages.

The first stage covers data loading and cleaning. The raw COMPAS dataset is loaded directly from ProPublica's GitHub repository. Rows are filtered to remove records with implausible arrest timing, invalid recidivism flags, ordinance-level charges, and missing scores, leaving a working sample of approximately 6,172 defendants.

The second stage covers exploratory analysis. Demographic breakdowns are computed for race, sex, and age category. Decile score distributions are compared side by side for Black and White defendants using histograms, revealing a clear rightward skew for Black defendants.

The third stage covers logistic regression modeling. A logistic regression is fit to predict high versus low COMPAS scores using race, sex, age category, prior counts, charge degree, and actual two-year recidivism as predictors. The model is used to assess whether race remains a statistically significant predictor of score assignment after controlling for legally relevant factors.

The fourth stage covers fairness evaluation. Predicted classes are generated at a 0.5 threshold and a confusion matrix is computed overall and broken down by race. False positive rates (FPR) and false negative rates (FNR) are then compared across racial groups using Caucasian defendants as the baseline, surfacing disparities in the kinds of errors the model makes for different populations.

## Python Libraries Used

* `pandas` — data loading, filtering, and transformation
* `numpy` — numerical operations and probability calculations
* `matplotlib` — histogram visualizations of decile score distributions
* `statsmodels` — logistic regression via `statsmodels.formula.api`

## Instructions for Reproducing Results

**Step 1:** Open the notebook in Google Colab or a local Jupyter environment with Python 3.

**Step 2:** No manual data download is needed. The dataset is loaded directly from ProPublica's GitHub repository via URL.

**Step 3:** Install any missing libraries if running locally:

```
pip install statsmodels
```

**Step 4:** Run all cells from top to bottom. All random states are fixed to ensure reproducibility.

## Data Source

ProPublica COMPAS Analysis - Broward County two-year recidivism cohort.  
URL: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`

