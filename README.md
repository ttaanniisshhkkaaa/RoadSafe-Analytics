# RoadSafe Analytics

### Predictive Analysis of Road Collision Severity, Casualty Outcomes and Geospatial Patterns

RoadSafe Analytics is an end-to-end academic data science project using **2025 STATS19 reported personal-injury road collision data for Great Britain**. It combines data preparation, exploratory data analysis (EDA), supervised learning and geographical clustering. All findings describe **recorded collisions**, not the probability of a collision occurring on a journey.

## Project Objectives

- Explore collision patterns by time, road characteristics and environmental conditions.
- Classify recorded collision severity as **Fatal**, **Serious** or **Slight**.
- Estimate the **number of casualties conditional on a recorded collision**.
- Explore geographic concentrations with **DBSCAN** and broader geographic partitions with **K-Means**.
- Document evaluation results, reproducibility checks and limitations.

## Data

**Source:** [UK Department for Transport — Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)  
**Coverage:** Great Britain, 2025

| Original table | Records | Columns |
|---|---:|---:|
| Collisions | 101,525 | 44 |
| Vehicles | 183,948 | 32 |
| Casualties | 127,883 | 24 |

Tables are linked by `collision_index`. One collision can involve multiple vehicles and casualties; consequently, vehicle and casualty rows must not be treated as independent collisions. Raw source files and the official data guide are obtained separately and are not tracked in Git.

The integrated analytical table contains **101,525 rows and 53 columns**. The modelling tables `classification_ready.parquet` and `regression_ready.parquet` each contain **101,525 rows and 12 columns** (11 predictors and one target). The processed files are generated locally.

## Workflow and Notebooks

| Notebook | Purpose |
|---|---|
| [`01_data_understanding.ipynb`](notebooks/01_data_understanding.ipynb) | Inspect source schemas, missing/unknown codes, duplicates and table relationships. |
| [`02_data_cleaning.ipynb`](notebooks/02_data_cleaning.ipynb) | Clean and validate source tables using the data guide; export Parquet files. |
| [`03_data_integration.ipynb`](notebooks/03_data_integration.ipynb) | Integrate collision-level information, engineer features and prepare modelling tables. |
| [`04_eda.ipynb`](notebooks/04_eda.ipynb) | Explore severity, temporal, road, environmental and geographic patterns. |
| [`05_regression.ipynb`](notebooks/05_regression.ipynb) | Predict casualties per recorded collision and compare regression baselines/models. |
| [`06_classification.ipynb`](notebooks/06_classification.ipynb) | Compare severity classifiers with imbalance-aware evaluation. |
| [`07_dbscan.ipynb`](notebooks/07_dbscan.ipynb) | Explore density-connected collision concentrations using haversine DBSCAN. |
| [`08_kmeans.ipynb`](notebooks/08_kmeans.ipynb) | Partition collision coordinates geographically and compare candidate K values. |

## Selected EDA Findings

- **73.76%** of recorded collisions were Slight, **24.81%** Serious and **1.43%** Fatal.
- **November** had the highest recorded monthly collision count; **Friday** the highest weekday count; **17:00** the peak hour.
- Among recorded collisions on **60 mph** roads, **36.38%** were Fatal or Serious, the highest proportion among the examined speed-limit groups.
- Recorded rural and night-time collisions had higher severe-collision proportions than their comparison groups.

These are descriptive associations, not causal effects or exposure-adjusted risk estimates.

## Model Results

### Collision severity classification

The selected model was a **class-balanced Random Forest**, chosen using training-only cross-validation. The held-out evaluation reported:

| Metric | Held-out test result |
|---|---:|
| Accuracy | 0.5939 |
| Balanced accuracy | 0.4299 |
| Macro-F1 | 0.3904 |
| Weighted-F1 | 0.6194 |

Per-class recall was approximately **0.21 Fatal**, **0.42 Serious** and **0.66 Slight**. The majority-class baseline achieves roughly **0.738 accuracy**, illustrating why accuracy alone is misleading for this imbalanced problem. Fatal-class detection remains weak; this model is **not suitable for operational safety decisions**.

### Casualty-count regression

The selected model was a **tuned Random Forest regressor**, chosen by training-only cross-validation (MAE). Held-out results:

| Metric | Mean-only baseline | Tuned Random Forest |
|---|---:|---:|
| MAE | 0.4265 | **0.3835** |
| RMSE | 0.6832 | **0.6573** |
| R² | ~0.0000 | **0.0742** |

