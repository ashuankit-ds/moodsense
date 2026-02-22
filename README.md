# MoodSense Improved

This project builds on the original MoodSense notebook by incorporating new features for emotion prediction from music data, including activity-based temporal proxies, seasonality, and NRC emotion extraction from lyrics. The goal is to improve model performance using additional data sources.

## Features
- Activity-based temporal clustering (morning, day, evening, night)
- Seasonality features from release dates
- NRC emotion scores from lyrics
- Unified pipeline with TF-IDF and scaling
- Comparison of 6-emotion and 4-emotion classifications

## Setup
1. Install dependencies: `pip install -r requirements.txt`
2. Place your data files in the `data/` directory (e.g., `spotify_dataset_withemotion.csv` and two additional datasets)
3. Run the notebook in `notebooks/MoodSense_Analysis.ipynb`

## Data
- Original dataset: `data/spotify_dataset_withemotion.csv`
- Additional: data/spotify_millsongdata.csv
- Additional: data/Spotify_Tracks_Dataset.csv

## Model
Uses LinearSVC with balanced classes for emotion classification.

## Future Improvements
- Integrate the two new data files to enhance features or training data
- Experiment with other ML models (e.g., Random Forest, XGBoost)
- Hyperparameter tuning
- Cross-validation