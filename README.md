# M5 Retail Sales Analysis

A reproducible Python and Orange Data Mining project exploring Walmart retail sales patterns using the M5 Forecasting dataset. The analysis covers data preparation, closure-day handling, robust outlier flagging, revenue and unit-sales trends, seasonality, baseline forecasting, and explanatory analysis of sales drivers.

## Project highlights

- Reshapes item-level daily sales and joins calendar and weekly price information.
- Aggregates observations to date, store, state, category and department.
- Identifies likely store-closure days using a low-total-sales threshold and interpolates closure-day units and revenue within store/department series.
- Compares a 29-day rolling median/MAD outlier rule with a same-weekday rolling median/MAD rule (robust z-score threshold 3.5). Non-closure spikes are flagged and retained.
- Examines category and department revenue, units sold, product availability, state/store patterns and weekend effects.
- Decomposes monthly revenue-per-day series using STL.
- Compares seasonal-naive, additive Holt-Winters and linear-trend-plus-month indicators over a 12-month holdout.
- Fits category-level explanatory models with HC3 robust covariance estimates and performs alternative shelf-price specifications.
- Provides an Orange Time Series workflow for interactive time-series exploration and ARIMA model comparisons.

## Repository structure

```text
m5-sales-analysis/
├── data/
│   └── raw/README.md          # Dataset download instructions; raw CSVs are not committed
├── notebooks/
│   └── analysis.ipynb         # Reproducible analysis notebook
├── out/
│   ├── *.png                  # Selected chart outputs
│   └── *.csv                  # Generated locally; excluded from Git
├── m5_workflow.ows            # Orange Data Mining workflow
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

This project uses three files from the [Kaggle M5 Forecasting - Accuracy competition](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data):

- `calendar.csv` — dates, events, and SNAP indicators.
- `sales_train_evaluation.csv` — historical daily unit sales by item and store.
- `sell_prices.csv` — weekly sell prices by item and store.

The data is not included in this repository. Download it from Kaggle, accept the competition rules, and place the three files under `data/raw/`. The Kaggle competition page states that the data is subject to the competition rules; do not redistribute the raw files through this repository. See [`data/raw/README.md`](data/raw/README.md).

## Setup

Use Python 3.11 (the notebook was developed with Python 3.11-era libraries).

### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation in the current terminal, you can use the process-scoped policy for that terminal only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the analysis

1. Download the three required M5 CSV files into `data/raw/`.
2. Start Jupyter from the repository root:

   ```bash
   jupyter lab
   ```

3. Open `notebooks/analysis.ipynb`.
4. Run all cells from top to bottom.

The first aggregation is relatively memory-intensive because the original sales table is reshaped from a wide daily format. The notebook caches intermediate and derived CSVs under `out/` so later runs can reuse them. Delete `out/m5_daily_dept_store.csv` to rebuild the first aggregation.

## Orange Data Mining workflow

The companion `m5_workflow.ows` contains 38 widgets and 41 connections, including category-level time-series exploration, moving averages, seasonal adjustment, ARIMA model comparisons, department trends, correlation analysis, scatter plots and box plots.

Install [Orange Data Mining](https://orangedatamining.com/download/) and its **Time Series** add-on. Orange documents `orange3-timeseries` installation through its add-on/Conda workflows.

Run the notebook first. It generates the CSVs used by the workflow:

| Orange File widget | Generated input |
|---|---|
| Category Revenue Per Day | `out/m5_monthly_cat_revenue_perday.csv` |
| Foods (ARIMA) | `out/m5_monthly_cat_revenue_perday.csv` |
| Hobbies (ARIMA) | `out/m5_monthly_cat_revenue_perday.csv` |
| Household (ARIMA) | `out/m5_monthly_cat_revenue_perday.csv` |
| Departments Units Per Day | `out/m5_monthly_dept_units_perday.csv` |
| Task 3 | `out/m5_task3.csv` |

The workflow references its generated input files using relative `out/...` paths, alongside saved file-location metadata from the original development environment. Run the analysis notebook first to generate the required CSV files. If Orange does not resolve a File widget after moving the project to another computer, open that widget and select the corresponding CSV file manually.

## Selected results recorded in the original notebook

The following figures are from the notebook's saved execution outputs. Re-run the analysis on the downloaded source files to reproduce them.

- The same-weekday rolling median/MAD method flagged 3,788 observations; 3,486 were non-closure observations (2.57% of the 135,870-row aggregated dataset).
- The notebook reported that 37.6% of the flagged non-closure outliers fell on or within one day of an event date, compared with 22.9% of all dates as the baseline. This is a descriptive comparison, not evidence that events caused the outliers.
- On the 12-month holdout, the linear-plus-seasonal baseline recorded MAPE of 4.8% for Foods, 7.5% for Hobbies and 3.2% for Household. Holt-Winters recorded 5.2%, 17.3% and 3.1%, respectively; seasonal naive recorded 8.9%, 19.3% and 14.8%.
- Recorded charts include outlier detection for CA_1 / FOODS_3, STL trend decomposition, category forecasts and a Spearman correlation heatmap.

## Interpretation and limitations

- Forecast results compare three simple baselines on one final-12-month holdout; they are not a comprehensive model benchmark and should not be generalized beyond this dataset and split.
- MAPE and signed percentage error answer different questions: MAPE measures absolute percentage deviation, while signed error indicates average forecast direction.
- The analysis is observational. Correlations and regression coefficients do not establish causation.
- `price_per_unit` is calculated as revenue divided by units sold, so its relationship with units can be mechanically entangled. The notebook includes alternative shelf-price specifications as a robustness check; coefficient changes should be interpreted cautiously.
- Closure days are inferred from unusually low aggregate sales rather than from a verified store-hours feed. Interpolating these observations is an analytical choice, not a confirmed record of actual closure operations.
- The curated notebook no longer globally suppresses Python warnings. Review any warnings or model diagnostics raised during a fresh run before treating a result as reliable.

## Tools and libraries

Python, pandas, NumPy, Matplotlib, SciPy, statsmodels, scikit-learn, Jupyter Notebook, Orange Data Mining and the Orange Time Series add-on.

## Acknowledgements

The M5 Forecasting competition dataset was provided through Kaggle. Please follow the competition rules and cite the dataset source when reusing the data.
