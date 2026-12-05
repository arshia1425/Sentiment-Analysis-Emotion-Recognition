# Sentiment Analysis & Emotion Recognition from Text

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arshia1425/Sentiment-Analysis-Emotion-Recognition/blob/main/Sentiment_Tweets.ipynb)

## Project Overview

An AI/ML-based system designed to automatically identify sentiments and emotions from textual data using Natural Language Processing (NLP), Machine Learning, Ensemble Learning, and Deep Learning.

The project analyzes customer opinions and emotional expressions from Dell-related tweets.

## Key Features

- Sentiment classification into Positive, Negative, and Neutral.
- Emotion recognition across eight emotion categories.
- Automated text cleaning and preprocessing.
- TF-IDF feature extraction and label encoding.
- Comparison of six supervised machine learning algorithms.
- Ensemble learning using Voting Classifier.
- Contextual emotion recognition using fine-tuned BERT.
- Custom text prediction and model saving.

## Dataset Description

| Attribute | Details |
|---|---|
| Dataset Source | Kaggle |
| Dataset Type | Secondary Dataset |
| Original Records | 24,970 |
| Removed Empty Tweets | 68 |
| Final Records | 24,902 |
| Original Columns | 9 |
| TF-IDF Features | 5,000 |
| Training Samples | 19,921 |
| Testing Samples | 4,981 |
| Train-Test Split | 80:20 |
| Sentiment Classes | 3 |
| Emotion Classes | 8 |

## Technologies and Tools

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Hugging Face Transformers
- BERT
- Joblib

## Project Workflow

1. Dataset Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering and Label Encoding
5. TF-IDF Vectorization
6. Model Training and Cross-Validation
7. Model Evaluation
8. Feature Optimization and Ensemble Learning
9. BERT Fine-Tuning
10. Best Model Selection
11. Custom Text Prediction

## Machine Learning Algorithms

- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

## Model Performance

| Model | Sentiment Accuracy | Emotion Accuracy |
|---|---:|---:|
| Logistic Regression | 76.39% | 63.98% |
| Naive Bayes | 71.21% | 58.42% |
| SVM | 75.83% | 63.72% |
| KNN | 63.12% | 51.72% |
| Decision Tree | 67.14% | 52.08% |
| Random Forest | 74.46% | 60.99% |
| Voting Classifier | 76.81% | - |
| Fine-tuned BERT | - | 70.29% |

## Final Model Selection

- Sentiment Analysis: Voting Classifier (76.81%)
- Emotion Recognition: Fine-tuned BERT (70.29%)

BERT improved emotion classification accuracy from 64.65% to 70.29% compared to optimized TF-IDF with Logistic Regression.

## Emotion Categories

- Anger
- Anticipation
- Disgust
- Fear
- Joy
- Optimism
- Sadness
- Surprise

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Five-Fold Cross-Validation

## How to Run

1. Open Sentiment_Tweets.ipynb using Google Colab.
2. Install the required dependencies.
3. Obtain the dataset from Kaggle.
4. Update the dataset and saved model paths.
5. Execute the notebook cells in sequence.
6. Enter custom text for sentiment and emotion prediction.

A GPU runtime is recommended for BERT training.

## Applications

- Customer Feedback Analysis
- Social Media Monitoring
- Brand Reputation Analysis
- Public Opinion Analysis
- Customer Experience Management

## Future Scope

- Real-time web application deployment.
- Multilingual sentiment and emotion recognition.
- Improved performance on minority emotion classes.
- Advanced transformer-based models.
- Larger and more diverse datasets.

## Project Contributors

- Arshia Bansal
- Arshman Kaur
- Dhruv Garg
- Jashanpreet Singh

## Academic Information

Department of Computer Science and Engineering

Chitkara University, Punjab, India

Artificial Intelligence and Machine Learning (24CSE0316)
