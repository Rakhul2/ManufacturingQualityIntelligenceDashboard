# Decision Log

This log documents every major decision made in this project: the problem it responded to, the options considered, what was chosen, why, and the business impact. This is the single best place to understand the reasoning behind the pipeline, not just its output.

---

## 1. Missing Value Threshold: 40%

**Problem**
32 of 590 raw sensors are missing a large fraction of their readings. Keeping every sensor risks poor quality imputation; dropping too aggressively risks losing real signal.

**Options Considered**
- Keep every sensor and impute all missing values
- Drop sensors above an arbitrary round threshold (20%, 50%)
- Drop sensors based on a natural gap in the missingness distribution

**Chosen Solution**
Drop sensors missing on more than 40% of units.

**Why**
The missingness distribution has a clean structural gap: the 32 affected sensors are missing on 46 to 91% of units, while every other sensor is missing on 17% or less. Any threshold between 20% and 45% removes exactly the same 32 sensors, so the choice is not sensitive to the precise cutoff — it reflects a real break in the data, not an arbitrary round number.

**Business Impact**
Removes unreliable sensors before they can distort later analysis, without discarding sensors that have only minor, recoverable gaps.

---

## 2. Zero Variance Feature Removal

**Problem**
Some sensors record effectively the same value on every unit and carry no information for distinguishing pass from fail.

**Options Considered**
- Keep all features regardless of variance
- Remove zero variance features

**Chosen Solution**
Removed 116 zero variance sensors.

**Why**
A feature with zero variance cannot possibly help a model distinguish pass from fail units — by definition it does not vary with the outcome. Removing it has no downside and reduces computational cost.

**Business Impact**
Simplifies every downstream model and analysis without any loss of predictive information.

---

## 3. Median Imputation, Not Mean

**Problem**
After dropping high missing and zero variance sensors, some sensors still have a small number of missing values that need to be filled in.

**Options Considered**
- Mean imputation
- Median imputation
- Model based imputation (for example, KNN or iterative imputation)

**Chosen Solution**
Median imputation.

**Why**
Fab sensor readings can contain outliers from equipment glitches. The mean is sensitive to those outliers; the median is not. Model based imputation was considered unnecessary complexity given how few values remain missing at this stage.

**Business Impact**
Keeps the cleaning pipeline simple, transparent, and robust to the kind of noisy readings expected from real production equipment.

---

## 4. Random Forest as the Primary Model

**Problem**
Need a model to rank which sensors are most associated with failure, working with 442 features that are frequently correlated with each other.

**Options Considered**
- Logistic Regression only
- Random Forest
- Gradient boosted trees

**Chosen Solution**
Random Forest as the primary model, with Logistic Regression kept as an interpretable baseline for comparison.

**Why**
Random Forest handles nonlinear sensor interactions, does not require feature scaling, and is robust to the heavy correlation between sensors observed during exploratory analysis. It also produces a built in feature importance ranking that can be independently checked with a statistical test. Gradient boosted trees were considered but add tuning complexity not justified by the size of this dataset.

**Business Impact**
Produces a usable importance ranking directly, without needing extensive hyperparameter tuning to get a reasonable first result.

---

## 5. Class Weight Balancing, Not SMOTE

**Problem**
The failure class is only about 6.6% of units. A model trained without adjustment will strongly favor predicting "pass" for everything.

**Options Considered**
- Leave the model unadjusted
- Use class_weight="balanced"
- Use SMOTE or another oversampling technique to synthesize additional failure examples

**Chosen Solution**
class_weight="balanced" for both the Random Forest and Logistic Regression models.

**Why**
Balanced class weights are a one line, easily explained adjustment: the model is penalized more for misclassifying the minority class during training, without inventing synthetic data points. SMOTE is a reasonable alternative worth testing in a future iteration, but it adds a layer of synthetic data complexity that was not necessary to get an honest first read on model performance and feature importance.

**Business Impact**
Keeps the modeling choice simple and explainable to a non technical stakeholder, while still addressing the imbalance directly.

---

## 6. Stratified Train and Test Split

