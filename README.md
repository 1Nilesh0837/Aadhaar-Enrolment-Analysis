# Aadhaar Enrolment Analysis Dashboard

![Aadhaar Analysis Dashboard](screenshot.png)

## Overview
This project provides a comprehensive analysis of Aadhaar enrolment data. It explores demographic patterns, state-wise distributions, and identifies monthly trends using data science techniques. The goal is to gain insights into the growth of Aadhaar enrolments across different age groups and regions in India.

## Key Features
- **Data Preprocessing**: Cleaning and consolidating large datasets from multiple sources.
- **Demographic Analysis**: Visualizing enrolment across different age groups (0-5, 5-17, and 18+).
- **Temporal Trends**: Tracking monthly and yearly enrolment growth.
- **Anomaly Detection**: Using statistical methods (Z-score) to identify significant deviations in enrolment rates.
- **Predictive Modeling**: Simple Linear Regression to forecast future enrolment volumes.

## Analysis Workflow
1. **Data Loading**: Importing CSV files containing enrolment transaction details.
2. **Feature Engineering**: Creating totals, ratios, and time-based features (month/year).
3. **Aggregation**: Grouping data by State and Age Group for demographic profiling.
4. **Statistical Analysis**: Calculating mean, standard deviation, and Z-scores for anomaly detection.
5. **Forecasting**: Fitting a regression model to predict monthly enrolment totals.

## Project Structure
- `Untitled.ipynb`: The main Jupyter notebook containing all analysis code and logic.
- `aadhaar_cleaned.csv`: Cleaned and processed dataset ready for visualization.
- `aadhaar_state_age.csv`: Summary of Aadhaar enrolment by state and age group.
- `aadhaar_monthly_trend.csv`: Summary table of historical enrolment totals by month.
- `screenshot.png`: High-level dashboard visualization representing the project's analytical depth.

## Setup Requirements
- Python 3.x
- Pandas
- Scikit-learn
- Jupyter Notebook / VS Code (for .ipynb)

## License
MIT License
