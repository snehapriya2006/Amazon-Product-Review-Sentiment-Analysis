# Amazon Sentiment Analysis

## Project Overview

This project performs sentiment analysis on Amazon product reviews using Machine Learning. The model classifies customer reviews into three sentiment categories:

- Positive
- Neutral
- Negative

The project includes data preprocessing, exploratory data analysis (EDA), feature extraction using TF-IDF, model training, evaluation, and sentiment prediction for new reviews.

## Dataset

Dataset: Amazon Reviews Dataset

The dataset contains Amazon customer reviews and their corresponding ratings. The ratings are converted into sentiment labels as follows:

- Ratings 1–2 → Negative
- Rating 3 → Neutral
- Ratings 4–5 → Positive

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- NLTK
- Scikit-learn
- Joblib
- 
## Machine Learning Models

The following models were trained and compared:

- Logistic Regression
- Multinomial Naive Bayes
- Linear Support Vector Classifier (Linear SVC)

Among these, Logistic Regression achieved the best performance and was selected as the final model.

## Project Structure
Amazon_Sentiment_Analysis/
│
├── data/
├── models/
├── notebooks/
├── src/
├── requirements.txt
└── README.md

## Features

- Data Cleaning
- Text Preprocessing
- Exploratory Data Analysis
- TF-IDF Feature Extraction
- Model Training
- Model Evaluation
- Confusion Matrix Visualization
- Sentiment Prediction on New Reviews
- Model Saving using Joblib
- 
## How to Run

1. Install all required libraries.
   
pip install -r requirements.txt

2. Open the Jupyter Notebook.

3. Run all cells.

4. Enter a new Amazon review to predict its sentiment.

## Model Performance

Final Model: Logistic Regression

Accuracy: **65.1%**

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
  
## Future Improvements

- Use BERT Transformer models
- Hyperparameter tuning
- Improve Neutral sentiment classification
- Deploy using Streamlit or Flask

## Author

Sneha Priya Namburu
B.Tech Student
Machine Learning Project