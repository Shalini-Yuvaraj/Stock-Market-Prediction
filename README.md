# Stock Market Prediction: A Data-Driven Approach

## Overview
A predictive model to forecast the closing values of Reliance Industries stock prices, 
analysing the impact of news articles on stock prices using deep learning and regression models.

## Tools & Technologies
- Python (Pandas, Numpy, Matplotlib, Seaborn, Scikit-learn)
- Machine Learning (XGBoost, Regression models)
- Deep Learning (GRU, LSTM, CNN)
- Power BI (Interactive Dashboard)

## Results
- GRU model achieved the highest R² of 99.90%
- Minimal MSE and MAE across all models tested
- Comparative analysis of multiple regression and deep learning models

## Files
- `Reliance_model_implementation.ipynb` — Exploratory Analysis, Model building, training and evaluation
- `merged_data.csv` — Dataset used for analysis created by merging the stock dataset and sentiment dataset
- `forecasted_prices.csv` — Forecasted stock prices output
- `sem_2_project_dashboard.pbix` — Interactive Power BI dashboard 

## Key Findings
- GRU outperformed all other models including LSTM and regression models
- News sentiment analysis combined with historical prices improved prediction accuracy
- Forecasted prices visualised in an interactive Power BI dashboard for stakeholder use
