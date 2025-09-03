# Fandango Movie Ratings Bias Analysis 🎬
## 📌 Overview

If you’re planning to watch a movie, how much can you trust online ratings — especially if the platform selling tickets also provides those ratings?

This project investigates whether Fandango’s movie ratings in 2015 were biased, based on the famous FiveThirtyEight article:

Be Suspicious Of Online Movie Ratings, Especially Fandango’s

Using data provided by FiveThirtyEight, we analyze whether Fandango displayed inflated scores compared to actual user ratings, potentially encouraging more ticket sales.

## 🎯 Goal

Explore Fandango’s displayed stars vs. true user ratings.

Compare Fandango scores with other platforms (Rotten Tomatoes, IMDb, Metacritic).

Visualize discrepancies and determine if a systematic bias exists.

## 📂 Dataset

The datasets are from FiveThirtyEight’s Data Repository
:

    1. fandango_scrape.csv - Movies scraped from Fandango in 2015.

    Columns:

    - FILM – Movie title

    - STARS – Stars displayed on Fandango

    - RATING – Actual average rating value

    - VOTES – Number of votes


    2. all_sites_scores.csv - Contains ratings from multiple platforms.

    Columns include:

    - RottenTomatoes

    - RottenTomatoes_User

    - Metacritic

    - Metacritic_User

    - IMDB

    - vote counts.

## 🛠️ Tech Stack

- Python (NumPy, Pandas)

- Visualization: Matplotlib, Seaborn

- Jupyter Notebook for analysis

## 📊 Key Steps in Analysis

- Data Cleaning & Exploration

- Load datasets, inspect structure, handle missing values.

- Fandango Ratings vs. Displayed Stars

- Compare displayed stars (STARS) with actual ratings (RATING).

- Cross-Platform Comparison

- Evaluate how Fandango’s ratings differ from IMDb, Metacritic, Rotten Tomatoes.

    ### Visualization

- Histograms, bar plots, KDE distributions for comparing rating distributions.

- Bias Detection - Test if Fandango systematically inflates ratings compared to others.

## 📈 Results & Insights

- Fandango’s displayed ratings were consistently higher than the actual average ratings.

- Compared to other platforms, Fandango inflated scores by ~0.3–0.5 points on average.

- This suggests potential bias towards higher ratings, aligning with FiveThirtyEight’s findings.