# 📊 Task 3: Retail Sales Forecasting

## 📌 Project Overview

This project focuses on analysing historical retail sales data and forecasting weekly sales for multiple stores and departments using machine learning and statistical forecasting techniques.

The project was completed as part of my **Data Science Internship at CognoRise InfoTech**.

The objective is to identify sales trends, seasonal patterns and holiday effects, develop forecasting models, and evaluate their performance to support better retail inventory and sales planning.

## 📂 Dataset

- **Dataset:** Walmart Recruiting – Store Sales Forecasting (Kaggle)
- **Files:** `train.csv.zip`, `features.csv.zip`, `stores.csv`
- **Records:** 421,570 weekly sales records from 45 stores and 81 departments.
- **Period:** February 2010 to October 2012.

## 🛠️ Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Statsmodels and Jupyter Notebook.

## 🔄 Project Workflow

1. Data loading, inspection and preprocessing.
2. Merging sales, store and external feature datasets.
3. Exploratory Data Analysis (EDA).
4. Feature engineering using date, holiday, lag and rolling features.
5. Chronological train-test splitting.
6. Baseline and machine learning model development.
7. Holt-Winters time-series forecasting on total weekly sales.
8. Model evaluation and comparison.
9. Feature importance and error analysis.
10. Dashboard creation and result visualisation.

## 📈 Model Results

### Store and Department-Level Forecasting

One-week-ahead forecasting results for the test period (May to October 2012):

| Model | MAE | WMAE |
|---|---:|---:|
| **Random Forest** | **1,294** | **1,309** |
| Gradient Boosting | 1,423 | 1,455 |
| Ridge Regression | 1,483 | 1,507 |
| Naive (Last Week) | 1,607 | 1,685 |
| 4-Week Moving Average | 1,621 | 1,675 |
| Seasonal Naive (Last Year) | 1,765 | 1,775 |

Random Forest achieved the lowest MAE and WMAE among the evaluated one-week-ahead models, improving MAE by approximately 19.5% compared with the last-week baseline.

### Total Weekly Sales Forecasting

The following results compare total weekly sales predictions using MAE and MAPE.

| Model | Total Sales MAE | MAPE |
|---|---:|---:|
| Ridge Regression | 898,853.2 | 1.9% |
| Random Forest | 907,039.9 | 1.9% |
| Holt-Winters | 1,013,948.9 | 2.2% |
| Seasonal Naive | 1,170,651.1 | 2.5% |
| Gradient Boosting | 1,412,383.2 | 3.0% |
| Naive (Last Week) | 1,460,597.5 | 3.1% |
| 4-Week Moving Average | 1,489,492.7 | 3.2% |

**Note:** Holt-Winters forecasts the full test period from training data alone, while the machine learning models use updated sales information for one-week-ahead predictions. Therefore, the results should be interpreted with this difference in mind.

## 💡 Key Insights

- December has the highest average weekly sales, while January has the lowest.
- Thanksgiving week sales are 41.3% higher than a normal week.
- The top 10 departments contribute approximately 46% of total sales.
- Sales from the same week in the previous year are the most important feature in the Random Forest model.

## ⚠️ Limitations

- The test period does not include Thanksgiving or Christmas.
- Forecasts are one week ahead; longer forecasting horizons may be less accurate.
- Markdown data is available only from November 2011.
- External factors and unexpected changes in customer demand may affect forecasting accuracy.

## ▶️ How to Run

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `retail_sales_forecasting.ipynb` and run the notebook cells.

## 📊 Dashboard

![Retail Sales Dashboard](outputs/00_dashboard.png)

## 🔗 Complete Project

For the complete project, including detailed analysis, model comparisons, visualisations and implementation:

**[Retail Sales Forecasting – Standalone Repository](https://github.com/Muhsina-Rinsha-TP/retail-sales-forecasting)**

## 👩‍💻 Author

**Muhsina Rinsha T P**

B.Tech – Artificial Intelligence and Data Science

**GitHub:** [Muhsina-Rinsha-TP](https://github.com/Muhsina-Rinsha-TP)

**Internship:** Data Science Intern – CognoRise InfoTech
