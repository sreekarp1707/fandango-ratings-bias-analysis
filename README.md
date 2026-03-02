# 🎬 Fandango Movie Ratings Bias Analysis

## 📖 Project Overview

This project analyzes whether **Fandango's movie ratings in 2015 were biased** compared to other rating platforms such as:

- Rotten Tomatoes
- Metacritic
- IMDb

The analysis is based on the FiveThirtyEight article:

"Be Suspicious Of Online Movie Ratings, Especially Fandango’s"

The goal is to determine whether Fandango displayed artificially inflated ratings to encourage ticket sales.

---

## 🎯 Objective

To investigate:

- Whether Fandango ratings were systematically higher
- Differences between Fandango stars and actual ratings
- Correlation between Fandango and other movie rating platforms
- Distribution differences using visualizations

---

## 📂 Dataset Information

The data comes from FiveThirtyEight's public dataset.

Two CSV files were used:

### 1️⃣ all_sites_scores.csv
Contains:
- Rotten Tomatoes score
- Rotten Tomatoes User score
- Metacritic score
- Metacritic user score
- IMDb score
- Fandango ratings

### 2️⃣ fandango_scrape.csv
Contains:
- Fandango displayed stars
- Fandango rating values
- Vote counts

Data was originally scraped on August 24, 2015.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Analysis Performed

✔ Correlation between rating columns  
✔ Extracting movie year  
✔ Filtering movies with zero votes  
✔ Comparing movies with greater than zero votes  
✔ KDE plot of Rating vs Stars  
✔ Scatter plot between RT Critic and RT User  
✔ Comparison between:

- Fandango
- Rotten Tomatoes
- Metacritic
- IMDb

---

## 📈 Key Investigations

- Are Fandango stars inflated?
- Does Fandango round ratings up?
- Is there visible bias when compared to other platforms?
- Do distributions show systematic inflation?

---

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn
