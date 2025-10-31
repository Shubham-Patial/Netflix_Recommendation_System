# 🎬 Netflix Data Analysis (EDA & Insights)

## 📌 Overview
This project explores the Netflix dataset available on Kaggle to uncover insights about the platform’s catalog — including trends across content types, release years, countries, ratings, and genres.  
The analysis focuses on cleaning, exploring, and visualizing key patterns before extending into a recommendation system in the next phase.

---

## 🧩 Dataset Information
**Source:** [Netflix Movies and TV Shows Dataset on Kaggle](https://www.kaggle.com/shivamb/netflix-shows)  
**Columns used:**
- `show_id`: Unique identifier for each title  
- `type`: Movie or TV Show  
- `title`: Name of the title  
- `director`: Director(s) of the title  
- `cast`: Cast members  
- `country`: Country of production  
- `date_added`: Date the title was added to Netflix  
- `release_year`: Year of release  
- `rating`: Content rating (e.g., TV-MA, PG)  
- `duration`: Length (minutes or seasons)  
- `listed_in`: Genre or category  
- `description`: Brief summary of the content  

---

## ⚙️ Project Structure
```
netflix_analysis/
│
├── data/
│   └── netflix_titles.csv
│
├── notebooks/
│   └── 01_data_processing_cleaning_exploration.ipynb   ← all cleaning, analysis, and visualizations done here
│
└── README.md
```

---

## 🧼 Phase 1: Data Cleaning
- Handled missing values (`date_added`, `country`, etc.)
- Processed `duration` to extract numerical values (minutes or seasons)
- Parsed `date_added` to proper datetime format
- Split and exploded multi-value columns like `listed_in` (genres) and `country`
- Standardized column names and ensured consistent data types

---

## 📊 Phase 2: Exploratory Data Analysis (EDA)
### 1. Movies vs TV Shows
- Compared counts of Movies and TV Shows.
- Found that Movies dominate Netflix’s catalog.

### 2. Top Genres / Categories
- Exploded `listed_in` to find most frequent genres.
- Observed that **International Movies**, **Dramas**, and **Comedies** are most common.

### 3. Releases Over Time
- Analyzed growth trends by `release_year`.
- Netflix’s content production increased sharply after **2015**.

### 4. Top Producing Countries
- Split multiple countries and identified top contributors.
- **United States**, **India**, and **United Kingdom** lead the list.

### 5. Most Common Ratings
- Visualized maturity distribution of titles.
- **TV-MA** and **TV-14** ratings dominate, indicating more mature content.

---

## 🧠 Insights Summary
> The dataset contains approximately **6,000+ titles**, with Movies making up the majority.  
> The most frequent categories include **International Movies**, **Dramas**, and **Comedies**, while the **US**, **India**, and **UK** are top producers.  
> Netflix’s content library shows strong growth from **2015 onward**, and the dominance of **TV-MA** ratings suggests an emphasis on mature audiences.  
> The dataset is now clean and ready for deeper analysis.

---

## 🚀 Next Steps (Future Work) 
- **Phase 3:** Build a **Content-Based Recommendation System** using TF-IDF and cosine similarity.  
- Optional deployment using **Streamlit** for interactive exploration .

---

## 🧰 Tech Stack
- **Language:** Python 🐍  
- **Libraries:** pandas, numpy, matplotlib, seaborn, sklearn (in future)
- **Tools:** Jupyter Notebook, Git, GitHub  

---

## 💡 Author
**Shubham Patial**  
📧 [https://www.linkedin.com/in/shubham-patial-b9023335a?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app]  
💬 Open to feedback and collaboration!
