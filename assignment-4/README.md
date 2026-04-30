# Individual Assignment 4 – DNSC 6330 Responsible Machine Learning

## Purpose of the Analysis

This notebook evaluates model robustness and generalization on the COMPAS recidivism dataset, continuing directly from the pipeline established in prior assignments. It applies the five-question framework from Lecture 04 to assess whether the trained Logistic Regression and Gradient Boosted Tree models remain reliable and fair when evaluated beyond their training distribution.

## What the Notebook Does

The analysis follows the Lecture 04 live coding structure.

The first stage replicates the preprocessing pipeline from earlier assignments, including factor creation with explicit reference levels (Caucasian, Male, 25–45 age group) and an 80/20 stratified train-test split.

The second stage trains both a Logistic Regression and a Gradient Boosted Tree using the same `Pipeline` and `ColumnTransformer` architecture as before, ensuring consistency across assignments.

The third stage runs the fairness audit using the `solas-ai` library. AIR and Marginal Effect are computed by race and by sex, comparing each group's selection rate against the respective reference group (Caucasian for race, Male for sex). Results from manual calculations are cross-validated against `solas-ai` output.

The fourth stage evaluates generalization and distribution drift. Input-level drift is measured using PSI and KS tests on numeric features; high-dimensional joint drift is measured using MMD²; and score-level drift is measured on predicted probabilities between train and test. Slice-based evaluation computes performance metrics per subgroup. The key finding is that no meaningful drift is detected — PSI is below 0.01, KS p-values exceed 0.05, and MMD² is near zero — reflecting a stable in-sample validation regime. The notebook notes this should not be interpreted as guaranteed robustness under real-world deployment conditions.

## Key Findings

The solas-ai audit confirms the AIR findings from Assignment 3 under the standardized pipeline with correct reference levels. Input feature distributions, joint feature structure, and predicted score distributions all remain stable between train and test (PSI < 0.01, near-zero MMD²), confirming an absence of distribution shift within this in-sample evaluation setting. The notebook cautions that this result does not guarantee robustness under real-world covariate or concept drift.

## Python Libraries Used

* `pandas`, `numpy` — data manipulation
* `scikit-learn` — model training, preprocessing pipelines (`LogisticRegression`, `GradientBoostingClassifier`, `Pipeline`, `ColumnTransformer`, `StandardScaler`, `OneHotEncoder`)
* `solas-ai` (`solas\_disparity`) — AIR and ME audit by race and sex
* `matplotlib` — performance and fairness visualizations

## Instructions for Reproducing Results

**Step 1:** Open the notebook in Google Colab or a local Jupyter environment with Python 3.

**Step 2:** Install required libraries if not already present:

```
pip install solas-ai
```

**Step 3:** No manual data download is needed. The COMPAS dataset is loaded directly from ProPublica's GitHub repository via URL.

**Step 4:** Run all cells from top to bottom. All random states are fixed to 42 to ensure reproducibility.

## Data Source

ProPublica COMPAS Analysis - Broward County two-year recidivism cohort.  
URL: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`

