# MBTI Classification using Tweets

## Overview
Predicts Myers-Briggs personality types from social media posts using machine learning classification and NLP techniques.

## Dataset
- **Source**: Kaggle public forum data
- **Structure**: MBTI types with corresponding last 50 posts per user

## Technical Approach
**Feature Extraction:**
- TF-IDF (top 2000 vocabulary, stopwords removed)
- Word2Vec (100-dimensional vectors, 3-word context window)

**Models:**
- Random Forest (100 trees)
- SVM (LinearSVC)  
- Multi-Layer Perceptron (2 hidden layers)

## Results
| Model | TF-IDF | Word2Vec |
|-------|---------|----------|
| SVM | 26.9% | 22.7% |
| Random Forest | 26.4% | 21.4% |
| Neural Network | 20.9% | 21.9% |

**Note**: Models heavily predict INFJ, INFP, INTJ, INTP types due to class imbalance in training data.

## Additional Analysis
- Sentiment analysis using VADER
- Topic modeling for personality insights