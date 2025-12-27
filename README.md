# Twitter-Sentiment-Analysis-with-NLP

as part of Northville High School STEAM Fair 2021 AI Project - won Most Creative Award

A Natural Language Processing project for detecting hate speech and offensive language in tweets using machine learning classification models.

## Purpose

With the exponential growth of social media content, automated detection of toxic content has become essential. Our project uses AI to flag hate speech and offensive language in tweets, helping to prevent harmful content from reaching audiences.

## Features

- **Text Preprocessing**: Comprehensive data cleaning including lemmatization, stemming, stopword removal, and slang normalization
- **NLP Techniques**: Implementation of Bag of Words and TF-IDF for text representation
- **Multiple Classifiers**: Comparison of Logistic Regression, Decision Trees, Random Forest, Gradient Boosting, and Naive Bayes
- **Data Visualization**: Word clouds and frequency analysis of hate vs. non-hate tweets
- **High Accuracy**: Achieved 88% accuracy using Logistic Regression

## Dataset

- **Source**: Kaggle Twitter Hate Speech Dataset
- **Size**: 30,000+ tweets
- **Labels**: Binary classification (0 = non-hate, 1 = hate)
- **Challenge**: Imbalanced dataset addressed through scaling techniques

## Tools Used

- Python
- Kaggle Notebooks
- Natural Language Processing (NLP)
- Scikit-learn
- TF-IDF Vectorization
- NLTK

## Methods

### 1. Data Preprocessing
- Removal of stopwords and special characters
- Slang normalization using custom dictionary
- Stemming and lemmatization for word root extraction
- Dataset balancing to handle class imbalance

### 2. Feature Extraction
- **Bag of Words**: Represents text as word frequency vectors
- **TF-IDF**: Weighs words by importance across the corpus

### 3. Classification Models
- **Logistic Regression** (88% accuracy - best performing)
- **Random Forest Classifier** (84% accuracy)
- **Decision Trees**
- **Gradient Boosting**
- **Naive Bayes**


## Key Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression | 88% |
| Random Forest | 84% |
| Other Models | <84% |



## Contributors

**Northville Artificial Intelligence Club**
- Aarav Shah
- Ashna Khetan
- Ashna Mulchandani
- Julia Huang
- Rahul Dalvi
- Yaash Kokkalera
- Yui Matsumoto

