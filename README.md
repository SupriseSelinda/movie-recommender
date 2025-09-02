# 🎬 Movie Recommendation System

This project implements two types of recommendation systems:
1. **Collaborative Filtering (CF)** – based on user similarity using ratings.
2. **Content-Based Filtering (CBF)** – based on movie genres.

The goal is to compare the effectiveness of both approaches using a sample dataset (`movies.csv`).

---

## 📂 Dataset
The dataset (`movies.csv`) contains:
- `user_id` → ID of the user  
- `movie_title` → Title of the movie  
- `rating` → User’s rating of the movie  
- `genres` → Movie genres (e.g., `Comedy|Romance`)

Example:

```csv
user_id,movie_title,rating,genres
1,Toy Story,5,Animation|Comedy
1,Jumanji,3,Adventure|Children
2,Toy Story,4,Animation|Comedy
2,Grumpier Old Men,5,Romance|Comedy
3,Jumanji,4,Adventure|Children
