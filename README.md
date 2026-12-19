# Oil & Gas Production Performance Analysis

## Project Overview

This project analyzes oil and gas production performance using the Volve field dataset from Norway.

The main objective is to explore production trends, investigate relationships between operational variables, and evaluate the performance of a machine learning model for oil production prediction.

## Dataset

- **Source:** Volve Field Dataset
- **Field:** Volve, Norway
- **Selected Well:** 15/9-F-11
- **Period:** 2013–2016
- **Data Type:** Daily Production Data

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Loading and Initial Exploration
2. Data Cleaning and Missing Value Analysis
3. Exploratory Data Analysis (EDA)
4. Production Trend Analysis
5. Statistical Analysis and Correlation
6. Feature Exploration
7. Multiple Linear Regression
8. Model Evaluation
9. Time-Based Model Validation

## Key Findings

- Average daily oil production increased between 2013 and 2015, then declined in 2016.
- Water Cut increased significantly from approximately 7.4% in 2013 to 79.3% in 2016.
- Oil production and gas production showed a very strong positive correlation (0.995).
- On-stream hours had a moderate positive correlation with oil production (0.568).
- Water Cut had a negative correlation with oil production (-0.398).

## Model Performance

A Multiple Linear Regression model was developed using:

- **Target:** BORE_OIL_VOL
- **Features:** ON_STREAM_HRS and WATER_CUT

| Evaluation | R² Score | MAE |
|---|---:|---:|
| Random Test Split | 0.3106 | 238.41 |
| Time-Based Test Split | -11.8729 | 609.83 |

The time-based evaluation revealed poor generalization to future observations.

## Limitations

- The analysis focuses on a single well.
- The model uses only two input features.
- The model does not capture production changes sufficiently well over time.
- Further feature engineering and time-series methods are needed.

## Future Improvements

- Explore additional operational and technical variables.
- Compare different regression and machine learning algorithms.
- Investigate time-series forecasting methods.
- Evaluate the approach on additional wells.

## Repository Contents

- `01_Volve_Data_Exploration.ipynb` — Data analysis and modeling notebook.
- `README.md` — Project documentation.
- `Volve-production-data.xlsx` — Original dataset (not necessarily included in the public repository).

## Conclusion

This project demonstrates an end-to-end data analysis workflow for oil and gas production data, from exploratory analysis to statistical modeling and time-based evaluation.

The results highlight the importance of operational variables and temporal validation when developing predictive models for production performance.
## Data Visualizations

### 1. Annual Oil Production Trend

![Annual Oil Production](images/oil_production_trend.png)

### 2. Annual Water Cut Trend

![Annual Water Cut](images/water_cut_trend.png)

### 3. Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)