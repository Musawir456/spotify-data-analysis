# 🎵 Spotify Tracks Dataset — Full EDA (Basic to Advanced)

A complete Exploratory Data Analysis of the Spotify Tracks Dataset covering **114,000 tracks** across multiple genres, with deep insights into audio features, popularity patterns, and genre-level characteristics — including ML-ready data preparation.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `spotify-tracks-dataset.csv` | Main dataset with 114,000 Spotify tracks |
| `spotify-data-analysis.ipynb` | Jupyter Notebook — Full EDA from Basic to Advanced |

---

## 📊 Dataset Overview

| Property | Value |
|----------|-------|
| **Total Tracks** | 114,000 |
| **Total Features** | 22 columns |
| **Missing Values** | 3 rows (artists, album_name, track_name) |
| **Duplicates** | None |

### 🗂️ Features

| Column | Type | Description |
|--------|------|-------------|
| `track_id` | string | Unique Spotify track identifier |
| `artists` | string | Artist name(s) — multiple separated by `;` |
| `album_name` | string | Album the track belongs to |
| `track_name` | string | Name of the track |
| `popularity` | int (0–100) | Spotify popularity score |
| `duration_ms` | int | Track duration in milliseconds |
| `explicit` | bool | Whether the track has explicit content |
| `danceability` | float (0–1) | How suitable the track is for dancing |
| `energy` | float (0–1) | Perceptual measure of intensity and activity |
| `key` | int (0–11) | Musical key of the track |
| `loudness` | float (dB) | Overall loudness in decibels |
| `mode` | int (0 or 1) | Minor (0) or Major (1) scale |
| `speechiness` | float (0–1) | Presence of spoken words |
| `acousticness` | float (0–1) | Confidence that the track is acoustic |
| `instrumentalness` | float (0–1) | Likelihood that the track has no vocals |
| `liveness` | float (0–1) | Presence of a live audience |
| `valence` | float (0–1) | Musical positiveness / mood |
| `tempo` | float (BPM) | Beats per minute |
| `time_signature` | int | Estimated time signature |
| `track_genre` | string | Genre of the track |

---

## 📓 Notebook Analysis Sections

The notebook follows a structured EDA pipeline from basic to advanced:

| # | Section |
|---|---------|
| 1 | Load Dataset |
| 2 | Dataset Shape |
| 3 | Dataset Information |
| 4 | Missing Values Analysis |
| 5 | Duplicate Records |
| 6 | Statistical Summary |
| 7 | Univariate Analysis — distribution of individual features |
| 8 | Bivariate Analysis — feature vs popularity, feature vs genre |
| 9 | Multivariate Analysis — correlation heatmap |
| 10 | Outlier Detection |
| 11 | Feature Engineering |
| 12 | Audio Feature Profiles by Genre |
| 13 | Popularity by Genre (Top 10 Genres) |
| 14 | Advanced Statistical Insights |
| 15 | ML-Ready Dataset Preparation |

---

## 🎧 Genres Covered

The dataset includes a wide variety of music genres, including but not limited to:

`acoustic` · `afrobeat` · `alt-rock` · `alternative` · `ambient` · `blues` · `classical` · `country` · `dance` · `edm` · `hip-hop` · `jazz` · `latin` · `pop` · `r&b` · `rock` · `soul` · and many more

---

## 🔍 Key Insights from EDA

- **Average Popularity Score:** ~33 out of 100
- **Average Track Duration:** ~228 seconds (~3.8 minutes)
- **Audio features** like `danceability`, `energy`, and `valence` vary significantly across genres
- **Ambient** tracks have the highest `instrumentalness` and `acousticness`
- **Afrobeat** tracks score highest on `valence` (happy/positive mood)
- Dataset is clean with no duplicate records and only 3 missing rows

---

## 🤖 ML Applications (Ready to Build)

After EDA, the notebook prepares features for the following ML tasks:

- 🏷️ **Genre Classification** — predict genre from audio features
- ⭐ **Popularity Prediction** — regression on audio features → popularity score
- 🔵 **Clustering** — group similar tracks by audio profile
- 🎵 **Recommendation Systems** — suggest similar tracks

---

## 🚀 Getting Started

```bash
git clone https://github.com/Musawir456/<your-repo-name>.git
cd <your-repo-name>
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Run the notebook:

```bash
jupyter notebook spotify-data-analysis.ipynb
```

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## 👤 Author

**Musawir456**  
GitHub: [@Musawir456](https://github.com/Musawir456)

---

