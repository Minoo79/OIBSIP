# Car Price Prediction with Machine Learning

## 1. Project Overview

The objective of this project is to develop machine learning regression models to predict the selling prices of used cars based on their characteristics.

The project uses the Car Details V3 dataset and applies data analysis and machine learning techniques to identify the best-performing regression model.

## 2. Dataset

- Dataset: Vehicle Dataset from CarDekho
- Source: Kaggle - Vehicle Dataset from CarDekho (https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)
- Original Records: 8,128
- Final Records: 6,926

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 4. Project Workflow

1. Data Loading and Initial Inspection
2. Data Cleaning and Missing Value Handling
3. Feature Engineering:
   - Car Age Calculation
   - Brand Extraction
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing and One-Hot Encoding
6. Train-Test Split
7. Model Training and Evaluation
8. Feature Importance Analysis

## 5. Machine Learning Models

Two regression models were trained:

- Linear Regression
- Random Forest Regressor

## 6. Model Evaluation

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE (INR) | 167,255.19 | 71,878.65 |
| RMSE (INR) | 297,355.34 | 123,326.43 |
| R² Score | 0.5968 | 0.9307 |

Random Forest achieved better performance across all three evaluation metrics and was selected as the best-performing model.

## 7. Feature Importance

The most important features identified by the Random Forest model were:

- max_power
- car_age
- torque

These features accounted for the largest contributions to the model's feature importance scores.

## 8. Conclusion

The results demonstrate that Random Forest Regression performed better than Linear Regression in predicting used car selling prices on the test dataset.

The analysis also highlighted the importance of vehicle power, age, and torque in the model's predictions.

Additional information, such as the exact car model, variant, and vehicle condition, could potentially improve prediction accuracy.

## 9. Project Structure

`text
DataScience-Task3-CarPricePrediction/
│
├── Car details v3.csv
├── car_price_prediction.ipynb
├── README.md
└── screenshots/