# 🎬 Movie Recommendation System

A Content-Based Movie Recommendation System built using Machine Learning and Streamlit. The application recommends movies similar to the one selected by the user using similarity scores generated from movie metadata.

## 🚀 Live Demo

🔗 https://mrs-tejasbabar.streamlit.app/

---

## 📌 Features

- Recommend similar movies instantly
- Interactive Streamlit web interface
- Content-based filtering approach
- Fast and user-friendly experience
- Machine Learning powered recommendations

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Pickle

---

## 📊 Dataset

This project uses the TMDB 5000 Movies Dataset containing information such as:

- Movie Title
- Genres
- Keywords
- Cast
- Crew
- Overview

The dataset is processed to generate similarity scores between movies.

---

## 🧠 How It Works

1. Movie data is preprocessed and cleaned.
2. Important features such as genres, keywords, cast, crew, and overview are combined.
3. Text data is converted into vectors.
4. Cosine Similarity is used to calculate similarity between movies.
5. When a user selects a movie, the system recommends the most similar movies.

---

## 📂 Project Structure

```text
movie-recommendation-system/
│
├── app.py
├── movies.pkl
├── movies_dict.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/tejasbabar06/movie-recommendation-system.git
```

### Navigate to Project Directory

```bash
cd movie-recommendation-system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

## 📸 Application Preview

Add screenshots of your application here.

### Home Page

![Home Page](images/home.png)

### Recommendations

![Recommendations](images/recommendation.png)

---

## 🎯 Future Improvements

- Display movie posters using TMDB API
- Add movie ratings and reviews
- Hybrid recommendation system
- Personalized user recommendations
- Improved UI/UX

---

## 👨‍💻 Author

**Tejas Babar**

B.Tech (Artificial Intelligence & Machine Learning)

Passionate about Machine Learning, Deep Learning, Data Science, and Generative AI.

GitHub: https://github.com/tejasbabar06

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
