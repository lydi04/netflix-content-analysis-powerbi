# Netflix Content Analysis (Power BI)

An interactive Power BI dashboard analysing Netflix movies and TV shows.

![Dashboard](dashboard.png)

## Dataset
- Netflix Movies and TV Shows by Shivam Bansal (Kaggle), about 8,800 titles
- Link: https://www.kaggle.com/datasets/shivamb/netflix-shows
- Columns: type, title, director, cast, country, date added, release year, rating, duration, genre

## Data cleaning (Power Query)
- Replaced blank director, cast, country and rating values with "Unknown"
- Converted date_added to a date and created Year Added
- Created Primary Country and Primary Genre (the first value listed)
- Split duration into value and unit
- Removed 1 malformed row (shifted columns in the source file)

## DAX measures
Total Titles, Movies, TV Shows, Movies %, Countries, Titles (Known Country), Avg Movie Duration, Avg TV Seasons

## Dashboard
- KPI cards: total titles, movies, TV shows, countries, movies %
- Movies vs TV shows donut
- Top 10 countries and top 10 genres
- Titles added per year
- Titles by rating
- Slicers: type, release year, rating

## Key insights
- About 70% of titles are movies (6.1K of 8.8K)
- The United States has the most titles (about 3.2K), followed by India (about 1.0K) and the United Kingdom (about 0.6K), based on the first listed country
- Dramas is the most common first listed genre, followed by Comedies
- Titles added per year peaked around 2019; 2021 data runs only to September
- TV-MA is the most common rating, followed by TV-14

## Tools
Power BI Desktop, Power Query, DAX
