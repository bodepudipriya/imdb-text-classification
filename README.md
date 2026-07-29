# IMDb Text Classification

This project classifies IMDb movie reviews as positive or negative using natural language processing and machine learning.

## Tasks Completed

- Converted reviews to lowercase
- Removed HTML tags, URLs, punctuation and numbers
- Removed English stopwords
- Tokenized and lemmatized the reviews
- Extracted text features using TF-IDF
- Trained a Logistic Regression classifier
- Evaluated the model using Accuracy and F1-score
- Displayed the confusion matrix and classification report
- Identified the top 10 most important words for each sentiment class

## Model

TF-IDF Vectorizer with Logistic Regression

## Files

- `imdb_text_classification.ipynb`
- Dataset: IMDb Dataset of 50K Movie Reviews, attached separately on Kaggle because the CSV is too large for GitHub web upload.
- `IMDB Dataset.csv`

## Tools Used

- Python
- Pandas
- NLTK
- Scikit-learn
- Matplotlib
- Google Colab
