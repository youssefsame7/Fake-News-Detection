# 📰 Fake News Detection using NLP & Machine Learning

## 📌 Overview

This project focuses on building a machine learning model to classify news articles as **real** or **fake** using Natural Language Processing (NLP) techniques.

The dataset consists of two separate sources:

* **True news dataset**
* **Fake news dataset**

These were combined, cleaned, and processed to train and evaluate multiple models.

---

## 🎯 Objectives

* Preprocess raw text data for NLP tasks
* Handle real-world data issues (encoding, noise, inconsistencies)
* Train and compare classification models
* Detect and mitigate dataset bias

---

## 📂 Dataset

The dataset contains:

* `title`: headline of the article
* `text`: full article content
* `subject`: category of the article (analyzed but not primarily used for training)

### 🔧 Data Preparation

* Combined `title` and `text` into a single feature: `content`
* Added labels:

  * `1` → Real news
  * `0` → Fake news
* Merged both datasets and shuffled the data
* Removed missing and duplicate entries

---

## ⚙️ Text Preprocessing Pipeline

The following steps were applied to clean and normalize the text:

1. **Contraction Expansion**

   * Example: `"we're" → "we are"`

2. **Lowercasing**

   * Standardized all text

3. **Tokenization**

   * Split text into words using NLTK

4. **Punctuation Removal**

   * Removed non-alphanumeric tokens

5. **Stopword Removal**

   * Removed common words (e.g., "the", "is")

6. **Lemmatization**

   * Reduced words to base form (e.g., "running" → "run")

---

## Feature Engineering

* Used **TF-IDF Vectorization** to convert text into numerical features
* Limited vocabulary size for efficiency

---

## Models Used

### 1. Naive Bayes (Baseline)

* Fast and efficient for text classification
* Provided a strong baseline

### 2. Logistic Regression

* More robust and accurate
* Captures better feature relationships

### 3. SVM with "rbf" kernel

* Complex model, great for complex data
* Fits the data and leaves an error margine

---

## Evaluation

Models were evaluated using:

* Accuracy
* Precision, Recall, F1-score

Comparison between models was performed to analyze performance differences.

---

## Challenges & Insights

### Dataset Bias

* The `subject` column showed imbalance between fake and real datasets
* Risk: model learning dataset artifacts instead of actual patterns

### Solution:

* Excluded `subject` from training
* Focused on textual features only

### Key Insight:

> Semantic correctness does not guarantee statistical fairness — models may still exploit hidden biases.

---

## Results

* models performed well on the dataset
* Logistic Regression outperformed Naive Bayes in most metrics
* Proper preprocessing significantly improved model performance

---

## Technologies Used

* Python
* Pandas
* NLTK
* Scikit-learn
* ftfy (text fixing)
* contractions

---

## Future Improvements

* Try deep learning models (LSTM, Transformers)
* Use pre-trained models (e.g., BERT)
* Perform cross-validation
* Deploy as a web app (e.g., Streamlit)

---

## Key Takeaways

* Data preprocessing is critical in NLP tasks
* Simple models can perform very well with clean data
* Understanding dataset bias is essential for building reliable models

