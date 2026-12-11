## Overview
This project develops an end-to-end machine learning solution that uses mortality records combined with local climate data (temperature and precipitation) to predict whether a death is **climate-sensitive**. It explores how climate conditions relate to mortality across locations and builds models to classify each record.

## Main deliverable:
 `notebooks/Climate_risk_health_prediction.ipynb` contains the full analysis, modelling and results. `supporting_analysis/01_end_to_end_analysis_and_modeling.ipynb` is supporting analysis that needs the `src/` code and the data files in `data/raw/`. It is not required to reproduce the main results, and its first cell may stop at the input-validation step on some copies of the data (known issue).

## Goals
- Explore patterns between climate variables and climate-sensitive deaths
- Clean and preprocess the mortality and climate data
- Engineer useful features (for example, temperature range and seasonal or date-based features)
- Build, compare, and optimize classification models
- Interpret results and recommend next steps

## Data
The dataset contains mortality records matched to climate conditions at the location and time of death.

| Group | Features |
|---|---|
| Record | Unique ID, date of death |
| Person | Gender, age at time of death |
| Place | Zone (Rural or Peri-urban), location name, latitude, longitude |
| Climate | Average, maximum, and minimum temperature, total precipitation |
| **Target** | Binary flag: 1 = climate-sensitive death, 0 = not |

Files: `train`, `test`, `data_dictionary`, and `climate_features_data_dictionary`.

## Project structure
```
climate-risk-health-prediction/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/                  # train and test files (not tracked)
│   ├── processed/            # cleaned data (not tracked)
│   ├── external/             # extra datasets, if any
│   ├── data_dictionary.csv
│   ├── downloaded_climate_features_data_dictionary.csv
│   └── README.md
├── notebooks/                # analysis and modelling notebooks
├── src/                      # reusable Python code
├── reports/
│   └── figures/              # charts for the final report
└── docs/
    └── project_description.docx
```

> **Data privacy:** The records include health information and exact locations. Raw data is not stored in this repository. Place `train` and `test` in `data/raw/` locally.
