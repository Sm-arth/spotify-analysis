# Spotify Tracks Data Analysis

## Overview

This project explores a Spotify tracks dataset using Python and Pandas.
The main goal of the analysis was to understand how different audio features such as danceability, energy, loudness, and explicit content relate to song popularity.

The project also focuses on practicing real-world data analysis tasks such as:

- data cleaning
- grouping and aggregation
- correlation analysis
- visualization
- extracting insights from data

---

## Tools Used:

1. Python
2. Pandas
3. Matplotlib
4. Jupyter Notebook

---

## Dataset

Dataset used: [Spotify Tracks Dataset](https://www.kaggle.com/datasets/yashdev01/spotify-tracks-dataset)

The dataset contains information about Spotify songs, including:

- artist names
- track genres
- popularity scores
- danceability
- energy
- loudness
- explicit content
- tempo
- instrumentalness
- and other audio-related features

Some unnecessary columns such as `Unnamed: 0` and `Unnamed: 0.1` were removed during the cleaning process.

---

## Data Analysis

### Libraries Used

```python
import pandas as pd
import matplotlib.pyplot as plt
```

### Loading the Dataset

```python
df = pd.read_csv("spotify-tracks-dataset.csv")
df.head()
df = df.drop(columns=["Unnamed: 0", "Unnamed: 0.1"])# Data cleaning
```

### Most Popular Artists

```python
df.groupby("artists")["popularity"].mean().sort_values(ascending=False)
```

This analysis was used to identify artists with the highest average popularity scores.

### Number of songs by each artist

```python
df["artists"].value_counts()
```

This analysis shows the number of songs by each artist in the dataset.

### Explicit vs non-explicit popularity

```python
df.groupby("explicit")["popularity"].mean().sort_values(ascending=False)
```

This helped compare the average popularity of explicit and non-explicit songs.

### Adding a hit score to evaluate the songs

```python
df["hit_score"] = 0.4*df["popularity"] + 0.3*df["danceability"] + 0.2*df["energy"] + 0.1*df["valence"]
df.sort_values("hit_score",ascending = False)[["track_name","artists","hit_score"]]
```

A custom hit score was created using popularity, danceability, energy, and valence to estimate how likely a song is to perform well.

### Correlation with Popularity

```python
numeric_df = df.select_dtypes(include=["number"])
numeric_df.corr()["popularity"].sort_values(ascending = False)
```

This analysis was used to examine how audio features relate to popularity.

---

## Visualizations

### Popularity Distribution

![Popularity Distribution](popularity_distribution.png)

---

### Explicit vs Non-Explicit Popularity

![Explicit Popularity](explicit_popularity.png)

---

### Danceability vs Popularity

![Danceability vs Popularity](danceability_popularity.png)

---

### Popularity vs Genre

![Popularity vs Genre](popularity_by_genre.png)

---

## Key Findings

- Explicit songs tend to have slightly higher average popularity.
- Danceability and loudness show weak positive relationships with popularity.
- Instrumental tracks are generally less popular.
- Popularity appears to depend on multiple factors rather than a single audio feature.
- The dataset was balanced across genres, so genre frequency analysis was not very meaningful.

---

## How to Run

1. Clone the repository

```bash
git clone <your-repository-link>
```

2. Install required libraries

```bash
pip install pandas matplotlib
```

3. Open the Jupyter notebook

```bash
jupyter notebook
```

4. Run all cells in `SpotifyAnalysis.ipynb`

---

## Files Included

- `SpotifyAnalysis.ipynb` → main analysis notebook
- `README.md` → project documentation
- `spotify-tracks-dataset.csv` → dataset used

## Conclusion

This project helped develop practical data analysis skills using real-world Spotify data. The analysis involved data cleaning, grouping, visualization, and extracting insights from audio-related features and popularity metrics.