The model improves on the baseline but explains only a small fraction of casualty-count variation. **82.07%** of recorded collisions have one casualty, and errors increase substantially for collisions with multiple casualties. The unusual 142-casualty observation falls in the training partition for the recorded split; it was retained in the dataset rather than silently discarded. Regression outputs are continuous estimates, not exact integer counts.

### DBSCAN geographic clustering

After excluding **2** records without valid coordinates, DBSCAN used **101,523** collision locations. For the documented example configuration (`eps = 0.50 km`, `min_samples = 10`):

- **837** clusters; **41,925** clustered collision records (**41.30%**).
- **59,598** records labelled as noise under these parameter settings.
- Largest density-connected cluster: **15,099** collisions (**14.87%** of valid-coordinate records).

The largest cluster may be geographically extensive because of density chaining; clusters should not automatically be interpreted as compact hotspots. Noise does not mean invalid collision data.

### K-Means geographic clustering

K-Means used the same **101,523** valid-coordinate records, with coordinates transformed into approximate kilometre-scale features before Euclidean clustering. Candidate values **K = 2–10** were compared using inertia and a fixed-sample silhouette score. **K = 4** was selected, with a sampled silhouette score of **0.5404**.

| Cluster | Collision records | Share of valid coordinates |
|---|---:|---:|
| 0 | 46,354 | 45.66% |
| 1 | 6,921 | 6.82% |
| 2 | 13,315 | 13.12% |
| 3 | 34,933 | 34.41% |

These are broad geographic partitions, **not road-risk classes or objectively optimal safety hotspots**. Unlike DBSCAN, K-Means assigns every valid location to a cluster.

## Repository Structure

```text
RoadSafe-Analytics/
├── data/
│   ├── raw/                  # Source files (local)
│   ├── interim/
│   └── processed/            # Generated Parquet files (local)
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_data_integration.ipynb
│   ├── 04_eda.ipynb
│   ├── 05_regression.ipynb
│   ├── 06_classification.ipynb
│   ├── 07_dbscan.ipynb
│   └── 08_kmeans.ipynb
├── reports/                  # Figures and exported clustering summaries
├── models/                   # Locally generated fitted model artifacts
├── src/
├── tests/
├── requirements.txt
└── README.md
```

## Getting Started

1. Clone the repository and open it in VS Code or Jupyter.
2. Create and activate a virtual environment (Windows PowerShell):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Obtain the **2025 STATS19 collisions, vehicles and casualties CSV files**, together with the official data guide, from the Department for Transport. Place them under `data/raw/` using the filenames expected in the first notebooks.
4. Run notebooks **01 → 02 → 03 → 04** to generate cleaned, integrated and model-ready data.
5. Run **05 (regression)** and **06 (classification)** on their corresponding model-ready Parquet files. Run **07 (DBSCAN)** and **08 (K-Means)** on `data/processed/collisions_clean.parquet`.
6. Inspect generated figures, CSV summaries and notebook validation outputs. Generated artifacts may be excluded from Git depending on `.gitignore`.

> **Environment note:** The notebooks were run in a Python 3.13 environment. `requirements.txt` lists direct dependencies rather than a complete frozen environment; resolved versions may vary. Install a compatible Python version and re-run notebooks to reproduce results.

## Technologies

Python · Pandas · NumPy · Scikit-learn · SciPy · Matplotlib · Seaborn · Plotly · PyArrow · Jupyter · OpenPyXL · Git/GitHub

## Project Status

**Completed:** Data understanding, cleaning, integration, feature engineering, EDA, casualty-count regression, collision-severity classification, DBSCAN and K-Means clustering, evaluation and notebook validation. A Streamlit dashboard is **not part of this submission**.

Potential future work includes better data coverage and feature engineering, external/temporal validation, more robust minority-class evaluation, and exposure-adjusted geographic analysis.

## Limitations and Responsible Interpretation

- STATS19 includes **reported personal-injury collisions**, not all road trips or all incidents.
- Supervised predictions are **conditional on a collision already being recorded**; they do not predict whether or where a collision will occur.
- The recorded features omit many potentially important factors, and statistical associations do not establish causality.
- Class imbalance limits severity-classification performance, especially for Fatal outcomes.
- Casualty-count predictions struggle with rare high-casualty collisions.
- Spatial cluster counts reflect recorded collisions, **not collision rates per vehicle, road kilometre or journey**.
- Random train/test splits do not establish performance in future years or unseen geographic regions.
- Geographic K-Means uses an approximate projection; DBSCAN results depend on density parameters and may exhibit spatial chaining.

This project is for **academic exploration**, not deployment in operational road-safety or emergency-response systems.

## Data Attribution

Data: **UK Department for Transport**, [Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data). Consult the official source for reuse terms and data documentation.
