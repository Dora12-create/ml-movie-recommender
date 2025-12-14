#  Movie Recommendation System (Content-Based Filtering)

This project implements a **content-based movie recommendation system** using
natural language processing and machine learning techniques 
The system recommends movies similar to a given movie based on metadata such as
**overview, genres, keywords, cast, and crew**.

---

## 📌 Project Overview

The recommendation system works by:
1. Combining textual movie features into a single representation
2. Vectorizing the text data using **CountVectorizer**
3. Computing similarity between movies using **cosine similarity**
4. Recommending the top N most similar movies to a given title

This approach does **not require user ratings** and relies entirely on movie content.

---

## 📂 Dataset

The project uses movie metadata from the **TMDB dataset**, including:
- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

Features used:
- Movie overview
- Genres
- Keywords
- Cast (top 3 actors)
- Director

> ⚠️ Datasets are not included in the repository.  
> Please download them separately and update the file paths if needed.

---

## 🛠️ Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- nltk
- scikit-learn

---

## 🧠 Methodology

### 1. Data Cleaning & Preparation
- Merged movies and credits datasets
- Selected relevant columns
- Removed missing values and duplicates
- Extracted genres, keywords, cast, and director information

### 2. Feature Engineering
- Tokenized movie overviews
- Removed spaces from multi-word names
- Combined all features into a single **tags** column
- Applied **Porter Stemming** to normalize text

### 3. Vectorization
- Converted text data into numerical vectors using:
  - `CountVectorizer(max_features=5000, stop_words='english')`

### 4. Similarity Computation
- Calculated pairwise similarity using **cosine similarity**

### 5. Recommendation
- For a given movie title, the system returns the **top 5 most similar movies**



