Movie Recommendation System
Overview

This project is a Content-Based Movie Recommendation System built using Python and Machine Learning. It recommends movies similar to a selected movie based on genres, keywords, cast, crew, and movie overview.

Dataset

The project uses the TMDB 5000 Movie Dataset:

tmdb_5000_movies.csv
tmdb_5000_credits.csv
Features
Recommend top 5 similar movies
Content-based filtering
Movie similarity calculation using cosine similarity
Interactive web application using Streamlit
Technologies Used
Python
Pandas
NumPy
Scikit-learn
NLTK
Streamlit
Project Structure

movie-recommendation-system/

├── app.py

├── movie_list.pkl

├── similarity.pkl

├── tmdb_5000_movies.csv

├── tmdb_5000_credits.csv

└── README.md

Installation
Clone the repository

git clone

Install dependencies

pip install -r requirements.txt

Run the application

streamlit run app.py

Machine Learning Techniques
Data Preprocessing
Feature Engineering
Text Vectorization
Cosine Similarity
# Movie Recommendation System

This project recommends movies based on content similarity.
