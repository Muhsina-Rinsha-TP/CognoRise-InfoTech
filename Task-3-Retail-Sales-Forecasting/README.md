# Task 3: Retail Sales Forecasting

## Project Overview
This project forecasts weekly sales for retail stores and departments to support inventory and sales planning. It was completed as part of my Data Science internship at **CognoRise InfoTech**.

## Dataset
- **Dataset:** Walmart Recruiting – Store Sales Forecasting (Kaggle)
- **Files:** `train.csv.zip`, `features.csv.zip`, `stores.csv`
- **Records:** 421,570 weekly sales rows from 45 stores and 81 departments
- **Period:** February 2010 to October 2012

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Statsmodels and Jupyter Notebook

## Project Workflow
1. Data loading, merging and cleaning
2. Exploratory data analysis
3. Feature engineering (date, holiday and lag features)
4. Time-based train/test split
5. Baseline and machine learning models
6. Holt-Winters forecasting on total sales
7. Feature importance, error analysis and dashboard

## Model Results
One-week-ahead forecasts (test period: May to October 2012):

| Model | MAE | WMAE |
|---|---:|---:|
| **Random Forest** | **1,294** | **1,309** |
| Gradient Boosting | 1,423 | 1,455 |
| Ridge Regression | 1,483 | 1,507 |
| Naive (last week) | 1,607 | 1,685 |
| 4-week moving average | 1,621 | 1,675 |
| Seasonal naive (last year) | 1,765 | 1,775 |

Random Forest improves MAE by 19.5% over the last-week baseline.

## Key Insights
- December has the highest average weekly sales and January the lowest.
- Thanksgiving week sales are 41.3% higher than a normal week.
- The top 10 departments produce 46% of all sales.
- Sales from the same week last year are the most important feature in the Random Forest model.

## Limitations
- The test period does not include Thanksgiving or Christmas.
- Forecasts are one week ahead; longer forecasts may be less accurate.
- Markdown data is available only from November 2011.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `retail_sales_forecasting.ipynb` and run all cells.

## Dashboard
![Retail Sales Dashboard](outputs/00_dashboard.png)

## Author
**Muhsina Rinsha T P**

[GitHub Profile](https://github.com/Muhsina-Rinsha-TP)