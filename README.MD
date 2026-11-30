# Predicting Song Genre

## Aim

Develop a KNN (K-Nearest Neighbours) classification model to predict
whether a song belongs to the Rock genre based on its audio features.

## Dataset

The dataset was obtained from [Spotify](https://www.spotify.com).

It contains 1,000 records with 11 features and one target variable.

### Features

- popularity
- acousticness
- danceability
- duration_ms
- energy
- instrumentalness
- liveness
- loudness
- speechiness
- tempo
- valence

### Target Variable

- genre

## Technologies

- Python 3.11
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Environment Setup

Create and activate a dedicated Conda environment:

```bash
conda create -n song-genre python=3.11 -y
conda activate song-genre
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

1. Open the project in VS Code.
2. Open the Jupyter notebook.
3. Select the `song-genre` kernel.
4. Run all notebook cells.

## Model Performance

The KNN classifier was optimised using five-fold cross-validation
and GridSearchCV.

### Best Hyperparameters

- Number of neighbours: 9
- Distance metric: Cosine

### Results

- Cross-validation accuracy: 80.86%
- Training accuracy: 86.14%
- Test accuracy: 84.67%

### Test Classification Report

| Class    | Precision | Recall | F1-score | Support |
|----------|-----------|--------|----------|---------|
| Not Rock | 0.88      | 0.81   | 0.84     | 150     |
| Rock     | 0.82      | 0.89   | 0.85     | 150     |

The model correctly classified 254 out of 300 unseen songs,
demonstrating good generalisation with limited evidence of overfitting.

### Confusion Matrix

<p align="center">
  <img src="images/confusion_matrix.png" alt="Confusion Matrix" width="450">
</p>