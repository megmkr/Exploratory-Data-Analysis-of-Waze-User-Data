# Exploratory-Data-Analysis-of-Waze-User-Data
Understanding patterns in user activity to inform churn analysis and retention strategies

## Overview
This project involved conducting exploratory data analysis (EDA) on Waze’s user dataset. The analysis included data cleaning, structuring, and visualization to better understand user engagement patterns. Leadership expects the results to be documented in a Python notebook that both demonstrates the analysis process (“show your work”) and highlights meaningful trends through visualizations.
## Problem
Waze faces challenges in understanding user behavior patterns, particularly around drives and sessions. Without structured exploration of the dataset, stakeholders cannot clearly identify usage trends, anomalies, or early signals of user churn.
## Solution
EDA was conducted to prepare and examine the dataset. The approach included (1)Data structuring and cleaning to ensure consistency. (2) Visualizations such as box plots (e.g., distribution of “drives”) and scatter plots (e.g., relationship between “drives” and “sessions”).
# Details
## Data Cleaning
Addressed missing values, duplicates, and inconsistent data types.
## Descriptive Statistics
Generated summary statistics for key variables.
## Visual Analysis
Box plot of “drives” revealed skewness, suggesting a small group of highly active users.
Scatter plot of “drives” vs. “sessions” showed a positive relationship, with outliers indicating unusual user behavior. 
Additional visuals (histograms, correlations) provided insights into engagement levels and patterns over time.
# Next Steps
Deepen churn analysis by segmenting users into high, medium, and low activity groups.
Incorporate external factors (e.g., seasonality, demographics, app usage features).
Develop predictive features (e.g., average drives per week, inactive days) for churn modeling.
Communicate findings with clear dashboards for leadership and product teams.

![Bar Chart of driving days by user status](output.png)
