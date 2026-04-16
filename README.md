<img width="1920" height="1020" alt="ss1" src="https://github.com/user-attachments/assets/07468400-f68a-41e5-bc1c-836a70ea661c" />
<img width="1920" height="1020" alt="ss2" src="https://github.com/user-attachments/assets/c311242f-b57c-4b92-bc03-165a5831554f" />
<img width="1920" height="1020" alt="ss1" src="https://github.com/user-attachments/assets/8f5939a5-8e29-443e-b3f4-4385c3d75382" />
# 🎬 Netflix-Style Movie Recommendation System

A machine learning-powered movie recommender built with Python and Streamlit — inspired by how Netflix suggests content you'll love.

---

## 🚀 Features

- 🎯 **Content-Based Filtering** — Recommends movies similar to one you like, based on genre analysis using TF-IDF
- 👥 **Collaborative Filtering** — Suggests movies based on what similar users have rated highly
- 🏆 **Popular Movies** — Shows top-rated movies with at least 50 ratings
- 🎛️ **Interactive UI** — Clean Streamlit interface with adjustable result count

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas & NumPy | Data handling |
| Scikit-learn | TF-IDF & cosine similarity |
| Streamlit | Web app interface |
| Matplotlib & Seaborn | Visualizations |

---

## 📁 Project Structure
---

## ⚙️ How to Run Locally

### 1. Clone the repository
git clone https://github.com/kd176/netflix-recommendation-system.git
cd netflix-recommendation-system

### 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate

### 3. Install dependencies
pip install -r requirements.txt

### 4. Download the dataset
Go to https://grouplens.org/datasets/movielens/100k and download ml-100k.zip. Extract it into the data/ml-100k/ folder.

### 5. Convert the dataset
python convert_data.py

### 6. Run the app
streamlit run app.py

---

## 🧠 How It Works

**Content-Based Filtering**
- Converts movie genres into TF-IDF vectors
- Computes cosine similarity between all movies
- Returns the most similar movies to your selection

**Collaborative Filtering**
- Builds a user-movie rating matrix
- Finds users with similar taste using cosine similarity
- Recommends movies those similar users rated highly but you haven't seen

---

## 📊 Dataset

MovieLens 100K by GroupLens Research
- 100,000 ratings
- 943 users  
- 1,682 movies

---

## 🙋‍♀️ Author

Made by **kd176**
GitHub: https://github.com/kd176

---

## 📄 License

This project is open source and available under the MIT License.
