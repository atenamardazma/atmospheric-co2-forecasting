# Atmospheric CO2 Forecasting Using Machine Learning

## Project Overview

This project applies time series analysis and machine learning techniques to forecast weekly atmospheric carbon dioxide (CO2) concentrations using historical measurements.

The objective is to identify temporal patterns, develop forecasting features, and evaluate predictive performance against a baseline model.

## Dataset

- Source: Statsmodels CO2 Dataset
- Location: Mauna Loa Observatory
- Period: 1958–2001
- Frequency: Weekly
- Measurement unit: Parts per million (ppm)

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Preparation

- Examined historical CO2 measurements.
- Processed missing observations.
- Prepared time series data for forecasting.

### 2. Exploratory Data Analysis

- Visualized historical CO2 concentrations.
- Examined long-term trends and seasonal patterns.

### 3. Feature Engineering

- Created lag features.
- Calculated rolling averages.
- Used historical observations to support next-week predictions.

### 4. Forecasting

- Established a persistence baseline.
- Applied Ridge Regression.
- Preserved chronological order when evaluating predictions.

### 5. Model Evaluation

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Actual versus predicted visualization
- Baseline performance comparison

## Key Findings

Historical CO2 measurements provide useful information for short-term forecasting. Comparing machine learning predictions with a persistence baseline helps determine whether the model provides additional predictive value.

## Business Applications

Similar forecasting techniques can be applied to:

- Energy demand forecasting
- Environmental monitoring
- Inventory planning
- Operational forecasting

## Limitations

- Historical data may not reflect current atmospheric conditions.
- Missing observations and seasonal variation can affect predictions.
- Test-set performance does not guarantee future forecasting accuracy.

## Repository Structure

- analysis.ipynb — Complete analysis and forecasting workflow
- co2.csv — Source dataset
- results.csv — Model evaluation results
- requirements.txt — Required Python libraries
- README.md — Project documentation

## Skills Demonstrated

Python | Time Series Analysis | Feature Engineering | Ridge Regression | Forecasting | Model Evaluation | Data Visualization

## Dataset Reference

https://www.statsmodels.org/stable/datasets/generated/co2.html
