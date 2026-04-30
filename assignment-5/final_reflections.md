# **Final Reflection**

## **Highest-Risk Finding**

The single highest-risk finding across all three parts is the label-flip poisoning attack, specifically the variant targeting African-Americans. By the time 30% of high-risk African-American training labels are flipped, AIR has risen to 3.010, meaning African-American defendants are being flagged at false positive rates more than three times that of Caucasian defendants, while AUC has only dropped by 0.4pp. A model owner monitoring only predictive performance would have no indication anything is wrong.

## **Proactive Mitigation: Label Auditing Stratified by Protected Group**

The proactive mitigation is label auditing stratified by protected group at data ingestion. Concretely, this means flagging any training batch where the recidivism rate for a protected group deviates by more than two standard deviations from its historical baseline before the model is retrained. From the results in Q2, the AA recidivism rate in the training set drops steadily as poison rate increases, from FPR of 0.281 at baseline down to 0.097 at 30% poison rate. That kind of monotonic decline in a protected group's outcome rate is a detectable signal if one is constantly monitoring for it. This would catch the attack before a poisoned model ever gets deployed.

## **Reactive Mitigation: AIR Monitoring Dashboard**

The reactive mitigation is adding AIR to the standard monitoring dashboard alongside AUC, with an alert threshold set at AIR outside [0.80, 1.25]. From the Q2 results, AIR climbs to 2.134 at 15% poison rate and 3.010 at 30%, both of which would trigger escalating alerts well before the attack reaches its worst levels. A deployed AIR monitor checking each model retraining cycle would catch the fairness degradation even when AUC remains stable.

## **Disparate Impact of Mitigations**

Both mitigations are easier to implement for majority groups than minority groups. The label audit requires sufficient historical data volume per group to establish a reliable baseline rate. African-American defendants are well represented in COMPAS so this works here, but in datasets where a protected group is a small minority, the statistical power to detect label drift may be insufficient. The AIR monitor has the same limitation since it requires enough test set members per group to compute stable FPR estimates. In production settings with low-volume subgroups, both mitigations could give false assurance of safety while remaining statistically underpowered to detect an actual attack.