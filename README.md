# The Production Trap: Hollywood’s Sci-Fi Paradox (1995–2025)

This project conducts a 30-year study of the Sci-Fi film market to determine if increased production volume has led to a measurable dilution in cinematic quality.

## Key Findings
* **The Dilution Effect:** While Sci-Fi production volume surged post-2010, average quality scores peaked and then declined, confirming a "Production Trap."
* **The Polarization Gap:** Sci-Fi exhibits a unique "critic-proof" nature, though post-2019 data shows a sharp downward trend where audience ratings have fallen below the industry baseline.
* **The Reality Gap:** Analysis suggests modern Sci-Fi faces a "demand-side" crisis; real-world advancements in AI have raised the bar for what audiences consider "thought-provoking," rendering classic tropes obsolete.

## Data Pipeline & Methodology
The analysis utilizes a multi-stage pipeline integrated with Google Colab and Google Drive:

1.  **Ingestion:** Merges **IMDb Core Data** (SQLite) with **OMDb API** metadata using a multithreaded harvesting engine.
2.  **Feature Engineering:** Normalizes IMDb (1-10) and Rotten Tomatoes (0-100) scores and calculates an `attention_index` using logarithmic transformations.
3.  **Weighted Analysis:** Employs **Square Root Weighting** ($\sqrt{Votes}$) for yearly averages. This "Middle Ground" approach prevents blockbusters from "bullying" the trend line while ensuring niche indie films don't disproportionately skew results.

## Visual Insights
The analysis produces four primary visualizations to track the genre's health:

1.  **Sci-Fi Evolution (`scifi_evolution.png`):** Dual-axis chart tracking the explosion of production volume against weighted IMDb ratings.
2.  **Rating Trends (`rating_trend.png`):** A side-by-side comparison of "All Movies" vs "Sci-Fi" showing the divergence between the Tomatometer and Audience scores.
3.  **Quality Density (`high_rated_percentage.png`):** 5-year binned bar chart showing the percentage of films achieving "High-Rated" status (IMDb >= 7.5).
4.  **Genre Gallery (`gallery.png`):** A 4-quadrant representative map (Hits, Critic Favorites, Cult Classics, Underperformers) featuring the most popular films in each category.

## Tech Stack
* **Python:** Pandas, NumPy, Matplotlib, Seaborn
* **Data:** SQLite (IMDb), REST API (OMDb)
* **Environment:** Google Colab / Google Drive
