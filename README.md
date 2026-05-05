# 🎬 IMDB Sentiment Analysis: Machine Learning Classification

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange.svg)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-success.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

## 📌 Project Overview
This project focuses on building a robust Natural Language Processing (NLP) pipeline to automatically classify movie reviews as **Positive** or **Negative**. Developed with a focus on clean code and system optimization, this model serves as a foundational text-classification engine that can be seamlessly integrated into dynamic web or mobile application backends.

The project rigorously follows the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) methodology, ensuring a professional lifecycle from business understanding to model evaluation.

## 🚀 Features
* **Custom Text Preprocessing:** Minimalist and efficient text cleaning using Regex (removing HTML tags, special characters, and standardizing text).
* **TF-IDF Vectorization:** Transforming textual data into highly sparse 5,000-dimensional mathematical matrices while preventing data leakage.
* **Algorithm Showdown:** Comparative analysis of three powerful traditional ML algorithms.
* **Hyperparameter Optimization:** Fine-tuning the champion model using `GridSearchCV` to prevent overfitting and achieve maximum predictive accuracy.

## 🧠 Model Performance & Showdown

Different classification algorithms were trained and evaluated on 12,500 unseen test reviews. Here are the benchmarking results:

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Multinomial Naive Bayes** | 84.81% | 0.85 | 0.85 | 0.85 |
| **Linear Support Vector Classifier (LinearSVC)** | 88.52% | 0.89 | 0.88 | 0.89 |
| **Logistic Regression (Base)** | 88.70% | 0.89 | 0.89 | 0.89 |
| **🏆 Logistic Regression (GridSearchCV Optimized)** | **[Buraya Final Yüzdeni Yaz]%** | **[P]** | **[R]** | **[F1]** |

> *Note: The Optimized Logistic Regression model was achieved by tuning the 'C' regularization parameter using 5-fold Cross-Validation.*

## ⚙️ Methodology (CRISP-DM)
1. **Business Understanding:** Defining the goal of automated customer feedback analysis.
2. **Data Understanding:** Exploring the balanced 50K IMDB dataset (25K positive, 25K negative).
3. **Data Preparation:** Text cleaning and TF-IDF feature extraction.
4. **Modeling:** Training Naive Bayes, LinearSVC, and Logistic Regression.
5. **Evaluation:** Analyzing Confusion Matrices and tuning hyperparameters.

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Classification, Model Selection, Metrics)
* **Text Processing:** Regular Expressions (`re`)

## 🔮 Future Roadmap (Mobile-Ready Backend)
* [ ] **Pipeline Integration:** Combine the TF-IDF Vectorizer and the ML model into a single `sklearn.pipeline.Pipeline` for cleaner code.
* [ ] **REST API Development:** Wrap the exported model (`.pkl`) in a **FastAPI** or **Flask** endpoint.
* [ ] **Cross-Platform Integration:** Consume this API within a **Flutter / Dart** mobile application to provide real-time, on-device sentiment analysis for user inputs.

## 💻 How to Run
1. Download the dataset:
https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
2.Install required libraries:
   ```bash
   pip install pandas scikit-learn

