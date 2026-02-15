# 🍽️ Restaurant Review Sentiment Analysis (NLP)

This project uses Natural Language Processing (NLP) and Machine Learning to classify restaurant reviews as Positive or Negative.

---

## 📌 Project Overview
- Text preprocessing (stopwords removal + stemming)
- Feature extraction using Bag of Words
- Model training using Multinomial Naive Bayes
- Accuracy: 77.5%
- Supports custom review prediction

---

## 🚀 Example Prediction

```python
print(predict_review("The food was amazing"))
# Positive 😊

print(predict_review("The service was terrible"))
# Negative 😡
