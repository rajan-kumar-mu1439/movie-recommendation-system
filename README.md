
<h1>Movie Recommendation System using Content-Based Filtering</h1>

🧾Summary

✅A machine learning–based movie recommendation system that suggests similar movies using TF-IDF vectorization and cosine similarity on movie metadata.

📌 Overview:

✅This project implements a content-based movie recommendation system that recommends movies similar to a user’s favorite movie.
✅Instead of relying on user ratings (collaborative filtering), it analyzes movie attributes such as genres, keywords, cast, director, and tagline to compute similarity.

❓ Problem Statement:

Goal:
✅Build a system that automatically recommends movies similar to a given movie using content similarity.

📂 Dataset 📊

Dataset Name:<a href="https://github.com/rajan-kumar-mu1439/movie-recommendation-system/blob/main/movies.csv">Movies Dataset</a>

Source: Public movie metadata dataset

🔑 Key Features Used:

✅genres

✅keywords

✅tagline

✅cast

✅director

🛠️ Tools & Technologies ⚙️

Programming Language: Python 

Libraries Used:

✅pandas – data handling

✅numpy – numerical operations

✅scikit-learn – TF-IDF & cosine similarity

✅difflib – approximate string matching

✅Environment: Jupyter Notebook

🧠 Methodology / Approach 🔍

Step 1️⃣: Data Loading

✅Load the movie dataset using pandas.

Step 2️⃣: Feature Selection

✅Select relevant text-based features affecting movie similarity.

Step 3️⃣: Data Preprocessing

✅Handle missing values.

✅Combine selected features into a single text column.

Step 4️⃣: Text Vectorization

✅Convert combined text data into numerical vectors using TF-IDF Vectorizer.

Step 5️⃣: Similarity Calculation

✅Compute cosine similarity between movie vectors.

Step 6️⃣: Recommendation Logic

✅Take user input (movie name).

✅Find the closest matching movie using difflib.

✅Recommend top N similar movies based on similarity score.

🔑 Key Insights 💡

✅Content-based filtering works well even without user ratings.

✅TF-IDF efficiently captures important keywords while reducing noise.

✅Cosine similarity is ideal for measuring text-based similarity.

✅Recommendation quality heavily depends on feature selection.

📈 Output / Model Result 🎯

✅Input: Movie name 

✅Output: List of movies most similar to the input movie

▶️ How to Run This Project 🚀

Step 1️⃣: Clone the Repository
git clone https://github.com/rajan-kumar-mu1439/movie-recommendation-system.git

Step 2️⃣: Install Dependencies
pip install pandas numpy scikit-learn

Step 3️⃣: Run the Notebook

Open movie_recommendation.ipynb

Run all cells sequentially

Enter a movie name when prompted

🧪 Result & Conclusion 🏁

✅The project successfully demonstrates a content-based movie recommendation system using NLP techniques.
✅It provides relevant recommendations without requiring user history or ratings.

🔮 Future Work 🔧

✅Add collaborative filtering (hybrid model)

✅Improve recommendations using word embeddings (Word2Vec / BERT)

✅Build a web interface using Streamlit or Flask

✅Include user ratings and feedback loop

✅Optimize performance for large-scale datasets

👤 Author & Contact 📬

Author: Rajan Kumar

Role: Aspiring Data Scientist / Machine Learning Enthusiast

📧 Email: rajankumarmu1439@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/rajan-kumar-mu1439/
