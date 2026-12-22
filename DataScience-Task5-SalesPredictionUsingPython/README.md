# Sales Prediction Using Python

## Project Overview

The objective of this project is to develop machine learning regression models to predict product sales based on advertising budgets across three media channels: TV, Radio, and Newspaper.

The project explores the relationships between advertising investments and sales, builds multiple regression models, and evaluates their performance to identify the best-performing model.

## Dataset

- Source: Advertising Sales Dataset – Kaggle (https://www.kaggle.com/datasets/yasserh/advertising-sales-dataset)
- Original Shape: 200 rows × 5 columns
- Final Shape: 200 rows × 4 columns

The dataset contains the following features:

- TV Ad Budget ($)
- Radio Ad Budget ($)
- Newspaper Ad Budget ($)
- Sales ($) – Target Variable

The unnecessary Unnamed: 0 column was removed during data cleaning.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Cleaning

- Loaded the advertising dataset using Pandas.
- Inspected the dataset structure and data types.
- Removed the unnecessary index column.
- Checked for missing values and duplicate records.

### 2. Exploratory Data Analysis (EDA)

- Generated descriptive statistics.
- Created a pairplot to examine relationships and distributions.
- Visualized the relationships between Sales and each advertising channel using scatter plots.
- Created correlation matrix heatmaps to analyze relationships between variables.

### 3. Model Development

The dataset was divided into training and testing sets using an 80/20 split.

Three regression models were developed:

- Linear Regression (baseline model)
- Random Forest Regressor
- Polynomial Regression (degree 2)

### 4. Model Evaluation

The models were evaluated using three regression metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest | 0.6201 | 0.7686 | 0.9813 |
| Polynomial Regression | 0.5262 | 0.6426 | 0.9869 |

Polynomial Regression achieved the lowest MAE and RMSE and the highest R² score, making it the best-performing model among the three models tested.

### 5. Residual Analysis

A residual plot was generated for Polynomial Regression to examine the distribution of prediction errors.

The residuals were scattered around the zero line without a clear systematic pattern or obvious curved or funnel-shaped distribution. This suggests that the model provides a reasonably good fit to the test data.

### 6. Advertising Channel Impact

Two approaches were used to examine the importance of advertising channels.

Random Forest Feature Importance

| Advertising Channel | Importance |
|---|---:|
| TV | 62.48% |
| Radio | 36.22% |
| Newspaper | 1.30% |

TV had the highest overall predictive importance in the Random Forest model.

Linear Regression Coefficients

| Advertising Channel | Coefficient |
|---|---:|
| Radio | 0.1892 |
| TV | 0.0447 |
| Newspaper | 0.0028 |

Radio had the largest positive coefficient, indicating the highest estimated increase in predicted sales per one-unit increase in advertising budget, while keeping the other budgets constant.

These two approaches measure different aspects of feature importance and should not be interpreted as causal effects.

## Conclusion

The results show that advertising channels have different relationships with sales.

TV demonstrated the strongest positive linear correlation with sales and the highest predictive importance according to the Random Forest model. Radio had the largest positive coefficient in the Linear Regression model.

Among the three regression models, Polynomial Regression achieved the best predictive performance, with an R² score of 0.9869.

Overall, the project demonstrates how exploratory data analysis and regression models can be used to investigate advertising effectiveness and predict sales.

## Repository Contents
- sales_prediction.ipynb – Jupyter Notebook containing the complete analysis, visualizations, model development, and evaluation.
- README.md – Project documentation.
- sales_prediction_screenshots/ – Screenshots of important project stages and results.