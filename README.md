# Comparative Analysis of Machine Learning Classifiers for Bangla Sentiment Analysis

## Overview

This project presents a comparative analysis of multiple Machine Learning classifiers for Bangla Sentiment Analysis using E-commerce review data.

The objective of this work is to evaluate how different Machine Learning algorithms perform on Bangla text classification tasks after applying standard NLP preprocessing and TF-IDF feature extraction techniques.

A total of 17 Machine Learning models, including ensemble methods and hyperparameter-optimized models, were trained and evaluated using various performance metrics such as Accuracy, Precision, Recall, F1-Score, ROC Curve, and AUC Score.

---

## Features

* Bangla Text Preprocessing
* Bangla Tokenization using BNLTK
* Stopword Removal
* Punctuation Removal
* TF-IDF Feature Extraction
* Multiple Machine Learning Classifiers
* Hyperparameter Optimization
* ROC-AUC Analysis
* Confusion Matrix Visualization
* Performance Comparison Across Models

---

## Dataset

The project uses a Bangla E-commerce Review Dataset containing positive and negative sentiment labels.

Dataset preprocessing includes:

* Tokenization
* Stopword Removal
* Punctuation Filtering
* Text Normalization

---

## NLP Pipeline

Dataset
↓
Preprocessing
↓
Tokenization
↓
Stopword Removal
↓
TF-IDF Vectorization
↓
Model Training
↓
Model Evaluation
↓
ROC-AUC Analysis
↓
Performance Comparison

---

## Models Evaluated

### Traditional Machine Learning Models

* Logistic Regression (L1)
* Logistic Regression (L2)
* Support Vector Machine (SVM)
* Random Forest
* SGD Classifier
* Decision Tree
* Ridge Classifier
* Passive Aggressive Classifier
* Logistic Regression CV
* Extra Trees Classifier
* Multinomial Naive Bayes

### Ensemble Learning Models

* AdaBoost Classifier
* Bagging Classifier
* Stacking Classifier
* Voting Classifier
* Gradient Boosting Classifier

### Hyperparameter Optimized Models

* RandomizedSearchCV Optimized SVM
* GridSearchCV Optimized Logistic Regression

---

## Evaluation Metrics

The following evaluation metrics were used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* ROC Curve
* AUC Score

---

## Technologies Used

* Python
* Google Colab
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* BNLTK
* NLTK
* SciPy

---

## Project Structure

Bangla-Sentiment-Analysis-Classifier-Comparison/

├── notebooks/
│ └── Bangla_Sentiment_Analysis_17_Classifiers.ipynb

├── dataset/
│ └── ecommerce_dataset.txt
│ └── stopwords.txt

├── results/
│ └── ROC_Curve_All_Classifiers.png
│ └── Logistic_Regression_CM.png
│ └── SVM_CM.png
│ └── Random_Forest_CM.png
│ └── Stacking_CM.png
│ └── AdaBoost_CM.png
│ └── Decision_Tree_CM.png
│ └── Ridge_CM.png
│ └── CGD_CM.png
│ └── SVM+RandomizedSearchCV_CM.png
│ └── Passive_Aggressive_CM.png

├── requirements.txt

├── README.md

├── .gitignore

---

## Future Improvements

* Word2Vec Embeddings
* FastText Embeddings
* LSTM
* BiLSTM
* GRU
* BanglaBERT
* Transformer-based Sentiment Analysis
* Deep Learning Model Benchmarking

---

## Author

Md. Tashrif Rahman

Computer Science & Engineering

Machine Learning | NLP
