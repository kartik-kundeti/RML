# Memorandum

**To:** Office of Accountability

**Date:** April 5, 2026

---

This memo summarizes findings from a disparate impact audit of a gradient boosted tree model trained to predict COMPAS high-risk score designations using the COMPAS dataset (n = 6,172).

## Metrics Used

Adverse Impact Ratio (AIR), Marginal Effect (ME), and Standardized Mean Difference (SMD) were computed using the `solas-ai` library with Caucasian defendants as the reference group for Race and Male defendants for Sex. FPR and FNR disparities were tested for statistical significance using a two-sided two-proportion z-test.

## Key Findings

- **African-Americans** are predicted low-risk at only 42.0% versus 76.7% for Caucasian defendants (AIR = 0.56, ME = -0.329), well below the EEOC 0.80 threshold.
- Their FPR is 32.0% versus 8.6% for Caucasian defendants (z = 15.09, p < 0.001), wrongly flagged at nearly 3.7 times the rate.
- Their FNR of 18.4% is significantly lower than Caucasian defendants (53.9%, z = -16.10, p < 0.001), reflecting systematic overflagging.
- **Hispanic and Other defendants** have significantly elevated FNR (66.1% and 77.4% respectively, p < 0.001), indicating the model under-predicts risk for these groups.
- **Intersectional analysis** (race x sex) identifies African-American Male defendants as the most disadvantaged subgroup (AIR = 0.527, n = 2,626), followed by African-American Female defendants (AIR = 0.643, n = 549).

## Limitations

Native American and Asian subgroups have very small samples (n = 11 and n = 31) and are excluded from primary conclusions. The opposing FPR and FNR pattern is consistent with the Impossibility Theorem (Chouldechova, 2017): given differing base rates, no classifier can simultaneously satisfy calibration and error-rate parity.

## Conclusion

An AIR of 0.56 and statistically significant FPR disparity (p < 0.001) constitute prima facie evidence of disparate impact. The organization must demonstrate business necessity and assess whether a less discriminatory alternative exists before continued deployment.
