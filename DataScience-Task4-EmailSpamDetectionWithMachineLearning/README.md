# Email Spam Detection Using Machine Learning

## Project Overview

This project focuses on building a machine learning model to classify SMS messages as either spam or ham (legitimate messages).

Using Natural Language Processing (NLP) techniques and TF-IDF feature extraction, two classification algorithms, Multinomial Naive Bayes and Logistic Regression, were implemented and evaluated.

The project also investigates the effect of stemming on model performance and uses WordCloud visualizations to explore common words in spam and ham messages.

## Dataset

The SMS Spam Collection dataset was used for this project. It contains SMS messages labeled as either spam or ham.

- Source: [SMS Spam Collection – Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- Original dataset shape: 5,572 rows and 5 columns
- Final cleaned dataset shape: 5,169 rows and 2 columns
- Target variable: label
- Text variable: message

The dataset contains two classes:
- Ham: Legitimate messages
- Spam: Unwanted or promotional messages

## Technologies and Libraries

The project was developed using Python and Jupyter Notebook.

Main libraries and tools:
- pandas & NumPy: Data manipulation and analysis
- Matplotlib & Seaborn: Data visualization
- NLTK: Stopword removal and stemming
- Regular Expressions (re): Text cleaning
- Scikit-learn: TF-IDF vectorization, model training, and evaluation
- WordCloud: Word frequency visualization

## Data Cleaning and Preprocessing

The following data cleaning steps were performed:

- Removed unnecessary columns.
- Renamed the relevant columns to label and message.
- Removed 403 duplicate rows.
- Checked for missing values, empty messages, and invalid labels.

The text preprocessing pipeline included:

- Converting messages to lowercase.
- Removing punctuation while preserving numbers.
- Removing English stopwords while retaining negation words such as "not", "no", and "nor".
- Applying Porter Stemming to reduce words to their root forms.

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify patterns in the messages.

Key findings:
- Ham messages: 4,516 (87.37%)
- Spam messages: 653 (12.63%)
- Spam messages were generally longer than ham messages.
- Ham messages showed greater variation in message length.

The class distribution also revealed an imbalance between spam and ham messages.

## Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert text messages into numerical features suitable for machine learning models.

The dataset was divided into training and testing sets using an 80/20 split:

- Training samples: 4,135
- Testing samples: 1,034

TF-IDF vectorization was fitted on the training data and then applied to the testing data to prevent data leakage.

## Model Training

Two classification algorithms were implemented:

1. Multinomial Naive Bayes
2. Logistic Regression

Both models were trained using TF-IDF features and evaluated on the same testing set.

## Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The evaluation focused on spam detection performance, with particular attention to recall because missed spam messages may reach the user's inbox.

### Performance Comparison

The following table presents the results obtained after applying stemming:

| Metric | Multinomial Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 96.23% | 96.23% |
| Precision | 98.94% | 100.00% |
| Recall | 70.99% | 70.23% |
| F1-score | 82.67% | 82.51% |

Multinomial Naive Bayes achieved slightly higher recall and F1-score, while Logistic Regression achieved perfect precision on the testing set.

## Effect of Stemming

The effect of Porter Stemming on model performance was investigated by training and evaluating both classifiers with and without stemming.

The results showed that stemming improved all four evaluation metrics for both models.
Multinomial Naive Bayes with stemming achieved the highest recall and F1-score among the tested models.

## Bonus: WordCloud Visualization

Separate WordCloud visualizations were generated for spam and ham messages to explore their most frequent words.

Key observations:
- Spam messages frequently contained words such as "free", "call", "mobile", "text", "win", and "offer".
- Ham messages commonly contained conversational words such as "u", "im", "ok", "go", "come", and "love".

These visualizations highlighted differences in vocabulary between spam and legitimate messages.

## Conclusion

The experimental results demonstrate that TF-IDF combined with machine learning algorithms can effectively classify SMS messages as spam or ham.

Among the tested models, Multinomial Naive Bayes with stemming achieved the best overall performance in terms of recall and F1-score.

Although the models achieved high accuracy and precision, their recall scores indicate that some spam messages were still misclassified as legitimate messages. Further improvements could focus on reducing false negatives and improving spam detection performance.

## Project Structure

`text
DataScience-Task4-EmailSpamDetectionWithMachineLearning/
│
├── spam_detection.ipynb
├── README.md
└── Spam_Detection_screenshots