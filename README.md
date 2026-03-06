# CGV Review Insight Analysis

## Overview

This project analyzes translated CGV movie review data to identify audience response patterns using embedding-based semantic similarity features and clustering.

The goal is to understand how audiences discuss different movie elements such as story, actors, soundtrack, and directing, and to uncover interpretable clusters of review themes.

## Business Motivation

Audience reviews contain valuable signals about how viewers respond to movie content.
This project explores whether semantic patterns in review text can reveal meaningful audience segments and highlight which movie elements are emphasized most.

## Dataset

The dataset used in this project contains translated CGV movie reviews, including:

- `text_en`: translated review text
- `channel`: review source or platform
- semantic similarity features derived from embeddings

Due to data usage restrictions, the original dataset is not included in this repository.

## Methodology

The analysis pipeline includes:

1. Cleaning translated review text
2. Generating semantic similarity features using anchor-based embeddings
3. Clustering review patterns using KMeans
4. Selecting the number of clusters using silhouette analysis
5. Visualizing clusters with PCA
6. Interpreting cluster-level semantic emphasis
7. Comparing semantic patterns across review channels

## Key Techniques

- Text embeddings
- Cosine similarity
- KMeans clustering
- Silhouette score
- PCA visualization

## Key Findings

- Reviews can be grouped into interpretable clusters based on semantic emphasis.
- Some clusters place stronger emphasis on narrative elements, while others focus more on actors or soundtrack.
- Channel-level comparison suggests differences in how audiences discuss films across platforms.

## Insights
- Re-released films with stronger performance tended to be longer, higher-quality legacy titles with more durable fandom signals.
- Channel-level review patterns also differed meaningfully: Instagram leaned more visual and immediately stimulating, YouTube emphasized explanatory discussion around OST, directing, and actors, and WatchaPedia focused more on actors, story, and theme-driven appreciation.

## Tools

- Python
- pandas
- scikit-learn
- transformers
- matplotlib
- plotly

## Repository Structure

```text
cgv-review-insight-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── data_description.md
├── notebooks/
│   └── cgv_review_clustering_analysis.ipynb
└── outputs/

