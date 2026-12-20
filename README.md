# DSA 4060 – Week 2: Recommendation Data and Popularity Baselines

## Task
Clean and explore a movie-ratings interaction dataset, measure its sparsity, and build a simple popularity-based recommender that suggests the top 10 movies.

## Repository contents
```
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/DSA_4060_Week2_Movie_Ratings.csv   # original dataset (untouched)
│   └── processed/ratings_clean.csv            # cleaned data (430 ratings)
├── notebooks/Week2_Popularity_Recommender.ipynb
└── outputs/top_10_recommendations.csv         # top 10 recommended movies
```

## Method
1. **Load and inspect** – 509 rows × 5 columns. Missing values: 2 `user_id`, 1 `movie_id` (and 1 `movie_title`); 3 exact duplicate rows.
2. **Clean** – 509 → 500 rows:
   - removed 3 exact duplicates
   - removed 3 records with a missing user or movie ID
   - removed 3 ratings outside the 1–5 scale (`0`, `6`, `-1`)
3. **Repeat ratings** – 70 rows were a user re-rating a movie they had already rated (different timestamps). A user–item matrix holds one rating per cell, and counting one user several times would inflate popularity, so I kept each user's **most recent** rating per movie. This leaves **430** ratings. This is a modelling choice; a different rule (e.g. averaging a user's repeats) could change the results slightly.
4. **Explore, matrix and sparsity** – a 50 × 24 user–item matrix (users as rows, movies as columns, ratings as cells).
5. **Popularity recommender** – average rating and number of ratings per movie; keep movies with at least 10 ratings; rank by average rating (ties broken by more ratings) and take the top 10.

## Key findings
| Measure | Value |
|---|---|
| Total ratings (clean, one per user–movie) | 430 |
| Unique users | 50 |
| Unique movies | 24 |
| Most active user | U006 and U016 (tied, 12 ratings each) |
| Most-rated movie | Nairobi Nights, Savannah Run and City of Tomorrow (tied, 27 ratings each) |
| Average rating | 3.48 |
| Sparsity | 1 − 430 / (50 × 24) = **0.6417 (64.17%)** |

**Sparsity meaning:** about 64% of all possible user–movie pairs have no rating, so most users have seen only a fraction of the catalogue. That makes methods relying on overlap between users harder, while popularity baselines still work.

### Top 10 recommendations
| Rank | Movie | Avg rating | # ratings |
|---|---|---|---|
| 1 | Market Day | 4.500 | 14 |
| 2 | Midnight in Mombasa | 4.353 | 17 |
| 3 | Code Breakers | 4.214 | 14 |
| 4 | Hidden Lake | 4.143 | 14 |
| 5 | Home Again | 4.133 | 15 |
| 6 | Future Africa | 4.071 | 14 |
| 7 | Mountain Echoes | 4.000 | 26 |
| 8 | City of Tomorrow | 3.926 | 27 |
| 9 | Coastal Dreams | 3.773 | 22 |
| 10 | The Final Goal | 3.750 | 16 |

All 24 movies have at least 10 ratings, so the minimum-ratings filter did not remove any movie in this dataset.

## Interpretation
- **Why they rank highest:** these movies received mostly 4s and 5s. *Market Day* and *Midnight in Mombasa* lead on average rating; *Mountain Echoes* and *City of Tomorrow* are lower on average but backed by the most ratings.
- **Advantage:** simple, fast, explainable, and needs no user history, so it handles new users (cold start) and sparse data well.
- **Limitations:**
  1. Not personalised – every user gets the same list.
  2. Popularity bias and noisy averages – well-rated, well-exposed movies keep winning, niche or new items rarely surface, and averages from 10–17 ratings are unreliable.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Week2_Popularity_Recommender.ipynb
```
Run all cells from the `notebooks/` folder (paths are relative). Running regenerates `data/processed/ratings_clean.csv` and `outputs/top_10_recommendations.csv`.

## Note
The brief refers to `ratings.csv`; the file actually supplied is `DSA_4060_Week2_Movie_Ratings.csv`, which also includes a `movie_title` column.
