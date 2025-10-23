# 📚 BookSense : A Semantic Book Recommender with LLMs

## 🚀 Overview
1. Clean and explore text data  
2. Build a **semantic (vector) search** engine  
3. Classify books using **zero-shot classification**  
4. Perform **sentiment and emotion analysis**  
5. Create a **Gradio web app** for book recommendations  

---

## 🧠 Notebooks
- `data-exploration.ipynb` → Data cleaning & analysis  
- `vector-search.ipynb` → Create embeddings & vector database  
- `text-classification.ipynb` → Fiction / Non-fiction classification  
- `sentiment-analysis.ipynb` → Sentiment & emotion extraction  
- `gradio-dashboard.py` → Interactive web UI  

---

## ⚙️ Requirements
- **Python 3.11+**
- Install dependencies:
  ```bash
  pip install -r requirements.txt

---

## 🔑 Environment Setup
- Setup .env file for API key
  ```bash
  OPENAI_API_KEY=your_openai_api_key

---


## ▶️ Run the App
- After running the notebooks and building your vector DB:
  ```bash
  python gradio-dashboard.py
