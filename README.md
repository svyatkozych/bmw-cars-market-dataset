# BMW Vehicle Market & Technical Specifications Analysis (2005–2024)

An end-to-end exploratory and statistical data analysis project built on `bmw_cars_market_dataset_synthetic-selected-columns.csv` (`10,000` vehicle records across `12` BMW models from `2005` to `2024`).

## Key Findings

* **Data Quality & Cleaning:** The raw dataset (`10,000` rows, `10` columns, `0` exact duplicates) contained missing values in `fuel_consumption_l_per_100km` (`246`), `engine_size` (`243`), and `transmission` (`215`). Missing values for `electric` vehicles were imputed with `0.0`, numeric missing values for non-electric vehicles were imputed with group medians by `fuel_type`, and `transmission` missing values were imputed with the mode (`automatic`) alongside a `transmission_missing_flag` indicator.
* **Fleet Composition & Technical Patterns:**
  * By fuel type, `petrol` accounts for `32.9%` of records, followed by `diesel` (`27.5%`), `hybrid` (`26.8%`), and `electric` (`12.9%`).
  * By model group, `SAV / SUV` (`3,774`) and `Sedan / Touring` (`3,626`) make up the largest share, followed by `Compact / Roadster` (`1,466`) and `Electrified (i)` (`1,134`).
  * Mean `mileage_km` decreases steadily with newer model years, from ~`256.2k km` in `2005` down to ~`4.7k km` in `2024`.
  * Electric vehicles (`electric`) show higher power ratings (mean ~`336.3 hp`, median `346.0 hp`), while `hybrid` vehicles record the lowest median fuel consumption among non-electric vehicles (`5.5 L/100km` vs. `7.7 L/100km` for `diesel` and `8.9 L/100km` for `petrol`).
* **Model & Era Statistical Comparison:**
  * Highest mean `horsepower` values appear in `i7` (`467.7 hp`), `7 Series` (`360.3 hp`), and `i4` (`349.4 hp`), while `i3` (`181.1 hp`) and `X1` (`198.4 hp`) have the lowest means.
  * Spearman rank correlation with `horsepower` highlights `engine_size` (`r ≈ 0.482`) and `fuel_consumption_l_per_100km` (`r ≈ 0.198`), whereas `year` (`r ≈ 0.013`), `mileage_km` (`r ≈ -0.010`), and `vehicle_age` (`r ≈ -0.013`) show negligible linear/rank association.
  * One-way `ANOVA` across production eras (`2005-2012`, `2013-2018`, `2019-2024`) yields `F = 1.791` (`p = 0.1668`), indicating no statistically significant shift in mean `horsepower` across eras.

## Repository Structure

```text
bmw_sales_project/
├── data/
│   ├── raw/
│   │   └── bmw_cars_market_dataset_synthetic-selected-columns.csv   # Original unmodified dataset (10,000 rows, 10 columns)
│   └── processed/
│       └── bmw_market_cleaned.csv                                   # Cleaned dataset with engineered features (10,000 rows, 15 columns)
├── notebooks/
│   ├── 01_data_cleaning.ipynb                                       # Data audit, missing-value imputation, and feature engineering
│   ├── 02_visualization.ipynb                                       # Exploratory charts saved to presentation/charts/
│   └── 03_statistical_analysis.ipynb                                # Model & era comparisons, Spearman correlations, and one-way ANOVA
├── presentation/
│   └── charts/
│       ├── 01_fuel_and_model_groups.png                             # Fuel share and vehicle counts by model group
│       ├── 02_mileage_by_year.png                                   # Mean and median mileage across 2005–2024
│       ├── 03_horsepower_by_fuel.png                                # Horsepower distribution by fuel type
│       ├── 04_consumption_and_drivetrain.png                        # Fuel consumption (non-EV) and drivetrain share by model group
│       └── 05_models_and_era_horsepower.png                         # Mean horsepower by model and across production eras (ANOVA)
├── requirements.txt                                                 # Python package dependencies needed to reproduce the pipeline
└── README.md                                                        # Project overview, key findings, structure, and run instructions