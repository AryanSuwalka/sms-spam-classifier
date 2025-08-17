# Email/SMS Spam Classifier

A complete end-to-end machine learning project that classifies SMS or Email messages as **Spam** or **Not Spam**. Built using **Python**, **NLTK**, **scikit-learn**, and **Streamlit**.

---

## 🚀 Project Overview

This project demonstrates my ability to build a full ML pipeline, including:

1. **Data preprocessing** with NLTK:
   - Tokenization
   - Stopwords removal
   - Text stemming using PorterStemmer
2. **Feature extraction** using **TF-IDF vectorizer**
3. **Model building** using a supervised learning algorithm
4. **Interactive web app** deployment using **Streamlit**

---

## 🧰 Technologies Used

- **Python 3.10**
- **NLTK** for text preprocessing
- **scikit-learn** for machine learning
- **Streamlit** for interactive app interface
- **Pickle** for saving the trained model and vectorizer

---

## 💡 Features

- Input an SMS or email message and instantly classify it as **Spam** or **Not Spam**.
- Full text preprocessing ensures accurate predictions.
- Simple, clean, and interactive UI for demonstration purposes.

---

## 📁 Project Structure

sms-spam-classifier/
│
├─ app.py # Streamlit app code
├─ model.pkl # Trained ML model
├─ vectorizer.pkl # TF-IDF vectorizer
├─ requirements.txt # Project dependencies
└─ README.md # Project documentation



---

## ⚡ How to Run

1. **Clone the repository**:

```bash
git clone https://github.com/AryanSuwalka/sms-spam-classifier.git
cd sms-spam-classifier

Create a Conda environment:

conda create -n spamenv python=3.10 -y
conda activate spamenv


Install dependencies:

pip install --upgrade pip
pip install -r requirements.txt


Run the Streamlit app:

streamlit run app.py


Enter a message in the app and click Predict to classify it as Spam or Not Spam.
```


📝 Sample Usage

Input: Hey, where have you been this whole week?
Output: Not Spam

Input: Congratulations! You won a free gift card. Click here to claim.
Output: Spam

💼 Skills Demonstrated

Text preprocessing & NLP

Supervised machine learning pipeline

Data vectorization using TF-IDF

Web app deployment using Streamlit

Version control with Git & GitHub

📌 Notes

Make sure to download NLTK resources before running the app:

import nltk
nltk.download('punkt')
nltk.download('stopwords')


This ensures that tokenization and stopwords removal work without errors.

🔗 Live Demo (Optional)

You can optionally deploy this app on Streamlit Cloud or Heroku to show a live demo in interviews.

👨‍💻 Author

Aryan Suwalka

Full ownership and implementation of this project

Designed, coded, and deployed the entire pipeline

Prepared this project to showcase my practical knowledge in NLP & ML for interviews


---

### **requirements.txt**



streamlit==1.48.1
nltk==3.9.1
scikit-learn==1.2.2
numpy==1.26.1
pandas==2.1.1
