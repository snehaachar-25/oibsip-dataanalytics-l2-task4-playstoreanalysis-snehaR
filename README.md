# oibsip-dataanalytics-l2-task4-playstoreanalysis-snehaR
OIBSIP Data Analytics L2 Task 4: Google Play Store app market analysis with data cleaning, EDA, pricing insights, VADER sentiment analysis and Plotly visualisation in Python.
# Google Play Store App Market Analysis

**OIBSIP Data Analytics Internship | Level 2, Task 4**

## Objective
Analyse the Google Play Store app market: clean real-world data, explore categories, ratings, size and pricing, and study the sentiment of user reviews.

## Dataset
[Google Play Store Apps (Kaggle, Lavanya Gupta)](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

- `googleplaystore.csv`: app details
- `googleplaystore_user_reviews.csv`: user reviews

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, VADER Sentiment, Google Colab

## Steps
1. Data cleaning: fixed data types, removed a malformed row and duplicate apps
2. Category and ratings analysis
3. App size vs. installs
4. Free vs. paid apps, pricing and estimated revenue
5. Review sentiment analysis with VADER, overall and by category
6. Interactive Plotly chart

## Key Results
| Area | Finding |
|---|---|
| Most crowded categories | Family, Game, Tools |
| Size vs. installs | Weak to moderate link (Spearman 0.31) |
| Paid apps | About 8% of apps, median price $2.99 |
| Review sentiment | 68% positive, 20% negative, 12% neutral |

## Insights for Developers
1. Check demand as well as competition before choosing a category.
2. Launch free: median installs are 100,000 for free apps and 1,000 for paid apps.
3. Health & Fitness and Education have the most satisfied users.

## How to Run
1. Open the `.ipynb` notebook in Google Colab.
2. Upload both CSV files.
3. Select **Runtime → Run all**.

## Limitations
The data is historical, install counts are bucketed, revenue is only a rough estimate (price × installs), and correlations do not show causes.

## Author
Sneha R
