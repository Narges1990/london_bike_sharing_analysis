# London Bike Sharing Analysis

Statistical data analysis and machine learning for predicting hourly bicycle-sharing demand in London.

This project was completed as part of the Statistical Data Analytics course at the University of Naples Federico II.

## Project Overview

The objective of this project was to analyze the London Bike Sharing dataset and investigate how environmental and temporal factors influence hourly bicycle rental demand.

The dataset contains more than 17,000 hourly observations and includes variables related to:

- Temperature and apparent temperature
- Humidity
- Wind speed
- Weather conditions
- Holidays and weekends
- Season
- Time of day

## Analysis Pipeline

The project included:

- Data preprocessing and cleaning
- Exploratory data analysis
- Descriptive statistics
- Distribution and outlier analysis
- Correlation analysis
- Predictive modeling
- Model comparison
- Feature importance analysis

## Machine Learning Models

Four regression approaches were evaluated:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- XGBoost Regression

Model performance was evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared

## Main Findings

XGBoost and Random Forest showed the strongest predictive performance among the evaluated models.

The analysis also investigated the influence of outliers on model performance and examined the relative importance of different predictors.

In the XGBoost analysis, time of day, humidity, weekend status, and temperature were among the most informative variables.

## Project Files

- [Technical Report](docs/technical_report.pdf)
- [Presentation](docs/presentation.pdf)

## Tools

R · ggplot2 · caret · rpart · randomForest · XGBoost · PerformanceAnalytics
