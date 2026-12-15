# Attack on Titan: Do New Seasons Drive Google Searches?

An R Notebook project, made for the Codecademy capstone "Exploring Google Trends Data". It looks at how worldwide Google search interest in the anime *Attack on Titan* changed between its premiere in April 2013 and its finale in November 2023, and how much of that change can be explained, and predicted, by the show's release schedule.

## Essential questions

1. Do new season releases cause spikes in Google searches for *Attack on Titan*, and how much of the month-to-month change in search interest can release timing explain?
2. Using only the years before the Final Season, can release dates predict search interest during the Final Season?

## Data

| Source | How it was collected | What it contains |
|---|---|---|
| **Google Trends** | [`gtrendsR`](https://cran.r-project.org/package=gtrendsR) | Monthly worldwide search interest (0–100 index) for "Attack on Titan", April 2013 – November 2023 (128 months) |
| **Wikipedia** | Scraped with [`rvest`](https://rvest.tidyverse.org/) from the series overview table on [*Attack on Titan (TV series)*](https://en.wikipedia.org/wiki/Attack_on_Titan_(TV_series)) | First and last air dates of each season and part (8 rows) |

Both datasets are cached as `.rds` files, so the notebook runs offline and isn't affected by Google's rate limits or later edits to the Wikipedia page.

## Methods

- **Cleaning:** reduced the trends data to `date` and `hits`. Cleaned the scraped table by renaming duplicated columns, dropping the repeated header row, removing footnote markers, and extracting ISO dates with regex.
- **Feature:** flagged each month as *airing* if it falls between the first month and the last air date of any season or part (27 airing months, 101 not airing).
- **Explanatory model:** linear regression `hits ~ airing` on all 128 months.
- **Predictive model:** time-based train/test split. The model is trained on April 2013 – November 2020 (Seasons 1–3, 92 months) and tested on December 2020 – November 2023 (the Final Season, 36 months). It is scored with RMSE against a baseline that predicts the training mean.

## Key findings

- Airing months average about **50** search interest, against about **24** for other months.
- The regression estimates airing months at **+25.9 points** (p ≈ 3.6 × 10⁻¹²). Airing alone explains about **32%** of the monthly variation (R² = 0.32).
- Trained on Seasons 1–3 only, the model beat the baseline on the Final Season (**RMSE 26.2 vs 30.1**, about 13% better). But it badly underestimated how popular the Final Season was: it predicted about 35 in months where actual interest was 93–100.
- **Conclusion:** release dates are a good guide to *when* search interest spikes, but not to *how big* the spike will be.

## Files

| File | Description |
|---|---|
| `RprojectNB.Rmd` | The R Notebook source (code and write-up) |
| `RprojectNB.nb.html` | The rendered report. Download it and open it in a browser |
| `aot_trends.rds` | Cached Google Trends data |
| `aot_release_dates.rds` | Cached, cleaned release dates |
| `Capstone Project: Exploring Google Trends Data.Rproj` | RStudio project file |

## How to run

1. Clone the repository and open the `.Rproj` file in RStudio.
2. Install the packages:
   ```r
   install.packages(c("gtrendsR", "tidyverse", "rvest", "lubridate"))
   ```
3. Open `RprojectNB.Rmd`, then choose **Run › Run All**, then **Preview** to rebuild the HTML report.

The data download and scraping lines are commented out, so the notebook uses the cached `.rds` files. To refresh the data, uncomment them and run them once. Google Trends values can change slightly between downloads.

## Further work

- Add other events that drive searches, such as manga chapter releases (the manga ended in April 2021), trailers and announcements.
- Improve the predictive model with a time trend, the season number, or the previous season's peak.
- Use `interest_by_country` to compare how different countries respond to new releases.
