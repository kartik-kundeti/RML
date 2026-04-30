# Memorandum

**To:** Court Auditor

**Re:** Explainability Audit of the COMPAS Replacement Model

**Date:** March 29, 2026

---

This memorandum presents the findings from applying three explanation methods to a gradient-boosted classifier trained on the COMPAS dataset. It outlines what the model appears to have learned, the limitations of the methods used, and recommendations for ongoing monitoring.

## What the Explanations Indicate

Both SHAP and LIME consistently identify prior arrest history and age as the primary drivers of high-risk predictions across the four individuals analyzed. SHAP values show that higher prior counts increase predictions relative to the average, while older age reduces them. Counterfactual analysis further demonstrates that predictions can be changed by adjusting `priors_count` or `crime_factor` alone, without requiring changes to `race_factor` or `gender_factor`. This is a necessary condition for ruling out direct proxy discrimination on those attributes, although it does not by itself establish overall fairness.

## Limitations of the Methods Used

No single explanation method is sufficient on its own. LIME focuses on local fidelity and does not guarantee alignment with the model's global behavior, which can result in variation in feature rankings across runs. SHAP provides stronger theoretical guarantees, but its marginalization approach assumes feature independence, an assumption that may not hold for this dataset. Neither method supports causal interpretation. For instance, a positive SHAP value for `priors_count` indicates that the feature contributed to increasing the prediction above the average, but it does not imply that modifying it would change the outcome. The counterfactuals satisfy proximity and prediction accuracy, but they do not fully meet the criteria of diversity or plausibility as defined by Dandl et al.

## Recommendation

Transparency is necessary for alignment, but it is not sufficient on its own. These explanations should be incorporated into a structured and documented audit process rather than treated as a one-time compliance exercise. At a minimum, the model should be regularly monitored for disparities in error rates across racial groups, and the realism and availability of counterfactual recourse should be continuously validated as the model is updated.