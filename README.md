# AI_based_movie_recommendation_system

# 🎬 AI-Based Movie Recommendation System

\<p align="center">   A simple and interactive movie recommendation system that helps users discover movies similar to their favourites. \</p>

---

## 📌 Overview

This project is an interactive movie recommendation system built using Python. It uses a **Content-Based Filtering** approach to suggest movies based on similarities in their content, including genres, keywords, cast, and crew.

The application provides a simple and user-friendly interface where users can search for a movie and discover five similar recommendations.

## ✨ Features

- 🔍 **Movie Search:** Search for a movie by entering or selecting its name.
- 🎯 **Top 5 Recommendations:** Get five movies similar to your selected movie.
- 🎨 **Interactive Interface:** Explore recommendations through a Streamlit-based UI.
- 📊 **Data-Driven Recommendations:** Uses movie information and credits datasets.
- ⚡ **Faster Loading:** Stores processed data and the similarity matrix in Pickle files for reuse.

## 🛠️ Technology Stack

| Technology   | Purpose                                                 |
| ------------ | ------------------------------------------------------- |
| Python 3     | Data processing and application logic                   |
| Pandas       | Data cleaning and manipulation                          |
| Scikit-learn | Text feature extraction and similarity computation      |
| Streamlit    | Interactive web interface                               |
| Pickle       | Saving and loading processed data and similarity matrix |

## ⚙️ How It Works

The recommendation system follows these steps:

1. **Data Collection:** Loads movie information from `movies.csv` and `credits.csv`.
2. **Data Preprocessing:** Combines relevant features such as genres, keywords, cast, and crew into a single `tags` column.
3. **Text Vectorization:** Converts textual features into numerical vectors using CountVectorizer.
4. **Similarity Calculation:** Computes cosine similarity between movies.
5. **Movie Recommendation:** Returns the top five movies most similar to the selected movie.

## 🔄 Recommendation Workflow

```text
       Movie Datasets
              |
              ▼
      Data Preprocessing
              |
              ▼
      Feature Combination
              |
              ▼
       CountVectorizer
              |
              ▼
     Cosine Similarity
              |
              ▼
      Movie Selection
              |
              ▼
    Top 5 Recommendations
```

## 📂 Dataset

The project uses two datasets:

| Dataset       | Description                                                                    |
| ------------- | ------------------------------------------------------------------------------ |
| `movies.csv`  | Contains movie information such as title, overview, genres, and other details. |
| `credits.csv` | Contains cast and crew information for movies.                                 |

## 📸 Application Preview



## 🚀 Future Improvements

- Display movie posters and additional movie details.
- Improve movie search functionality.
- Enhance the user interface.
- Deploy the application online.

## 👩‍💻 Author

**Vaishnavi Bajpai**

[GitHub Profile](https://github.com/Vaishnavibajpai11)

---

⭐ If you find this project interesting, consider giving it a star!
rew information

