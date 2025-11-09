# 🧠 Fake News Sniffer: Classify News Headlines

A simple NLP-based machine learning project that detects whether a news headline is **real** or **fake**.

---

## 📌 Overview
This project builds a **binary text classifier** using Natural Language Processing techniques.  
It analyzes linguistic patterns in headlines (like tone, vocabulary, and structure) to identify fake or real news.

---

## ⚙️ Features
- Preprocessing: Tokenization, Lemmatization, Stopword Removal  
- Feature Extraction: **TF-IDF**, **n-grams**, and **Readability metrics**  
- Models Used:  
  - Logistic Regression  
  - Multinomial Naive Bayes  
  - Support Vector Machine (SVM)  
- Evaluation: Accuracy, F1-score, Confusion Matrix  

---

## 🧩 Dataset
- Two CSV files:  
  - `real.csv` → Real news headlines  
  - `fake.csv` → Fake news headlines  
- Each file contains a single column: `headline`.

---

## 🚀 How to Run (Colab)
1. Upload `real.csv` and `fake.csv` to Colab.  
2. Run all cells from the provided notebook.  
3. Train models and view accuracy results.  
4. Test custom headlines using the `predict_headline()` or `predict_headline_svm()` function.

---

## 🧪 Example
```python
Headline: "Breaking: Scientists discover new treatment for cancer"
Prediction: Fake
Model classifies based on writing style, not factual truth.)
```

---

## 💾 Output

Trained model: fake_news_lr_model.joblib

TF-IDF vectorizer: tfidf_vectorizer.joblib



---

## 🧠 Future Improvements

Use BERT / DistilBERT embeddings for semantic understanding

Expand dataset for better generalization

Build Streamlit app for live headline testing
