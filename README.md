# Popular vs. Well-Liked: Anime Genres on MyAnimeList

**Are the most popular anime genres also the best-rated, and which genres are niche but loved?**

## Key findings
- **Popular ≠ loved:** Only Drama is in both the top 10 genres by members and the top 10 by rating.
  Comedy has the most members (100M+) but ranks #32 of 42 for rating.
- **No relationship:** The rank correlation between a genre's audience size and its rating is 0.05.
- **Niche but loved:** 12 genres have below-median audiences but above-median ratings, led by
  Thriller (8.38, the highest of any genre), Police, Josei, and Samurai.
- **Robust result:** 11 of the 12 hold when using the site's own rating instead of user ratings.

![Genre popularity vs. rating](figures/popularity_vs_rating_quadrants.png)

📄 **Full report:** [`analysis.html`](analysis.html) (download and open in a browser)

## Research questions
1. Which genres have the largest audiences, and which have the highest ratings?
2. Do popularity and rating move together across genres?
3. Which genres are niche but loved (small audience, high rating)?
4. Do the results hold when using the site's rating instead of user ratings?

## Data
[Anime Recommendations Database](https://www.kaggle.com/datasets/CooperUnion/anime-recommendations-database)
(Kaggle, CooperUnion), with data from MyAnimeList.net: about 12,000 anime titles and 7.8 million user ratings.

The raw files are **not** in this repo because `rating.csv` (~107 MB) is over GitHub's
100 MB file limit. To reproduce, download the dataset from the link above and put
`anime.csv` and `rating.csv` in `data/raw/`.

## Wrangling steps
- Decoded HTML codes in titles (e.g. `Gintama&#039;` → `Gintama'`)
- Converted "Unknown" episodes to missing values and made the column numeric
- Dropped 62 titles with no genre; labeled missing types as "Unknown"
- Split the multi-genre column and exploded it to one row per anime–genre (12,232 → 36,285 rows)
- Treated 1.48M ratings of -1 as "watched, not rated" instead of a score
- Removed duplicate and orphan ratings; merged user stats with the anime data
- Built genre-level popularity and rating measures, including a members-weighted site rating

## Tools
Python (pandas, NumPy, Matplotlib), Quarto, VS Code, Git/GitHub

## How to run
1. Download the data (see Data above) into `data/raw/`
2. Install packages: `pip install -r requirements.txt`
3. Render the report: `quarto render analysis.qmd`

## Files
| File | Description |
|---|---|
| `analysis.qmd` | Full analysis code and write-up |
| `analysis.html` | Rendered report |
| `data/processed/genre_summary.csv` | Genre-level summary table |
| `data/processed/anime_clean.csv` | Cleaned anime data |
| `figures/` | Charts used in the report |

## Author
Stacy Alcide, MS in Business Analytics, University of Notre Dame