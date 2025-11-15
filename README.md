# Sentiment Analyzer – Movie Reviews

## Project Overview
This project builds a **sentiment analysis model** that predicts whether a movie review is **positive** or **negative**.  
It uses classical machine learning models (Logistic Regression & Naive Bayes) with TF-IDF features to analyze text.  

---

## Dataset
- 50,000 movie reviews labeled as *positive* or *negative*.  
- Source: [IMDB Movie Reviews Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)  
- Column names: `review` (text), `sentiment` (label)

---

## Project Structure
Movie Reviews/
│── sentiment_analysis.py # Main code: preprocessing, training, inference
│── sentiment_model.pkl # Saved Logistic Regression model
│── tfidf_vectorizer.pkl # Saved TF-IDF vectorizer
│── README.md # This file
│── requirements.txt # Python dependencies

---

## Installation
1. Clone the repository:

```bash
git clone <https://github.com/waheblm-hub/Movie-Review.git>
cd Movie Reviews

2. Install required packages:

```bash
pip install -r requirements.txt

## How to Run

Run the Python file to train models and save them:

python sentiment_analysis.py


Predict a new review by entering it when prompted:

Enter your review: This movie was amazing!
Sentiment: positive (confidence: 0.93)