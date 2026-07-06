# Manufacturing Quality Intelligence Dashboard

### End to End Failure Diagnostics for Semiconductor Manufacturing

[Live Dashboard](https://rakhul2.github.io/ManufacturingQualityIntelligenceDashboard/) · [Notebooks](notebooks/) · [Decision Log](docs/decision_log.md) · [Business Recommendations](docs/business_recommendations.md)

![Dashboard screenshot](outputs/images/dashboard_hero.png)

---

## Executive Summary

A semiconductor fabrication line records readings from 590 process sensors for every unit that runs through in line testing, but engineers have no fast way to know which of those sensors actually relate to failures. This project builds an end to end analytics pipeline that cleans the sensor data, ranks failure driving sensors using a Random Forest model, independently validates that ranking with a statistical hypothesis test, and presents the results through an interactive dashboard with a built in Interview Mode that explains the reasoning behind every major decision. The result: of the model's top 15 sensors by importance, 7 are confirmed statistically significant after correcting for testing 442 sensors at once, giving engineers a short, defensible shortlist instead of a spreadsheet of hundreds of columns.

## The Business Problem

```
Manufacturing Line
        │
        ▼
   590 Process Sensors per Unit
        │
        ▼
 Engineers overwhelmed by dimensionality
        │
        ▼
 Need: identify failure driving sensors
        │
        ▼
 Outcome: reduce defective production, target monitoring and recalibration
```

Manual root cause investigation across 590 sensors is slow and reactive. By the time an engineer traces a failure back to a sensor by hand, more defective units may already be in production. This project replaces that manual search with a ranked, statistically validated shortlist.

## Dataset Overview

| | |
|---|---|
| Source | UCI SECOM Manufacturing Process Dataset |
| Units | 1,567 |
| Raw sensors | 590 |
| Failure rate | 6.64% (104 fail / 1,463 pass) — highly imbalanced |
| Missing data | 32 sensors missing on 46 to 91% of units |
| Redundancy | 271 sensor pairs correlated above 0.95 |

The small, imbalanced failure class and heavy sensor redundancy are treated as first class constraints throughout the project, not afterthoughts — they shape the cleaning thresholds, the choice of evaluation metrics, and the decision to statistically validate the model's output rather than trust it outright.

## Investigation Roadmap

```
Business Understanding
        ↓
Data Understanding
        ↓
Data Cleaning
        ↓
Exploratory Analysis
        ↓
Feature Engineering
        ↓
Model Building
        ↓
Statistical Validation
        ↓
Dashboard + Business Recommendations
```

Each stage is a standalone, executed notebook in [`notebooks/`](notebooks/) — see the table below for what each one covers.

| Notebook | What it does |
|---|---|
| [01_business_understanding](notebooks/01_business_understanding.ipynb) | Problem framing, objectives, success criteria, scope |
| [02_data_understanding](notebooks/02_data_understanding.ipynb) | Shape, class balance, missingness, zero variance sensors |
| [03_data_cleaning](notebooks/03_data_cleaning.ipynb) | Missing value drop, zero variance drop, median imputation |
| [04_exploratory_analysis](notebooks/04_exploratory_analysis.ipynb) | Sensor scale variety, correlation structure, single sensor separation check |
| [05_feature_engineering](notebooks/05_feature_engineering.ipynb) | Train and test split, Random Forest feature importance ranking |
| [06_model_building](notebooks/06_model_building.ipynb) | Random Forest vs Logistic Regression, ROC AUC, precision and recall trade off |
| [07_validation](notebooks/07_validation.ipynb) | Mann Whitney U test with Benjamini Hochberg FDR correction across all 442 sensors |

## Headline Result

Of the 15 sensors the Random Forest ranked as most important, **7 are independently confirmed** by a Mann Whitney U test after correcting for multiple comparisons across all 442 cleaned sensors:

| Sensor | RF Importance Rank | Statistically Validated |
|---|---|---|
| S59, S103, S33, S21, S477, S341, S510 | Top 15 | Yes |
| 8 other top 15 sensors | Top 15 | Not confirmed after correction |

This is the shortlist actually handed to engineering — not the raw model output, which could include sensors the model favored due to noise or correlation with a truly causal sensor.

## Model Performance, Honestly Reported

| Metric | Value |
|---|---|
| Holdout ROC AUC | 0.816 |
| Cross validated ROC AUC (Random Forest) | 0.701 ± 0.040 |
| Recall on failures at default 0.5 threshold | 0% |
| Recall on failures at tuned threshold (0.105) | 57.7% |
| Precision on failures at tuned threshold | 27.8% |

The 0% recall at the default threshold is reported deliberately, not hidden — with a ~6.6% failure rate, the default 0.5 cutoff is simply the wrong operating point, and the project shows the honest trade off available at a tuned one rather than picking a single flattering number. Full reasoning in the [decision log](docs/decision_log.md).

## Why This Project Is Built This Way

Every major choice — the 40% missing value threshold, median imputation over mean, Random Forest over other models, Mann Whitney over a t test, Benjamini Hochberg correction, the tuned classification threshold — is documented with the problem it solved, the alternatives considered, and the business impact in [`docs/decision_log.md`](docs/decision_log.md). The live dashboard also has a **Dashboard View / Interview Mode** toggle that surfaces these explanations inline, next to the chart they justify.

## Tech Stack

Python · pandas · scikit learn · scipy · matplotlib · Plotly.js · Jupyter

## Repository Structure

```
ManufacturingQualityIntelligenceDashboard/
├── README.md
├── requirements.txt
├── notebooks/          7 executed notebooks, business understanding through validation
├── src/                reusable pipeline code (preprocessing, statistics, modeling, visualization)
├── data/
│   ├── raw/            original UCI SECOM dataset
│   └── processed/      cleaned dataset and every derived artifact (importances, metrics, validation results)
├── dashboard/           interactive dashboard (index.html)
├── docs/                methodology, decision log, business recommendations, architecture
└── outputs/             saved chart images
```

## Running This Locally

```bash
git clone https://github.com/Rakhul2/ManufacturingQualityIntelligenceDashboard.git
cd ManufacturingQualityIntelligenceDashboard
pip install -r requirements.txt
jupyter notebook notebooks/
```

To view the dashboard, open `dashboard/index.html` (or `index.html` at the repo root) directly in a browser — no server required.

## Contact

Built by Rakhul. Open to feedback — feel free to open an issue or reach out.
