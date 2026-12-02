# Airline Passenger Time Series Analysis and Forecasting

A beginner-friendly time series analysis project using Python and Jupyter Notebook. The project explores historical monthly airline passenger demand, investigates trend and yearly seasonality, tests stationarity, and builds a seasonal ARIMA (SARIMA) forecasting model.

## Business Problem

An airline wants to understand how passenger demand changes over time and estimate future monthly passenger volumes. Historical demand patterns can help inform capacity planning, staffing, and resource allocation.

This is an educational analysis of a historical sample dataset. It is not a production forecast for a current airline.

## Dataset

- **Dataset:** Seaborn `flights`
- **Observations:** 144 monthly records
- **Period:** January 1949 – December 1960
- **Columns:** `year`, `month`, `passengers`
- **Target:** `passengers` (reported in thousands)
- **Source:** [Seaborn flights dataset](https://github.com/mwaskom/seaborn-data/blob/master/flights.csv)

The notebook loads the dataset using `sns.load_dataset('flights')`. An internet connection may be needed the first time the dataset is downloaded if it is not already cached locally.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels

## Project Workflow

1. Define the business problem and project objective.
2. Load and inspect the dataset.
3. Check data types, missing values, duplicate rows, and descriptive statistics.
4. Convert year and month into a datetime index and set monthly frequency.
5. Visualize monthly passenger counts and a 12-month rolling mean.
6. Perform multiplicative time series decomposition to inspect observed, trend, seasonal, and residual components.
7. Split the series chronologically into training and testing sets (80:20: 115 training observations and 29 testing observations).
8. Test stationarity on the training data using the Augmented Dickey-Fuller (ADF) test.
9. Investigate log transformation, seasonal differencing (lag 12), and regular differencing (lag 1).
10. Use ACF and PACF plots to guide candidate model parameter selection.
11. Fit the selected SARIMA model.
12. Forecast the test period and compare predictions with actual passenger values.
13. Evaluate forecasts using MAE and RMSE.
14. Compare SARIMA with a Seasonal Naive baseline.
15. Refit the selected model using all 144 observations and forecast the next 12 months.

## Forecasting Model

The selected candidate model is:

**SARIMA(0, 1, 1)(0, 1, 1, 12)**

The model is fitted to the log-transformed passenger series. The non-seasonal and seasonal differencing orders are handled internally by the SARIMA model. Forecasts are transformed back to the original passenger scale using the exponential function.

## Stationarity Testing

The notebook reports the following ADF p-values on the training series:

| Series tested | ADF p-value | Interpretation at 5% |
|---|---:|---|
| Original passenger series | 0.9171 | Fail to reject the unit-root null hypothesis |
| Log-transformed series | 0.4966 | Fail to reject the unit-root null hypothesis |
| Log + seasonal and regular differencing | 0.00172 | Reject the unit-root null hypothesis |

The ADF result is interpreted at a 5% significance level. ADF results provide evidence about a unit root under the test specification; they do not prove every aspect of stationarity.

## Model Evaluation

The model was evaluated on 29 held-out monthly observations from August 1958 through December 1960.

| Metric | SARIMA | Seasonal Naive |
|---|---:|---:|
| MAE | 12.61 | 64.76 |
| RMSE | 15.68 | 75.23 |

On this specific test period, SARIMA achieved approximately **80.5% lower MAE** and **79.2% lower RMSE** than the Seasonal Naive baseline.

The metrics are expressed in the dataset's passenger units (thousands of passengers). These results describe one historical holdout period and should not be treated as a guarantee of future forecasting accuracy.

## Future Forecast

After evaluation, the selected model was refitted using all 144 historical observations to forecast January–December 1961.

| Month | Forecasted passengers (thousands) |
|---|---:|
| January 1961 | 450.42 |
| February 1961 | 425.72 |
| March 1961 | 479.01 |
| April 1961 | 492.41 |
| May 1961 | 509.06 |
| June 1961 | 583.35 |
| July 1961 | 670.01 |
| August 1961 | 667.08 |
| September 1961 | 558.19 |
| October 1961 | 497.21 |
| November 1961 | 429.87 |
| December 1961 | 477.24 |

The forecast shows recurring seasonal fluctuations, with higher predicted passenger demand around July and August.

## Key Findings

- Historical passenger demand increased substantially from 1949 to 1960.
- The series displays a recurring yearly seasonal pattern.
- Seasonal fluctuations become larger as the passenger level increases, motivating the use of multiplicative decomposition and log transformation.
- The selected SARIMA model outperformed the Seasonal Naive baseline on the chosen test period.
- The final 12-month forecast retains the yearly seasonal pattern observed in the historical data.

## Limitations

- The dataset is a small historical educational sample, not current operational airline data.
- The model uses historical passenger counts only; it does not include external factors such as fares, holidays, economic conditions, or route capacity.
- Model evaluation uses one chronological holdout period.
- Residual diagnostics are not included in this simplified project.
- Forecasts are estimates based on historical patterns; actual demand can differ.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn statsmodels jupyter
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Airline_Passenger_Time_Series_Forecasting.ipynb` and run the cells from top to bottom.

## Repository Structure

```text
Airline-Passenger-Time-Series-Forecasting/
├── Airline_Passenger_Time_Series_Forecasting.ipynb
└── README.md
```

## Dataset Attribution

The `flights` sample dataset is distributed through the [Seaborn data repository](https://github.com/mwaskom/seaborn-data). Please refer to that repository for dataset provenance and licensing information.