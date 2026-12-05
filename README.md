# BMW Fuel Consumption Analysis & Prediction

An end-to-end Data Analytics and Machine Learning portfolio project that explores vehicle characteristics and builds a model to estimate fuel consumption for non-electric BMW vehicles.

> **Data disclaimer:** This project uses a synthetic dataset created for educational and portfolio purposes. It is not official BMW data and should not be interpreted as a representation of BMW's real-world fleet, specifications, or fuel-consumption statistics.

## Project objective

The goal is to investigate how vehicle characteristics relate to fuel consumption and evaluate whether those characteristics can be used to predict fuel consumption, measured in liters per 100 kilometers (L/100 km).

## Dataset

The synthetic dataset contains **10,000 records** and **10 columns**, covering:

- 12 BMW model labels
- Model years from 2005 to 2024
- Petrol, diesel, hybrid, and electric vehicle categories
- Engine size, horsepower, transmission, drivetrain, and mileage
- Fuel consumption in L/100 km

### Fuel-type distribution

| Fuel type | Records |
|---|---:|
| Petrol | 3,286 |
| Diesel | 2,748 |
| Hybrid | 2,677 |
| Electric | 1,289 |

Electric vehicles are excluded from the fuel-consumption model because the target measures liquid-fuel consumption. A zero in this field does not mean that an electric vehicle uses no energy; the dataset does not contain electricity-consumption data in kWh/100 km.

## Workflow

1. **Data inspection** — review dataset dimensions, columns, data types, missing values, duplicates, and value ranges.
2. **Data cleaning** — handle missing values, normalize categorical values, and check for invalid records.
3. **Exploratory data analysis** — examine distributions and relationships between fuel consumption and vehicle characteristics.
4. **Feature preparation** — select non-electric records and prepare input features for modeling.
5. **Model training and comparison** — compare several regression approaches and select the best-performing candidate.
6. **Evaluation** — assess performance on a held-out test set and inspect prediction diagnostics.
7. **Artifact export** — save the final model and project figures/reports.

## Data preparation summary

- Original dataset: **10,000 rows × 10 columns**.
- Missing values identified: **704**.
- Missing values after cleaning: **0**.
- Duplicate records / duplicate IDs: **0**.
- All 10,000 records were retained after cleaning.
- Electric records were excluded from the liquid-fuel prediction task.

Missing numerical values were imputed using medians within fuel-type groups where applicable, with a fallback when needed. Missing transmission values were filled using the most frequent category. Electric vehicles have no liquid-fuel engine-size or fuel-consumption value in this dataset; those fields were represented as zero for the dataset's analysis conventions.

## Modeling

The modeling dataset contains **8,711 non-electric records** and **8 input features**. It was divided into:

| Split | Records |
|---|---:|
| Training | 6,968 (80%) |
| Testing | 1,743 (20%) |

The split was stratified by fuel type. Several regression models were compared. The selected model was Gradient Boosting.

### Final model performance

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | **0.3781 L/100 km** |
| Root Mean Squared Error (RMSE) | 0.4976 L/100 km |
| R² | 0.9247 |

The MAE means that the average absolute difference between predicted and observed fuel-consumption values on the held-out test set was approximately **0.38 L/100 km**. This is an aggregate test result, not a guarantee for every individual vehicle.

## Key findings

Average fuel consumption in the synthetic dataset:

| Fuel type | Mean consumption |
|---|---:|
| Petrol | 8.97 L/100 km |
| Diesel | 7.74 L/100 km |
| Hybrid | 5.55 L/100 km |

Within this dataset, the hybrid group has an approximately **38.1% lower** mean liquid-fuel consumption than the petrol group. This is a descriptive result from synthetic data, not a real-world BMW comparison.

Engine size and horsepower showed the strongest positive linear relationships with fuel consumption among the numeric features examined (correlations of approximately 0.50 and 0.46 respectively). Correlation does not establish causation.

## Repository structure

The exact notebook and script filenames may vary as the project evolves. The main generated artifacts are organized as follows:

```text
.
├── data/                         # Source and/or processed datasets
├── notebooks/                    # Analysis, cleaning, EDA, and modeling notebooks
├── models/
│   └── bmw_fuel_consumption_model.pkl
├── reports/
│   ├── figures/                  # Saved charts and model diagnostics
│   └── tables/
│       └── final_model_metrics.csv
└── README.md
```

Important figure filenames currently used by the project include:

- `fuel_consumption_by_fuel_type.png`
- `gradient_boosting_feature_importance.png`
- `actual_vs_predicted.png`
- `residual_distribution.png`
- `residuals_vs_predicted.png`

## How to reproduce

The project was developed in Python using a notebook-based workflow. To reproduce it locally:

1. Clone or download the repository.
2. Create and activate a Python virtual environment.
3. Install the packages required by the notebooks.
4. Place the dataset in the expected `data/` location.
5. Run the notebooks in order: inspection/cleaning, exploratory analysis, then modeling/evaluation.

Example environment setup:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

Run Jupyter with:

```bash
jupyter notebook
```

> The exact execution order and dataset path should be checked against the current notebook names and configuration in the repository.

## Limitations and next steps

- The dataset is synthetic; model performance does not establish performance on real BMW vehicles.
- No electricity-consumption target is available for electric vehicles.
- Real-world fuel consumption also depends on driving style, traffic, weather, vehicle condition, load, and other factors not represented here.
- The model should be validated on reliable real-world data before any operational or customer-facing use.

Potential next steps:

- Replace or supplement the synthetic data with verified real-world observations.
- Add electricity consumption (kWh/100 km) for electric vehicles and define an appropriate modeling task.
- Include driving and environmental conditions where reliable data is available.
- Monitor prediction errors across vehicle groups and operating conditions.
- Package the model behind a simple interface or API after real-data validation.

## Tools and technologies

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook
- Joblib

## Author

**Sviatoslav Kozych**

Data Analytics / Machine Learning portfolio project — 2026.
