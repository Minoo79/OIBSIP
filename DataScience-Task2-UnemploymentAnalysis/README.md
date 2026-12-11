# Unemployment Analysis in India

## 1. Project Overview

This project focuses on exploratory data analysis (EDA) of unemployment trends in India from May 2019 to June 2020, with particular attention to regional differences and changes during the early COVID-19 period.

The analysis aims to identify unemployment patterns across regions, examine changes over time, and explore the relationship between unemployment, employment, and labour force participation.

## 2. Objectives

- Analyze average unemployment rates across different regions.
- Examine monthly unemployment trends.
- Compare unemployment patterns across selected regions.
- Identify the 10 regions with the highest average unemployment rates.
- Explore correlations between unemployment, estimated employment, and labour force participation.
- Compare unemployment levels before March 2020 and during the early COVID-19 period.

## 3. Dataset

Dataset Name: Unemployment in India

Source: Kaggle - Unemployment in India (https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

Time Period: May 2019 – June 2020

Original Shape: 768 rows × 7 columns

Shape After Cleaning: 740 rows × 7 columns

The dataset includes regional unemployment rates, estimated employment figures, labour force participation rates, dates, and other related information.

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 5. Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Removed 28 completely empty rows.
- Removed leading and trailing spaces from column names and date values.
- Converted the Date column to datetime format.
- Checked for missing values and duplicate records.

After cleaning, the dataset contained 740 rows with no missing values or duplicate records.

## 6. Exploratory Data Analysis

The project includes the following analyses:

1. Region-wise Average Unemployment Rate: Compared average unemployment rates across regions.
2. Month-wise Unemployment Trends: Examined changes in unemployment rates over time.
3. Regional Comparison: Analyzed unemployment trends across Assam, Kerala, Himachal Pradesh, and Tripura.
4. Top 10 Regions: Identified regions with the highest average unemployment rates.
5. Correlation Analysis: Examined linear relationships between unemployment, estimated employment, and labour force participation.
6. COVID-19 Period Comparison: Compared average unemployment rates before March 2020 and during March–June 2020.
7. Employment and Labour Force Participation Trends: Examined changes in estimated employment and labour force participation over time.

## 7. Key Findings

- Tripura recorded the highest average unemployment rate (approximately 28.35%), while Meghalaya recorded the lowest (approximately 4.79%).
- The average unemployment rate increased from approximately 9.51% before March 2020 to 17.77% during March–June 2020.
- The average unemployment rate during the COVID-19 onset period was approximately 1.87 times the earlier average.
- 22 out of 28 regions recorded their highest unemployment rates in April or May 2020.
- Estimated employment and labour force participation both experienced sharp declines in April 2020, followed by partial recovery in May and June.
- The correlation analysis revealed weak linear relationships between the selected variables.

## 8. Limitations

- The dataset covers a limited period, from May 2019 to June 2020.
- The analysis uses regional data and averages, which may hide differences within individual regions.
- The dataset provides estimated employment figures rather than a separate employment rate variable.
- Regional labour force participation rates are averaged without population weighting.
- Correlation does not establish causation.
- The observed changes during the COVID-19 onset period do not prove that the pandemic was the sole cause of increased unemployment.

## 9. Project Structure
`text
DataScience-Task2-UnemploymentAnalysis/
│
├── unemployment_analysis.ipynb
├── Unemployment in India.csv
└── README.md
## 10. How to Run

1. Clone or download this repository.

2. Make sure Python and Jupyter Notebook are installed.

3. Install the required libraries:

   pip install pandas numpy matplotlib seaborn jupyter

4. Open unemployment_analysis.ipynb in Jupyter Notebook or VS Code.

5. Run the notebook cells in order.


## 11. Conclusion

This project highlights regional differences and significant changes in India's labour market during the early COVID-19 period.

Through exploratory data analysis and visualization, it provides insights into unemployment, estimated employment, and labour force participation trends.

The findings should be interpreted with caution due to the dataset's limited time coverage and observational nature.
