# Spotify-Listening-Patterns-Analysis

## 📌 Project Overview
This project analyzes Spotify streaming history data (2019–2025) to understand user listening behavior, temporal patterns, platform usage, and skip behavior.
The objective is to apply data cleaning, exploratory data analysis (EDA), and statistical hypothesis testing to extract meaningful insights from real-world user
interaction data.

## Project work
https://colab.research.google.com/drive/1JBpWssdYb5nVnVf6Z-L5sOSvSZYMtKIC

## 🗂 Dataset
Source: Spotify streaming history export
Size: ~8,400 records after cleaning
Time Range: 2019 – 2025
Key Features:
Dts	platform, ms_played	country, ip_addr, metadata_track_name, metadata_album_artist_name, metadata_album_album_name,	spotify_track_uri, reason_to_start, reason_to_end,	shuffle,	skipped,	offline,	incognito_mode.

## 🛠 Tools & Technologies
Python
Pandas, NumPy
Matplotlib, Seaborn
Power Query (initial Excel preprocessing)
Google Colab

## 🔧 Data Preprocessing
Key questions addressed:
How can raw Spotify export files be transformed into a structured, analysis-ready dataset?
Which key identifier fields (track, artist, album, URI) contain missing values, and how should they be handled?
Are there duplicate or invalid listening records that could bias analysis results?
How should zero-duration plays (ms_played = 0) be treated to ensure data quality?
How can platform names be standardized for consistent comparison?
How should timestamps be converted to a common timezone (IST) for temporal analysis?
What time-based features (hour, day, month, year) are necessary to analyze listening patterns?

## 📊 Exploratory Data Analysis (EDA)
Key questions addressed:
- Which artists, tracks, and albums are listened to most frequently?
- How does listening activity vary by hour of the day, month, and year?
- What is the distribution of platform usage (Android vs Windows)?
- How does listening duration vary across sessions and platforms?
- What patterns exist in skip behavior, and how frequently do users skip content?

## 📈 Statistical Analysis
Key questions addressed:
Is there a statistically significant association between shuffle mode and skip behavior?
Does platform type influence the likelihood of skipping tracks?
Is there a significant difference in listening duration when shuffle mode is ON versus OFF?

## To answer these questions:
- Chi-square tests were used to evaluate associations between categorical variables
- Mann–Whitney U tests were applied to compare listening durations across playback modes
- These tests ensured that observed behavioral patterns were supported by statistical evidence, not just visual trends.

## Insights
- Most listening happens around 10 AM, 7 PM, and 10 PM (IST). This shows that the user usually listens during commute times and before sleeping.
- Listening activity changed a lot over the years. It was highest in 2021, went down in 2023–2024, and started increasing again in 2025.
- Around 80% of music is listened to on Android, showing that the user mainly uses a phone.
- Statistical tests confirmed that shuffle mode really affects behavior:
Skip rates are significantly higher when shuffle is ON.
Listening duration is also significantly different when shuffle is ON vs OFF. 👉 This means the difference is supported by data and not random.
Statistical testing also showed that platform does NOT significantly affect skipping. 👉 Whether listening on Android or Windows, the user’s skipping behavior stays similar.
Certain artists and albums appear repeatedly, showing strong loyalty to melody-focused and regional music styles.

## Recommendation
Prefer playlists or albums instead of shuffle, since shuffle leads to more skipping and shorter listening sessions.
Create time-based playlists:
Morning → energetic or positive songs
Evening → familiar favorites
Night → slow, relaxing tracks
Revisit music from 2021, because that year had the highest engagement and likely includes many favorites.
Download favorite playlists on the phone for offline listening, since most music is played on Android.
Instead of random discovery, explore new songs through:
the same composers
similar artists
collaborators of favorite singers
This fits the user’s taste and should reduce skipping.
