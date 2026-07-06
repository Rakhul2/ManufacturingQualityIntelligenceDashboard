# Architecture

This document describes how the pieces of this project fit together: what depends on what, and where each artifact lives.

## Pipeline Flow

```
data/raw/uci_secom.csv
        │
        ▼
notebooks/03_data_cleaning.ipynb   (uses src/preprocessing.py)
        │
        ▼
data/processed/secom_cleaned.csv
        │
        ├──▶ notebooks/04_exploratory_analysis.ipynb
        │
        ▼
notebooks/05_feature_engineering.ipynb   (uses src/modeling.py)
        │
        ▼
data/processed/feature_importance_top15.csv
data/processed/feature_importance_full.csv
        │
        ▼
notebooks/06_model_building.ipynb   (uses src/modeling.py, src/visualization.py)
        │
        ▼
data/processed/model_metrics.json
        │
        ▼
notebooks/07_validation.ipynb   (uses src/statistics.py)
        │
        ▼
data/processed/statistical_validation.json
data/processed/mann_whitney_all_sensors.csv
data/processed/cleaning_summary.json
        │
        ▼
dashboard_data.json (assembled from all of the above)
        │
        ▼
dashboard/index.html
```

## Design Principle: Single Source of Truth

No number appears in the dashboard that was not computed and saved by a notebook. The dashboard reads `data/processed/dashboard_data.json`, which is itself assembled purely from the JSON and CSV artifacts each notebook produces. This means:

- Re running the notebooks with different data will automatically update the dashboard, with no manual number editing required.
- Every figure shown to a viewer can be traced back to the exact notebook cell that produced it.

## Why `src/` Exists Separately From `notebooks/`

Cleaning, statistics, modeling, and plotting logic live in `src/` as plain, testable Python functions, and notebooks import them rather than redefining logic inline. This avoids the common notebook problem of the same cleaning logic being copy pasted and subtly diverging across multiple notebooks.

| Module | Responsibility |
|---|---|
| `src/preprocessing.py` | Loading raw data, missing value and zero variance drop rules, imputation |
| `src/statistics.py` | Mann Whitney U testing, Benjamini Hochberg correction |
| `src/modeling.py` | Train and test splitting, model construction, cross validation, holdout evaluation |
| `src/visualization.py` | Shared matplotlib plotting functions with a consistent visual style across all notebooks |

## Why the Dashboard Is a Single HTML File

The dashboard has no build step and no server dependency: it is one `index.html` file with embedded CSS, JavaScript, and the `dashboard_data.json` payload inlined directly into the page. This makes it trivial to host on GitHub Pages, open locally by double clicking, or attach to an email, with no installation required for anyone viewing it.
