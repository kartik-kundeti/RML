# Individual Assignment 5 – DNSC 6330 Responsible Machine Learning

## Purpose of the Analysis

This notebook implements four adversarial attack pipelines on the COMPAS recidivism dataset, building directly on the models trained in Assignments 1 through 4. The goal is to evaluate how adversarial attacks affect both predictive performance and fairness metrics across racial groups, and to assess whether standard monitoring tools would detect these attacks. All pipelines are implemented from scratch following the NIST AI 100-2e2023 taxonomy.

## Lab Structure

|Part|Topic|Cells|
|-|-|-|
|Setup|Data loading, model retraining, fairness baseline|1–2|
|A|PGD Evasion Attack — FPR and AIR impact by race|3–4|
|B|Data Poisoning Loop — AUC and AIR degradation by target race|5–6|
|C|Membership Inference — LR vs. GBT, regularization sweep|7–8|

## What the Notebook Does

**Setup (Cells 1–2):** The COMPAS dataset is loaded and preprocessed using the Lecture 04 pipeline. Both Logistic Regression and Gradient Boosted Tree models are retrained. A clean-model fairness baseline is established recording FPR by race and AIR (Adverse Impact Ratio) for African-American versus Caucasian defendants as the reference point for measuring attack-induced degradation.

**Part A — PGD Evasion Attack (Cells 3–4):** A Projected Gradient Descent evasion attack is implemented for both LR (using analytic gradients) and GBT (using central finite-difference gradients). The attack is swept across ε ∈ {0.0, 0.25, 0.5, 1.0, 2.0}. For both models, FPR rises steadily for all racial groups as ε increases, and AIR converges toward 1.0 at ε=2.0 as both groups are uniformly pushed past the classification threshold. Neither model's AIR falls below the 0.80 threshold within the tested epsilon range. The GBT and LR produce identical FPR and AIR curves under the sweep, reflecting the shared decision boundary structure at these perturbation magnitudes.

**Part B — Data Poisoning Loop (Cells 5–6):** A label-flip poisoning attack is implemented targeting African-American defendants in one variant and Caucasian defendants in the other. Both variants are run across poison rates from 0% to 30%, and AUC and AIR degradation curves are plotted on the same axes. AUC never drops more than 0.6 percentage points across all poison rates for either variant, staying well within the 2pp monitoring threshold. AIR moves outside the \[0.80, 1.25] acceptable band at virtually every poison rate for both attacks. This means the stealth zone — where AUC stays stable but fairness degrades — spans the entire tested range of 0% to 30%, making a PSI-based drift monitor ineffective at detecting either attack.

**Part C — Membership Inference (Cells 7–8):** A shadow-model membership inference pipeline is implemented for both LR and GBT. Ten shadow models are trained per target model to simulate the confidence distributions of training members versus non-members. A meta-classifier is then trained on the resulting confidence gaps. LR achieves MI AUC = 0.497 and GBT achieves MI AUC = 0.500, both at the random baseline. Confidence-gap histograms for both models show near-complete overlap between member and non-member distributions, confirming the meta-classifier has no separable signal. An L2 regularization sweep on LR across C ∈ {0.01, 0.1, 1.0, 10.0} shows MI AUC ranging from 0.497 to 0.505 with no meaningful trend, confirming that regularization strength has no practical effect on membership inference vulnerability at this dataset size and feature count.

## Key Findings

The PGD attack is effective at saturating both models at large ε but does not reduce AIR below 0.80 — the fairness gap narrows as ε grows because both groups converge to FPR=1.0. The poisoning attack is the most dangerous finding: an adversary can corrupt up to 30% of targeted training labels without triggering an AUC-based monitor while pushing AIR well outside the acceptable fairness band throughout. The membership inference attack fails entirely for both models, with MI AUC at the random baseline for LR and GBT alike, indicating that the COMPAS dataset with 7 features does not produce the level of memorization needed for privacy leakage.

## Python Libraries Used

* `pandas`, `numpy` — data manipulation and attack implementation
* `scikit-learn` — model training, preprocessing, and evaluation (`LogisticRegression`, `GradientBoostingClassifier`, `StandardScaler`, `roc\_auc\_score`, `DecisionTreeClassifier`)
* `matplotlib` — attack-strength curves, ROC curves, and confidence-gap histograms
* `scipy` — supporting statistical computations

No external adversarial ML library is used. All attack pipelines are implemented from scratch.

## NIST Reference

Vassilev et al. (2024). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations.* NIST AI 100-2e2023. https://doi.org/10.6028/NIST.AI.100-2e2023

## Instructions for Reproducing Results

**Step 1:** Open the notebook in Google Colab or a local Jupyter environment with Python 3.

**Step 2:** No additional library installations are needed beyond the standard scientific Python stack (`scikit-learn`, `numpy`, `pandas`, `matplotlib`, `scipy`).

**Step 3:** No manual data download is needed. The COMPAS dataset is loaded directly from ProPublica's GitHub repository via URL.

**Step 4:** Run all cells from top to bottom. All random states are fixed to 42 to ensure reproducibility.

## Data Source

ProPublica COMPAS Analysis - Broward County two-year recidivism cohort.  
URL: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`

