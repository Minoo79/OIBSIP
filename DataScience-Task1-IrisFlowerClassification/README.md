# Iris Flower Classification

## Project Overview

This project focuses on building machine learning classification models to identify the species of Iris flowers based on their physical measurements.

The objective is to classify Iris flowers into three species:

- Setosa
- Versicolor
- Virginica

## Dataset

The Iris dataset is provided by sklearn.datasets.load_iris() and contains 150 samples across three species.

Each sample includes four numerical features:

- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

The dataset is loaded directly from Scikit-learn, so no external download is required.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Feature Selection
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Error Analysis
10. Feature Selection Experiment
11. Model Comparison
12. Conclusion

## Machine Learning Models

Two classification algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)

Both models were evaluated using all four features and then compared with models trained using only Petal Length and Petal Width.

## Results

The models were evaluated on a test set containing 30 samples.

| Model | Features | Accuracy |
|---|---|---:|
| Logistic Regression | All 4 Features | 93.3% |
| KNN | All 4 Features | 93.3% |
| Logistic Regression | Petal Length & Width | 93.3% |
| KNN | Petal Length & Width | 96.7% |

The KNN model trained using only Petal Length and Petal Width achieved the highest accuracy of 96.7%.

The results suggest that selecting relevant features can improve classification performance while reducing the number of input variables.

## Conclusion

This project demonstrated how machine learning algorithms can be used to classify Iris flower species based on physical measurements.

The comparison showed that KNN with two selected features achieved the best performance among the tested models.

Further evaluation using cross-validation could provide a more reliable estimate of model performance.

## Project Files

- iris_classification.ipynb — Jupyter Notebook containing the complete implementation, visualizations, and evaluation results.
- README.md — Project documentation.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open iris_classification.ipynb in Jupyter Notebook or VS Code.
4. Run the notebook cells sequentially.
