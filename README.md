# Sales & Demand Forecasting

## Project Overview
This project focuses on forecasting daily sales using Machine Learning. It uses historical sales data to predict future sales.

## Objective
To analyze past sales data, identify sales patterns, and build a machine learning model to predict daily sales.

## Dataset
- Dataset: Store Sales Time Series
- File: train.csv
- Target variable: Sales
- Total records: 3,000,888

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Feature Engineering
6. Model Training
7. Model Evaluation
8. Model Saving

## Machine Learning Algorithm
Random Forest Regressor is used to predict daily sales based on previous-day sales and date-related features.

## Model Performance
- Mean Absolute Error (MAE): 80,024.05
- Root Mean Squared Error (RMSE): 124,317.22
- Baseline MAE: 159,708.83

The Random Forest model achieved a lower MAE than the previous-day baseline on the test dataset.

## Project Files
- `dataset/train.csv` – Dataset
- `Sales_Forecasting.ipynb` – Project notebook
- `sales_forecasting_model.pkl` – Trained model

## Conclusion
This project demonstrates how Machine Learning can be used to analyze historical sales data and forecast daily sales. The model performed better than the simple previous-day baseline on the test data.