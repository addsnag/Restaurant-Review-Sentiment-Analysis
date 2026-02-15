# 🍽️ Restaurant Review Sentiment Analysis

A Natural Language Processing (NLP) project that classifies restaurant reviews into **Positive** or **Negative** sentiments using Machine Learning.  
This repository demonstrates a complete end-to-end NLP pipeline from raw text preprocessing to model deployment.

---

## 📌 Project Overview

In the hospitality industry, customer feedback is a goldmine of information.  
This project automates the analysis of that feedback by classifying reviews:

- ✅ **Positive (1):** High satisfaction, praise for food or service  
- ❌ **Negative (0):** Dissatisfaction, complaints, or poor experiences  

---

## 🧠 NLP Workflow

The project follows a structured machine learning pipeline:

1. **Data Ingestion:** Loading the `.tsv` dataset  
2. **Text Preprocessing:**
   - Removing non-alphabetic characters (Regex)
   - Lowercasing all text
3. **Stopword Removal:** Filtering out common words (e.g., *"the"*, *"a"*)  
4. **Stemming:** Reducing words to their root form (e.g., *"loved"* → *"love"*)  
5. **Feature Extraction:** Converting text to numerical data using the **Bag of Words (BoW)** model via `CountVectorizer`  
6. **Model Training:** Utilizing the **Multinomial Naive Bayes** algorithm  
7. **Evaluation:** Measuring performance on unseen test data  

---

## 🚀 Key Features

- ✅ End-to-End Pipeline: From raw `.tsv` files to a predictive model  
- 🧹 Text Cleaning: Robust preprocessing using NLTK  
- 🔢 Vectorization: Efficient feature extraction with Scikit-Learn  
- ✨ Inference: Supports predicting sentiment for custom, real-world reviews  

---

## 📂 Dataset Information

The dataset consists of **1,000 restaurant reviews** formatted in a Tab-Separated Values (TSV) file.

- **File:** `Restaurant_Reviews.tsv`  
- **Columns:**  
  - `Review` (Text)  
  - `Liked` (Binary: 0 or 1)  

---

## 📊 Model Performance

The Multinomial Naive Bayes classifier achieves a consistent baseline performance:

- **Accuracy:** ~77% – 78%  
- **Model Type:** Generative Probabilistic Classifier  

---

## 🛠️ Technologies Used

- **Python** — Core programming language  
- **NLTK** — Stemming and stopword management  
- **Scikit-Learn** — Vectorization, model training, evaluation  
- **Pandas & NumPy** — Data manipulation and processing  

---

## ⚙️ Installation & Setup

### Clone the repository

```bash
git clone https://github.com/addsnag/Restaurant-Review-Sentiment-Analysis.git
cd Restaurant-Review-Sentiment-Analysis
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the analysis

Launch the Jupyter Notebook:

```bash
jupyter notebook NLP.ipynb
```

---

## 🔮 Future Enhancements

- [ ] Implement **TF-IDF Vectorization** to compare against Bag of Words  
- [ ] Use **Random Forest / XGBoost** for potentially higher accuracy  
- [ ] Integrate Deep Learning models (**LSTM / BERT**) for contextual understanding  
- [ ] Build a **Flask or Streamlit Web App** for real-time sentiment testing  

---

## ⭐ Support

If you found this project helpful, consider giving the repository a ⭐!
