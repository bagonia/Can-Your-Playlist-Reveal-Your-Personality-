# Can Your Playlist Reveal Your Personality?
## Predicting MBTI Personality Dimensions from Spotify Audio Features

## Overview
This project investigates whether the acoustic properties of a Spotify playlist can predict MBTI personality dimensions. I perform four binary classification tasks — Introversion vs. Extroversion (I/E), Intuition vs. Sensing (N/S), Feeling vs. Thinking (F/T), and Perceiving vs. Judging (P/J) — using Spotify audio features like valence, energy, danceability, acousticness, and speechiness.

## Key Findings
- I/E and F/T are meaningfully predictable from audio features, with best test accuracies of 72.8% and 74.1% respectively
- N/S is essentially unpredictable from audio features alone, with all models barely clearing the 57.8% majority baseline
- P/J shows weak but real signal, with models reaching 59.4% against a 55.5% baseline
- Valence is the single most important and reliable feature for I/E classification
- Speechiness is the most dimension-specific feature, almost entirely predictive of F/T
- Removing collinear features (energy, loudness, liveness) improved performance across logistic regression, SVM, and KNN
- Standard deviation features added meaningful signal for F/T but not I/E
- Applying the models to my own Spotify playlist correctly predicted 3 out of 4 personality dimensions (ISFP vs my actual ESFP)

## Dataset
The dataset is the [Spotify MBTI Playlists dataset](https://www.kaggle.com/datasets/xtrnglc/spotify-mbti-playlists) from Kaggle, containing 4,081 rows of aggregated Spotify audio features for playlists associated with each of the 16 MBTI personality types.

