# Emotion Sentiment Analysis using NLP 😊

This repository contains a Natural Language Processing (NLP) and Machine Learning project focused on classifying text into various emotion categories. The project explores different text vectorization techniques and evaluates their impact on model performance.

## 📊 Project Overview
The goal of this project is to build a machine learning model capable of accurately identifying the underlying emotion in a given text snippet. By utilizing traditional NLP feature extraction methods, the project compares how different representations of text data affect classification accuracy.

## 📂 Repository Structure
Based on the repository contents:
* **`EmotionSentiment.ipynb`**: The main Jupyter Notebook containing the data exploration, text preprocessing, feature extraction, model training, and evaluation code.
* **`Emotions dataset for NLP/`**: Directory/files containing the raw dataset components.
* **`train.txt`**: The training dataset containing text samples and their corresponding emotion labels.

## 💾 Dataset
The data used for this project is the **[Emotions Dataset for NLP](https://www.kaggle.com/datasets/praveengovi/emotions-dataset-for-nlp)** sourced from Kaggle (created by praveengovi). 
* The dataset consists of textual data mapped to various emotional states (e.g., sadness, joy, love, anger, fear, surprise).

## 🛠️ Techniques and Methodologies
To process the text data for machine learning models, the following NLP feature extraction techniques were utilized:
* **Bag of Words (BoW)**
* **Count Vectorizer**: Converts a collection of text documents to a matrix of token counts.
* **TF-IDF Vectorizer (Term Frequency-Inverse Document Frequency)**: Evaluates how relevant a word is to a document in a collection of documents.

## 📈 Results & Model Performance
Various approaches were tested to find the optimal combination of vectorization and classification. The performance results are as follows:

| Feature Extraction / Model Setup | Accuracy |
| :--- | :--- |
| **TF-IDF Vectorizer** (Baseline model) | **66%** |
| **Count Vectorizer** (Baseline model) | **76%** |
| **Logistic Regression** (Best performing) | **86%** |

*Note: Logistic Regression proved to be the most highly effective classifier for this specific NLP task, outperforming the baseline approaches significantly.*

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