**Problem**
With only 104 total failure examples, a plain random split risks a test set with very few, or even zero, failure examples, making evaluation unreliable.

**Options Considered**
- Plain random split
- Stratified split preserving the failure rate in both sets

**Chosen Solution**
Stratified 75/25 split.

**Why**
Stratification guarantees both the training and test sets keep close to the same 6.6% failure rate, so evaluation metrics on the held out set are meaningful rather than an artifact of an unlucky split.

**Business Impact**
Makes the reported model performance trustworthy rather than a number that could swing wildly based on which units happened to land in the test set.

---

## 7. ROC AUC and Average Precision, Not Accuracy

**Problem**
With a 6.64% failure rate, a model that predicts "pass" for every unit would already score about 93% accuracy while being completely useless.

**Options Considered**
- Report accuracy
- Report ROC AUC and average precision instead

**Chosen Solution**
ROC AUC and average precision are the primary reported metrics, with accuracy intentionally not used as the headline number.

**Why**
ROC AUC measures how well the model ranks units by risk regardless of threshold, and average precision accounts directly for the class imbalance. Both give an honest picture of model skill; accuracy would misrepresent it.

**Business Impact**
Prevents the project from reporting a number that looks impressive but would be actively misleading to an engineering team deciding whether to trust the model.

---

## 8. Reporting a Tuned Classification Threshold

**Problem**
At the default 0.5 probability threshold, the model's recall on the failure class is 0% — it never assigns any unit a raw failure probability above 0.5, which is expected given the class imbalance even with balanced class weights.

**Options Considered**
- Report only the default threshold result
- Pick and report a single "better" threshold as if it were the correct answer
- Report the trade off between precision and recall across thresholds, and pick one defensible operating point

**Chosen Solution**
Report both the default threshold behavior (recall 0%) and a tuned threshold chosen to maximize F1 (0.105), showing the resulting precision and recall trade off explicitly.

**Why**
Which threshold to use in production is a business decision about inspection capacity, not a purely statistical one. Rather than hide the default threshold's poor recall or silently pick one threshold and present it as definitive, both are shown so the reader understands the real trade off being made.

**Business Impact**
Gives engineering teams the actual information needed to decide how aggressively to flag units for inspection, instead of a single number that hides the cost of that choice.

---

## 9. Mann Whitney U Test for Statistical Validation

**Problem**
A Random Forest can assign importance to a sensor due to noise or correlation with a genuinely causal sensor, especially with only 104 historical failure examples. The model's importance ranking needs an independent check.

**Options Considered**
- Trust the model's importance ranking as is
- Use a t test to compare pass and fail distributions for each sensor
- Use a Mann Whitney U test

**Chosen Solution**
Mann Whitney U test for every cleaned sensor.

**Why**
A t test assumes roughly normally distributed data, which is not guaranteed for fab sensor readings. Mann Whitney U is a non parametric, rank based test that does not require that assumption, making it a more robust choice given the small and possibly skewed failure group.

**Business Impact**
Provides an independent, statistically grounded check on the model's findings, so engineering is not asked to trust a single method's opinion.

---

## 10. Benjamini Hochberg Correction Across All 442 Sensors

**Problem**
Testing 442 sensors independently at a significance level of 0.05 would be expected to produce roughly 22 false positives by chance alone.

**Options Considered**
- Test only the model's top 15 sensors, uncorrected
- Test all 442 sensors, uncorrected
- Test all 442 sensors with a false discovery rate correction

**Chosen Solution**
Benjamini Hochberg false discovery rate correction, applied across all 442 sensors, with the model's top 15 then checked for overlap with the corrected significant set.

**Why**
Testing only the top 15 in isolation would be circular — it only checks whether the model agrees with itself. Correcting across all 442 sensors before checking overlap is a stronger, more honest validation that the resulting shortlist reflects a real effect rather than chance.

**Business Impact**
The final 7 sensor shortlist handed to engineering has passed both a predictive test and an independently corrected statistical test, making it a genuinely defensible basis for recalibration or monitoring decisions.
