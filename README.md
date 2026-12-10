# Sentiment Analysis of Restaurant Reviews

A Python and Google Colab project for analyzing restaurant customer reviews and classifying them as **POSITIVE** or **NEGATIVE**.

## Overview
* **Dataset:** Restaurant reviews dataset (`.tsv` format with `Review` and `Liked` columns).
* **Text Preprocessing:** Uses `preprocess_text()` and `NLTK` (`stopwords`) to clean and prepare review text.
* **Sentiment Prediction:** Uses `predict_sentiment()` to classify sample restaurant reviews as positive or negative.

## Tools & Libraries
* **Python** & **Google Colab**
* **NumPy**, **Pandas**, `csv`
* **NLTK** (`stopwords`)

## Sample Predictions Tested
* `'The food is really bad.'` → **NEGATIVE**
* `'The food was pretty bad'` → **NEGATIVE**
* Sample positive review test → **POSITIVE**


