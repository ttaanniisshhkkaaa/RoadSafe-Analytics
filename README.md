# RoadSafe Analytics

### Predictive Analysis of Road Collision Severity, Casualty Outcomes and Geospatial Patterns

RoadSafe Analytics is a data science project exploring reported personal-injury road collisions in Great Britain using the **2025 STATS19** datasets. It combines exploratory analysis, collision-severity classification, casualty-count regression, and geographical clustering to investigate patterns in road safety.

## Objectives

- Understand how collision characteristics vary across time, roads, and environmental conditions.
- Classify recorded collision severity as **Fatal**, **Serious**, or **Slight**.
- Estimate casualty counts for recorded collisions.
- Identify geographical concentrations using **DBSCAN** and explore collision profiles using **K-Means**.
- Present results through an interactive dashboard (planned).

## Data

**Source:** [UK Department for Transport — Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)  
**Coverage:** Great Britain, 2025

| Dataset | Records | Original columns |
|---|---:|---:|
| Collisions | 101,525 | 44 |
| Vehicles | 183,948 | 32 |
| Casualties | 127,883 | 24 |

The three tables are related through `collision_index`: a single collision can involve multiple vehicles and casualties. The original CSV files and official Excel data guide are not tracked in this repository.

## Methodology and Progress

| Stage | Work completed | Notebook |
|---|---|---|
| 3 — Data understanding | Inspected schema, missing/unknown codes, duplicates, and cross-table relationships. | [`01_data_understanding.ipynb`](notebooks/01_data_understanding.ipynb) |
| 4 — Cleaning | Applied data-dictionary-informed cleaning, checked integrity, and exported cleaned Parquet tables without dropping records. | [`02_data_cleaning.ipynb`](notebooks/02_data_cleaning.ipynb) |
| 5 — Integration and feature engineering | Aggregated vehicle/casualty information to one row per collision, created temporal features, and prepared classification and regression datasets. | [`03_data_integration.ipynb`](notebooks/03_data_integration.ipynb) |
| 6 — Exploratory data analysis | Explored severity, time, weather, roads, demographics, geography, and numerical associations; validated the analytical outputs. | [`04_eda.ipynb`](notebooks/04_eda.ipynb) |
| 9 — DBSCAN component | Implemented haversine-based geographical clustering of reported collisions; follow-up review items remain. | [`09_dbscan.ipynb`](notebooks/09_dbscan.ipynb) |

**Stage 5 outputs (generated locally):** `integrated_analytical.parquet` (101,525 × 53), `classification_ready.parquet` (101,525 × 12), and `regression_ready.parquet` (101,525 × 12). Each modelling table contains 11 initial predictors and one target. Model-specific preprocessing and evaluation are upcoming work.

## Selected EDA Findings

- **73.76%** of recorded collisions were Slight, **24.81%** Serious, and **1.43%** Fatal, indicating class imbalance.
- **November** had the highest monthly collision count; **Friday** was the highest-count weekday; **17:00** was the peak hour.
- Among recorded collisions on **60 mph** roads, **36.38%** were Fatal or Serious—the highest share among the speed-limit categories examined.
- Recorded **rural** collisions had a higher Fatal-or-Serious proportion than urban collisions.
- **Night-time** collisions had a higher severe-collision proportion than the other time-of-day groups examined.
- The geographical density analysis used **101,523** records with valid coordinates.

These are descriptive associations among **reported collisions**, not causal findings or traffic-exposure-adjusted risk estimates. See the EDA notebook for charts, category definitions, sample sizes, and caveats.

## Repository Structure

```text
RoadSafe-Analytics/
├── data/
│   ├── raw/                 # Source CSVs and data guide (local)
│   ├── interim/
│   └── processed/           # Generated Parquet files (local)
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_data_integration.ipynb
│   ├── 04_eda.ipynb
│   └── 09_dbscan.ipynb
├── reports/figures/         # Generated visualizations
├── src/                     # Reusable code
├── models/                  # Future model artifacts
├── app/                     # Planned dashboard
├── tests/
├── requirements.txt
└── README.md
```

## Getting Started

1. Clone the repository and open it in VS Code or Jupyter.
2. Create and activate a Python virtual environment, then install dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Download the **2025 STATS19 collision, vehicle, and casualty CSVs**, plus the official data guide, into `data/raw/`. Keep the filenames expected by the notebooks.
4. Run `01_data_understanding.ipynb`, `02_data_cleaning.ipynb`, `03_data_integration.ipynb`, and `04_eda.ipynb` in order. The later notebooks read locally generated Parquet files.
5. Open `09_dbscan.ipynb` separately for the geographical clustering analysis.

## Technologies

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Plotly · Jupyter · PyArrow · OpenPyXL · Git/GitHub · Streamlit (planned)

## Current Status and Next Steps

**Completed:** Data understanding, cleaning, integration, feature engineering, EDA, and an initial DBSCAN implementation.  
**Next:** Regression and classification modelling, K-Means clustering, model evaluation/interpretability, and dashboard development. DBSCAN follow-up checks remain open.

## Limitations and Attribution

STATS19 covers reported personal-injury collisions rather than all road journeys. Collision concentration does not by itself measure collision risk per journey, and observed relationships do not establish causality. The initial predictive tasks estimate outcomes **conditional on a recorded collision**, not whether a collision will occur.

Data source: **UK Department for Transport**, [Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data). Consult the official source for applicable reuse terms.
