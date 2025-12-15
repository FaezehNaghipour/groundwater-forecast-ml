# Groundwater Level Forecasting using Machine Learning

## Objective
Predict daily groundwater levels using historical USGS data.  
This project helps understand groundwater trends and can support water resource management.

## Data
- Source: [USGS Groundwater Daily Values](https://waterdata.usgs.gov/)
- Variables: Water level, EC, temperature
- Time resolution: Daily

## Methodology
1. **Data Cleaning & Preprocessing**
   - Remove invalid/provisional data
   - Create lag features and rolling averages
2. **Feature Engineering**
   - `lag1` : water level of previous day
   - `lag7` : water level 7 days ago
   - `rolling7` : 7-day moving average
3. **Models**
   - Linear Regression (baseline)
   - Random Forest Regressor (main model)
4. **Evaluation**
   - Metrics: RMSE, MSE

## Results
- Random Forest model captured short-term dynamics well
- RMSE: (insert your value here)

## Tools
- Python, Pandas, Numpy, Matplotlib, Scikit-learn
- Jupyter Notebook

## Structure
