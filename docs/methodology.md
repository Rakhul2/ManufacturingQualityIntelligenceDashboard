# Methodology

This document describes the technical process behind each stage of the pipeline: the objective, why the step was necessary, the techniques used, and the output produced. For the reasoning behind specific choices, see [decision_log.md](decision_log.md).

---

## Stage 1: Business Understanding

**Objective**
Frame the problem before touching data: what is being solved, for whom, and what does success look like.

**Why**
Every later technical decision needs to be justifiable against a concrete business objective, not just a modeling metric.

**Output**
A documented problem statement, objectives, and success criteria in [01_business_understanding.ipynb](../notebooks/01_business_understanding.ipynb).

---

## Stage 2: Data Understanding

**Objective**
Establish the raw shape, structure, and quality issues in the dataset before any values are dropped or changed.

**Techniques Used**
- Shape and dtype inspection
- Class balance check on the Pass/Fail label
- Per sensor missing value percentage report
- Zero and near zero variance check

**Output**
Confirmed: 1,567 units, 590 raw sensors, 6.64% failure rate, 32 sensors with more than 40% missing values, 116 sensors with zero variance.

---

## Stage 3: Data Cleaning

**Objective**
Produce a reliable, complete, reproducible dataset for all downstream analysis.

**Techniques Used**
- Drop sensors missing on more than 40% of units
- Drop sensors with zero variance
- Median imputation of remaining missing values

**Output**
A cleaned dataset with 442 sensors and zero remaining missing values, saved to `data/processed/secom_cleaned.csv`. This is the single dataset every later notebook loads.

---

## Stage 4: Exploratory Analysis

**Objective**
Understand distributional structure before feature selection or modeling: sensor scale variety, correlation structure, and whether any single sensor visibly separates pass from fail units.

**Techniques Used**
- Standard deviation distribution across sensors, log scaled
- Pairwise absolute correlation matrix
- Standardized mean gap ranking between pass and fail groups, with boxplot visualization of the top candidates

**Output**
Confirmed sensor scales vary by several orders of magnitude (informing the choice to use a scale invariant model), found 271 sensor pairs correlated above 0.95 (informing the choice of a model based rather than univariate feature ranking), and confirmed no single sensor cleanly separates the classes (motivating a multivariate model plus formal statistical validation rather than simple threshold rules).

---

## Stage 5: Feature Engineering

**Objective**
Produce a ranked shortlist of sensors most associated with failure.

**Techniques Used**
- Stratified 75/25 train and test split
- Random Forest with class_weight="balanced", 400 estimators
- Feature importance extraction and ranking

**Output**
A ranked list of all 442 sensors by Random Forest importance, with the top 15 saved separately to `data/processed/feature_importance_top15.csv`.

---

## Stage 6: Model Building

**Objective**
Honestly evaluate how well the sensor data can detect failures.

**Techniques Used**
- 5 fold stratified cross validation comparing Random Forest and Logistic Regression, scored on ROC AUC and average precision
- Final Random Forest fit on the training set, evaluated once on the untouched holdout set
- Precision recall curve analysis to select a tuned classification threshold maximizing F1

**Output**
Holdout ROC AUC of 0.816, average precision of 0.234. Default threshold recall of 0% on the failure class, tuned threshold (0.105) recall of 57.7% and precision of 27.8%. All metrics saved to `data/processed/model_metrics.json`.

---

## Stage 7: Statistical Validation

**Objective**
Independently confirm whether the model's top ranked sensors show a genuine distributional difference between pass and fail units, correcting for the number of sensors tested.

**Techniques Used**
- Mann Whitney U test comparing pass and fail distributions for every one of the 442 cleaned sensors
- Benjamini Hochberg false discovery rate correction across all 442 tests
- Cross check between the corrected significant set and the model's top 15 importance ranking

**Output**
7 of the model's top 15 sensors are confirmed significant after correction: S59, S103, S33, S21, S477, S341, S510. Full results saved to `data/processed/statistical_validation.json` and `data/processed/mann_whitney_all_sensors.csv`.

---

## Stage 8: Dashboard and Communication

**Objective**
Present the cleaning pipeline, model performance, and validated findings in a form a process engineer or hiring manager can explore without reading code.

**Techniques Used**
- Single file interactive dashboard (`dashboard/index.html`) built on the artifacts saved by every notebook above, with no hardcoded numbers
- A Dashboard View / Interview Mode toggle, surfacing the reasoning behind each section inline

**Output**
The live dashboard at the link in the main [README](../README.md), plus this documentation set.
