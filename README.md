# 🎬 Netflix Data Cleaning and EDA

Cleaning and exploring the Netflix Movies and TV Shows dataset (8,807 titles) with Python, pandas, matplotlib and seaborn.

## 🎯 Objective
Turn the raw Netflix titles file into a clean, analysis-ready dataset, then find out what the catalogue looks like: movies vs TV shows, growth over time, top countries, genres and ratings, and how long titles run.

## 📂 Dataset
- Source: [Netflix Movies and TV Shows on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Raw file: 8,807 rows and 12 columns
- Cleaned file: 8,807 rows and 17 columns (`Data/Cleaned/netflix_titles_cleaned.csv`)
- The raw CSV is not stored in this repo. Download it from the link above and place it in `Data/Raw/`.

## 🧹 Data Cleaning Summary
| # | Issue | Rows | Action |
|---|---|---|---|
| 1 | Duplicates (row, show_id, title) | 0 | No action needed |
| 2 | director, cast, country missing | 2634 / 825 / 831 | Filled with "Unknown" |
| 3 | duration stored in rating column | 3 | Moved to duration, rating set to missing |
| 4 | rating missing | 7 | Filled with "Unknown" |
| 5 | date_added stored as text | 8807 | Converted to datetime |
| 6 | date_added missing | 10 | Kept as NaT (no fake dates) |
| 7 | duration mixed ("90 min", "2 Seasons") | 8807 | Split into duration_value and duration_unit |
| 8 | New columns | 8807 | year_added, month_added, month_num |

## 📊 Key Insights

### Movies vs TV Shows
About 70% of the catalogue is movies and 30% is TV shows.

![Movies vs TV Shows](Images/01_movies_vs_tv.png)

### Growth over time
Additions grew sharply from 2016 and peaked in 2019 (about 2,016 titles), then dipped in 2020. 2021 is a partial year because the data ends in September.

![Titles per year](Images/03_titles_per_year.png)

### Month and year pattern
![Month and year heatmap](Images/02_month_year_heatmap.png)

### Top countries
The United States leads, followed by India and the United Kingdom.

![Top countries](Images/04_top_countries.png)

### Top genres
International Movies, Dramas and Comedies are the biggest tags.

![Top genres](Images/05_top_genres.png)

### Content ratings
TV-MA and TV-14 are the most common ratings.

![Top ratings](Images/06_top_ratings.png)

### Movie length
The median movie runs 98 minutes, and half of all movies run between 87 and 114 minutes.

![Movie length](Images/07_movie_duration.png)

### TV show seasons
67% of TV shows (1,793 of 2,676) have only one season, and about 83% have two seasons or fewer.

![TV seasons](Images/08_tv_seasons.png)

### Content freshness
54.9% of titles were added to Netflix within one year of their release. The median gap is 1 year.

## ⚠️ Limitations
- Country and genre counts are per tag, not per title, because one title can have several countries or genres.
- The dataset ends in September 2021, so 2021 is a partial year.
- "International Movies" and "International TV Shows" are category tags, not real genres.
- 10 titles have no `date_added`. They were kept as missing values.

## 🛠️ Tools Used
Python, pandas, matplotlib, seaborn, Jupyter Notebook, Git and GitHub.

## 📁 Project Structure
```
Netflix-Data-Cleaning/
├── Data/Cleaned/netflix_titles_cleaned.csv
├── Images/              (8 charts)
├── Notebooks/
│   ├── Netflix Cleaning.ipynb
│   └── Netflix EDA.ipynb
└── README.md
```

## 👤 Author
Jeeban Jyoti Das
[GitHub](https://github.com/Jeeban8260) | [LinkedIn](https://linkedin.com/in/jeebanjyotidas8260)