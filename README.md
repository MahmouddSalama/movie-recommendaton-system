# 🎬 Film Recommendation System

![License](https://img.shields.io/github/license/MahmouddSalama/movie-recommendation-system)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

A comprehensive movie recommendation platform that leverages Machine Learning (K-Nearest Neighbors) to provide tailored film suggestions based on user preferences. The system features a modern Streamlit frontend, a Flask-powered API, and a secure user authentication system.

---

## 📖 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [How it Works](#-how-it-works)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## ✨ Features
- **User Authentication**: Secure Login and Registration system using SQLite.
- **Customized Recommendations**: Filter films by Year, Duration, MPA Rating (e.g., R, PG-13), and Minimum Rating.
- **KNN Recommendation Engine**: Uses a K-Nearest Neighbors model to find similar movies based on numerical and categorical features.
- **Interactive UI**: A sleek, user-friendly interface built with Streamlit.
- **Real-time API**: Decoupled Flask backend for handling recommendation requests.
- **Dynamic Posters**: Integration with OMDB API to show live movie posters and IMDb links.

---

## 🛠 Tech Stack
- **Frontend**: [Streamlit](https://streamlit.io/)
- **Backend API**: [Flask](https://flask.palletsprojects.com/)
- **Machine Learning**: [Scikit-Learn](https://scikit-learn.org/), [NumPy](https://numpy.org/), [Pandas](https://pandas.pydata.org/)
- **Persistence**: [Joblib](https://joblib.readthedocs.io/), [SQLite3](https://www.sqlite.org/)
- **Networking**: [Requests](https://requests.readthedocs.io/)
- **Data Visualization**: [Matplotlib](https://matplotlib.org/), [Seaborn](https://seaborn.pydata.org/)

---

## 📂 Project Structure
```bash
.
├── app/                        # Streamlit Frontend
│   ├── streamlit_app.py        # Main Recommendation Page
│   ├── home.py                 # Landing Page (Login/Register)
│   ├── login_register.py       # Auth Logic
│   └── database.py             # SQLite Database Management
├── deploy/                     # Backend & Deployment
│   ├── api.py                  # Flask API Entry Point
│   ├── methods.py              # ML Inference Logic
│   ├── knn.pkl                 # Trained KNN Model
│   ├── encoder.pkl             # Label Encoder for MPA Ratings
│   └── movie_data.csv          # Preprocessed Movie Dataset
├── data/                       # Raw Data Source
│   └── Data/                   # Yearly CSV files (2020-2024)
├── videos/                     # Demo & Documentation Videos
├── model.ipynb                 # Model Training & EDA Notebook
├── requirements.txt            # Project Dependencies
└── README.md                   # Project Documentation
```

---

## 🚀 Installation

### 1. Clone the repository
```bash
git clone https://github.com/MahmouddSalama/movie-recommendation-system.git
cd movie-recommendation-system
```

### 2. Set up a Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## 💻 Usage

### 1. Start the Flask API Backend
Open a terminal and run:
```bash
python deploy/api.py
```
The API will start at `http://127.0.0.1:5000`.

### 2. Launch the Streamlit Frontend
Open another terminal and run:
```bash
streamlit run app/home.py
```
Access the application at `http://localhost:8501`.

---

## 🧠 How it Works
1. **Data Collection**: The system uses IMDb movie data from 2020 to 2024.
2. **Feature Engineering**: Movies are vectorized based on release year, duration, rating, and encoded MPA ratings.
3. **Model**: A **K-Nearest Neighbors (KNN)** model is trained on these vectors. When a user enters preferences, they are converted into a vector, and the model finds the closest "neighbors" (similar movies) in the dataset.
4. **Integration**: The Streamlit app sends user inputs to the Flask API, which processes the request via `methods.py` and returns the top 5 movie matches.

---

## 🤝 Contributing
Contributions are welcome! Please follow these steps:
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.

---

## ✉️ Contact
**Mahmoud Salama** - [GitHub Profile](https://github.com/MahmouddSalama)

Project Link: [https://github.com/MahmouddSalama/movie-recommendation-system](https://github.com/MahmouddSalama/movie-recommendation-system)

---
*Note: This project was generated as part of an open-source standard optimization.*
