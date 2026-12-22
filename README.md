# Demand Forecasting and Inventory Optimization

## Business problem
How much stock should each store hold, and when should it reorder?

## Data
Kaggle Store Item Demand Forecasting Challenge: daily sales for
50 items in 10 stores, 2013 to 2017.

## Key findings
- Sales grew over the five years.
- Demand peaks in July and is lowest from December to February.
- Sunday sales are about 50% higher than Monday sales.

## Forecast results (October to December 2017)
| Method | Error (WAPE) |
|---|---|
| Baseline: same weekday last year | 15.3% |
| LightGBM | 10.9% |

LightGBM reduced forecast error by about 29%.

## Inventory recommendation
Reorder points for each store and item are in `reorder_points.csv`
(for the week of 1 to 7 December 2017).
Assumptions: 7-day lead time and about 95% service level.

## Limitations
- Tested on one period only.
- Lead time and service level are assumed.
- Safety stock assumes forecast errors are independent and roughly normal.
- No data on price, promotions or current stock.

## Tools
Python, pandas, LightGBM, Matplotlib, Google Colab
## How to run
1. Download `train.csv` from the Kaggle Store Item Demand Forecasting Challenge.
2. Open `demand_forecasting.ipynb` in Google Colab and upload `train.csv`.
3. Choose Runtime, then Run all.
