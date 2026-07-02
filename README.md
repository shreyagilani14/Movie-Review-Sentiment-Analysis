# 🎬 Movie Review Sentiment Analysis

## 📖 Overview
This project uses machine learning to classify movie reviews as **positive** or **negative**.  
It’s a beginner-friendly project that demonstrates text preprocessing, feature extraction, model training, and evaluation.

---

## 🛠️ Tech Stack
- **Python 3**
- **Jupyter Notebook**
- **NLTK** (for dataset)
- **scikit-learn** (for ML models)
- **pandas, numpy** (for data handling)
- **matplotlib** (for visualization)

---

## 📂 Dataset
- Source: [NLTK Movie Reviews Corpus](https://www.nltk.org/nltk_data/)
- Contains 2,000 movie reviews labeled as *positive* or *negative*.

---

## 🚀 Steps in the Project
1. **Data Loading**  
   Import movie reviews dataset from NLTK.

2. **Preprocessing**  
   - Clean text  
   - Convert to numerical features using **TF-IDF Vectorizer**

3. **Model Training**  
   - Logistic Regression (baseline model)  
   - Other models tested: Naive Bayes, SVM

4. **Evaluation**  
   - Accuracy score  
   - Confusion matrix  

5. **Prediction**  
   - Test the model with custom reviews.

---

## 📊 Results
- Achieved ~85–90% accuracy with Logistic Regression.
- Model successfully distinguishes positive vs. negative reviews.

---

## 💡 Future Improvements
- Use deep learning models like **LSTM** or **BERT**.
- Build a web app with **Streamlit** for interactive predictions.
- Deploy the model on **Hugging Face** or **Heroku**.

---

## ▶️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/movie-review-sentiment-analysis.git
