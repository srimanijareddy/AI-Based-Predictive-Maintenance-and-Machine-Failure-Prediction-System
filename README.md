# AI-Based Predictive Maintenance and Machine Failure Prediction System

An industry-oriented Machine Learning project built step-by-step using the **AI4I 2020 Predictive Maintenance Dataset** (UCI Machine Learning Repository).

## Project Structure (After Day 2)

```text
Predictive-Maintenance/
├── dataset/
│   └── ai4i2020.csv
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   └── 02_data_analysis.ipynb
├── src/
├── models/
├── app/
├── venv/
├── requirements.txt
├── .gitignore
└── README.md
```

## Progress So Far

### Day 1 — Environment Setup & Dataset Understanding
- Configured isolated Python `venv` and verified core libraries (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `xgboost`, `shap`, `jupyter`, `joblib`, `Django`).
- Created modular project folder structure and verified `dataset/ai4i2020.csv`.
- Explored dataset structure, column meanings, `shape`, `info()`, `describe()`, missing values, duplicates, and target distribution in `notebooks/01_dataset_understanding.ipynb`.

### Day 2 — Pandas Data Manipulation & Deep Dataset Analysis
- Practiced Pandas selection (`df[]`, `loc[]`, `iloc[]`), conditional filtering (`&`, `|`), `sort_values()`, `value_counts()`, `groupby()`, `agg()`, and `select_dtypes()`.
- Analyzed machine variants (`L`, `M`, `H`), sensor measurements, tool wear behavior, and normal vs failed sensor differences in `notebooks/02_data_analysis.ipynb`.

## Important ML Precautions
- **Raw Data Integrity:** `dataset/ai4i2020.csv` is kept untouched (AI4I 2020 is a synthetic dataset).
- **Target Variable:** `Machine failure` (`0` = Normal, `1` = Failure).
- **Valid Input Features:** `Type`, `Air temperature [K]`, `Process temperature [K]`, `Rotational speed [rpm]`, `Torque [Nm]`, `Tool wear [min]`.
- **Do Not Use `UDI` / `Product ID`:** Arbitrary identifiers, not predictive machine signals.
- **Data Leakage Warning:** `TWF`, `HDF`, `PWF`, `OSF`, and `RNF` indicate specific failure modes known only when failure occurs and must **not** be used as input features to predict `Machine failure`.
