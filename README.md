# 🎬 Netflix Movies & TV Shows — EDA & NLP Analysis

This project explores the **Netflix Movies & TV Shows dataset** using **Exploratory Data Analysis (EDA)** and **Natural Language Processing (NLP)** techniques.

The goal of this project is to analyze Netflix content trends, explore metadata such as genres, countries, and release years, and perform text analysis on movie descriptions.

---

# 📊 Dataset

Dataset used in this project:

**Netflix Movies and TV Shows Dataset**

Features include:

* show_id
* type (Movie / TV Show)
* title
* director
* cast
* country
* date_added
* release_year
* rating
* duration
* listed_in (genres)
* description

---

# 🔧 Data Cleaning

The following preprocessing steps were applied:

* Handling missing values
* Cleaning text fields
* Converting `date_added` to datetime
* Extracting **year_added** and **month_added**
* Splitting multi-category fields such as **genres and cast**

---

# 📈 Exploratory Data Analysis (EDA)

The analysis explores several key questions:

* Movies vs TV Shows distribution
* Content growth on Netflix over time
* Top countries producing Netflix content
* Most common genres
* Most frequent actors appearing in Netflix titles

Visualizations were created using:

* **Matplotlib**
* **Seaborn**
* **Plotly**

---

# 🧠 NLP Analysis

Using the **description** column, NLP techniques were applied to analyze text patterns:

* Word frequency analysis
* Most common keywords in Netflix descriptions
* Tokenization and text preprocessing
* Word cloud visualization

Libraries used:

* Scikit-learn
* NLTK
* WordCloud

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* NLTK

---

# 📊 Key Insights

Some interesting insights from the analysis:

* Netflix hosts significantly more **movies than TV shows**
* The number of titles added increased rapidly after **2016**
* The **United States** produces the most content
* **Drama and International Movies** are among the most common genres

---

# 🚀 Future Improvements

Possible extensions for this project:

* Build a **Netflix recommendation system**
* Apply **topic modeling (LDA)** on descriptions
* Perform **sentiment analysis**
* Create an **interactive dashboard (Streamlit / Plotly)**


Kaggle Notebook:
https://www.kaggle.com/code/gizemsena/netflix-movies-tv-shows-eda-nlp
