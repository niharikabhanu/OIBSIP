# Email Spam Detection using Machine Learning

## 📌 Project Overview

This project implements a Natural Language Processing (NLP) based spam detection system that classifies messages as **Spam** or **Ham (Legitimate)** using Machine Learning techniques.

The project uses the **SMS Spam Collection Dataset**, which is the dataset recommended in the Oasis Infobyte internship guidelines. Although the dataset contains SMS messages rather than emails, the same Natural Language Processing (NLP) techniques and machine learning algorithms can be applied to email spam detection because both involve binary text classification. The text messages are preprocessed, converted into numerical features using TF-IDF Vectorization, and classified using Multinomial Naive Bayes and Logistic Regression models.

---

## 🎯 Objective

To build an NLP-based binary classification model that accurately distinguishes spam messages from legitimate (ham) messages using text preprocessing, TF-IDF vectorization, and machine learning algorithms.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- WordCloud
- Jupyter Notebook

---

## 📂 Dataset

**Dataset Used:** SMS Spam Collection Dataset

The dataset contains **5,572 SMS messages** labeled as:

- **Ham** – Legitimate messages
- **Spam** – Unwanted or promotional messages

---

## 🔄 Project Workflow

1. Load Dataset
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Text Preprocessing
5. TF-IDF Vectorization
6. Train-Test Split
7. Train Multinomial Naive Bayes Model
8. Train Logistic Regression Model
9. Model Evaluation
10. Word Cloud Visualization
11. Conclusion

---

## 📊 Models Used

- Multinomial Naive Bayes
- Logistic Regression

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🏆 Results

| Model | Accuracy |
|--------|----------|
| Multinomial Naive Bayes | **97%** |
| Logistic Regression | **94%** |

Based on the evaluation metrics, **Multinomial Naive Bayes** performed better than Logistic Regression. It achieved higher accuracy, better recall, and a higher F1-score, making it the preferred model for this spam detection task.

---

## 📁 Project Structure

```
DataScience-Task4-EmailSpamDetection/
│
├── EmailSpamDetection.ipynb
├── spam.csv
├── README.md
```

---

## 🚀 Future Improvements

- Apply stemming or lemmatization for enhanced text preprocessing.
- Experiment with additional machine learning models such as Support Vector Machine (SVM).
- Deploy the trained model as a web application using Flask or Streamlit.
- Train the model on real-world email datasets for broader applicability.

---

## 👩‍💻 Author

**Niharika Bhanu**

**Oasis Infobyte Internship – Data Science**
