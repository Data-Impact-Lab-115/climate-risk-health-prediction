# Data

## Sources
- Dataset provided for the Capstone Project (The Incubator Hub, DSA 2.0): Climate Risk and Health Prediction-20261116T152206Z-1-001

## Files
| File | Location | Description |
|---|---|---|
| train | data/raw/ | Training data |
| test | data/raw/ | Test data |
| data_dictionary | data/ | Definitions of every column |
| downloaded_climate_features_data_dictionary | data/ | Definitions of the climate features |

## How to get the data
The raw files are **not stored in this repository**, Use the one provided in capstone project folder.

1. Download the project folder:
2. Unzip it if needed.
3. Save the files as shown below, renaming them so the names match exactly.

| File to download | Save it as | Folder |
|---|---|---|
| Train (1) | `train` | `data/raw/` |
| Test | `test` | `data/raw/` |

Check with `ls data/raw` in the terminal.

When you're done, your folders should look like this:

```
data/
├── raw/
│   ├── train.csv
│   └── test.csv
├── processed/
├── external/
├── data_dictionary.csv
├── downloaded_climate_features_data_dictionary.csv
└── README.md
```

## Notes
- Raw data is never edited and is not tracked by Git.
- Cleaned data goes in `data/processed/`.
- **Data privacy:** This dataset contains mortality records with dates and locations. Keep the raw files on your own computer only, and do not share them outside the project team.

**Important:** Never commit the train or test files. The `.gitignore` already excludes them, so `git status` should not list them. If it does, stop and ask the team before committing.