# 🧠 ChatGPT vs Human Text Classifier

## 📌 Overview
This project focuses on building a machine learning model to distinguish between AI-generated text (e.g., ChatGPT) and human-written text. The goal is to understand linguistic patterns and identify subtle differences between synthetic and natural language.

---

## 🎯 Objective
- Classify text as **AI-generated** or **Human-written**
- Analyze patterns in structure, vocabulary, and writing style
- Explore basic Natural Language Processing (NLP) techniques

---

## 📂 Dataset
- Dataset consists of labeled text samples:
  - AI-generated text (ChatGPT)
  - Human-written text  
- Data was preprocessed for training and evaluation

*(You can add dataset source here if available)*

---

## ⚙️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Natural Language Processing (NLP) techniques  

---

## 🔍 Workflow

1. Data Collection & Loading  
2. Text Preprocessing  
   - Lowercasing  
   - Removing stopwords  
   - Tokenization  

3. Feature Extraction  
   - TF-IDF Vectorization  

4. Model Training  
   - Trained classification model using Scikit-learn  

5. Evaluation  
   - Measured performance using accuracy and other metrics  

---

## 📊 Results
- The model was able to identify differences between AI and human text  
- Observed patterns in:
  - Sentence structure  
  - Word repetition  
  - Language consistency  


---

## 🧠 Key Insights
- AI-generated text tends to be more structured and consistent  
- Human text may show more variability and informal patterns  
- NLP techniques like TF-IDF help capture these differences effectively  

---

## 🚀 Future Improvements
- Use advanced NLP models (BERT, Transformers)  
- Increase dataset size for better generalization  
- Deploy as a web app for real-time detection  

---

## 📎 How to Run

```bash
pip install -r requirements.txt
