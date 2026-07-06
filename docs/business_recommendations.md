# Business Recommendations

This document translates the technical findings into concrete, actionable recommendations for a manufacturing engineering team. Sensor IDs are referenced numerically, the way an analyst would communicate with engineers who know what those IDs map to on the physical line.

---

## 1. Prioritize Monitoring on the 7 Validated Sensors

Sensors S59, S103, S33, S21, S477, S341, and S510 are both ranked highly important by a predictive model and independently confirmed to differ significantly between pass and fail units, after correcting for testing all 442 sensors at once.

**Recommendation:** direct engineering attention to these 7 sensors first when investigating failure spikes, rather than reviewing sensors ad hoc. Consider tighter control limits or more frequent calibration checks specifically on this shortlist.

## 2. Treat the Remaining Top 15 Sensors as Secondary Leads, Not Confirmed Causes

8 of the model's top 15 sensors by importance did not survive statistical correction. This does not mean they are irrelevant, but their apparent importance may reflect noise or correlation with one of the 7 validated sensors rather than an independent effect.

**Recommendation:** deprioritize these relative to the validated 7, but do not discard them outright — they are reasonable candidates for a second investigation pass if the validated sensors alone do not fully explain a given failure incident.

## 3. Use the Model as a Prioritization Tool, Not an Automated Reject Gate

At a business relevant operating threshold, the classification model catches roughly 58% of failures while flagging some pass units for unnecessary extra inspection (27.8% precision on flagged units). At the default threshold, it misses essentially all failures.

**Recommendation:** deploy this model to flag units for additional inspection or engineering review, not to automatically reject units. The threshold used to decide how many units get flagged should be set by engineering based on available inspection capacity, not defaulted.

## 4. Expand the Failure Sample Before Trusting the Model for High Stakes Decisions

The entire model and validation rest on only 104 historical failure examples. Small sample size limits how confidently these findings generalize to future production runs.

**Recommendation:** treat current findings as a strong starting hypothesis, and re run this same pipeline once more failure data accumulates, to confirm the validated sensor list remains stable over time.

## 5. Consider Root Cause Investigation Resourcing Around the Validated Shortlist

Given a short, statistically defensible list of 7 sensors rather than 590, engineering time for physical root cause investigation (equipment inspection, recalibration, maintenance scheduling) can be concentrated rather than spread thin.

**Recommendation:** use the validated shortlist as the starting point for the next scheduled maintenance or calibration review cycle, rather than a full sweep of all process sensors.

## 6. Revisit Class Imbalance Handling If Deploying Continuously

This project used class weight balancing as a simple, explainable first approach. If this model moves toward continuous production use, it is worth testing oversampling techniques such as SMOTE, and comparing performance against the current baseline, since more training data and more sophisticated balancing may improve recall without sacrificing precision.

**Recommendation:** treat this as a natural next iteration once the pipeline has stakeholder buy in, not a blocking requirement for the current shortlist to be useful.
