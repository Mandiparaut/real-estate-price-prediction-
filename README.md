# Real Estate Price Prediction

Machine learning project predicting US real estate sale prices using a dataset of 1M+ records spanning 2001–2022.

## Overview
Built as part of the Big Data Analytics program at Georgian College (2024). The project covers the full ML pipeline — from data wrangling and EDA to model training and comparison across four regression techniques.

## Dataset
- **Source:** US Real Estate Sales 2001–2022 (Connecticut)
- **Size:** 1,097,629 records, 14 features
- **Features:** Assessed value, sale amount, sales ratio, property type, residential type, town, date

## My Contributions
- Data wrangling and cleaning (Pandas, NumPy)
- Exploratory data analysis and visualization (Matplotlib, Seaborn)
- Linear Regression model (R² = 75.4%)

## Models Compared
| Model | R² Score |
|-------|----------|
| Linear Regression | 75.4% |
| Bayesian Regression | 75.4% |
| KNN | 64.8% |
| SVR | 20.0% |

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Key Findings
Linear and Bayesian Regression performed best, reflecting the linear relationship between assessed value and sale amount. KNN also performed well given the clustered nature of the data.
