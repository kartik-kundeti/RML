# Individual Assignment 2 – DNSC 6330 Responsible Machine Learning

## Purpose of the Analysis

This notebook extends the COMPAS analysis from Assignment 1 by adding model explainability and counterfactual reasoning. Two ML models- Logistic Regression and a Gradient Boosted Tree - are trained to predict high versus low COMPAS risk scores. Three post-hoc explanation methods are then applied to understand and critique the models' predictions from both a technical and governance perspective.

## What the Notebook Does

The analysis is structured in four stages.

The first stage covers data preparation and modeling. The same cleaned COMPAS dataset from Assignment 1 is used. A preprocessing pipeline is built with `ColumnTransformer` applying `StandardScaler` to numeric features and `OneHotEncoder` to categorical features. Both a Logistic Regression and a Gradient Boosted Tree are trained on an 80/20 train-test split, stratified by the target variable.

The second stage covers SHAP explanations. A SHAP `Explainer` is applied to the Gradient Boosted Tree. A beeswarm summary plot shows global feature importance across the test set. Four individuals are selected — the highest-risk and lowest-risk defendants from African-American and Caucasian subgroups — and waterfall plots show how each feature contributed to their individual predictions.

The third stage covers LIME explanations. A `LimeTabularExplainer` is fit on the encoded training data and used to generate local surrogate explanations for the same four individuals. LIME and SHAP attributions are compared side by side, and key points of alignment and divergence are documented. The analysis discusses why LIME's local fidelity approach and SHAP's coalition-based Shapley values can produce different feature rankings, and what this means for governance.

The fourth stage covers DiCE counterfactual explanations. Counterfactuals are generated for each of the four individuals using DiCE with a random method. `race\_factor`, `gender\_factor`, `age\_factor`, and `two\_year\_recid` are declared immutable. Only `priors\_count` and `crime\_factor` are permitted to vary. Generated counterfactuals are validated to ensure no immutable features were changed, and any violations are flagged explicitly.

## Key Findings

Across all four individuals, SHAP and LIME agree that prior arrest history and age are the strongest predictors of a high-risk score. The two methods diverge on secondary features, reflecting their different theoretical foundations. Counterfactual prediction reversals were achievable only through changes to `priors\_count` or `crime\_factor`, confirming that the model does not require immutable attribute changes to flip predictions for these individuals. The analysis also argues that producing explanations as one-time reports without embedded audit processes constitutes explanation washing.

## Python Libraries Used

* `pandas`, `numpy` — data manipulation
* `scikit-learn` — model training, preprocessing pipelines, and evaluation (`LogisticRegression`, `GradientBoostingClassifier`, `Pipeline`, `ColumnTransformer`, `StandardScaler`, `OneHotEncoder`)
* `shap` — global beeswarm and individual waterfall plots
* `lime` — local surrogate explanations via `LimeTabularExplainer`
* `dice-ml` — counterfactual explanations via the DiCE framework
* `matplotlib` — visualizations

## Instructions for Reproducing Results

**Step 1:** Open the notebook in Google Colab or a local Jupyter environment with Python 3.

**Step 2:** Install the required libraries if not already present:

```
pip install shap lime dice-ml
```

**Step 3:** No manual data download is needed. The COMPAS dataset is loaded directly from ProPublica's GitHub repository via URL.

**Step 4:** Run all cells from top to bottom. All random states are fixed to 42 to ensure reproducibility.

## Data Source

ProPublica COMPAS Analysis - Broward County two-year recidivism cohort.  
URL: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`

