# Cricket Player Segmentation using K-Means Clustering

An unsupervised learning project that groups world-class cricketers into distinct clusters based on their career statistics, such as batting average and strike rate, to identify different playing styles.

## Overview

In professional sports, identifying player "types" is crucial for team strategy and recruitment. This project utilizes the K-Means Clustering algorithm to categorize legendary ODI cricketers. By analyzing the relationship between their Average (consistency) and Strike Rate (speed), we can mathematically segment players into groups like "High Impact Aggressors," "Consistent Anchors," and "Developing Talents."

## Dataset

- **Source:** International Cricket ODI dataset (`22_Cricket.csv`).
- **Key columns:**
  - `Player`: Name and country of the cricketer.
  - `Runs`: Total runs scored in career.
  - `Ave`: Career batting average (runs per dismissal).
  - `SR`: Batting strike rate (runs per 100 balls).
  - `100 / 50`: Number of centuries and half-centuries scored.
  - `Mat / Inns`: Total matches and innings played.

## Objectives

- Clean and preprocess sports data, including handling special characters (e.g., `*` for not-out scores).
- Standardize data using **StandardScaler** to ensure K-Means treats Average and Strike Rate with equal weight.
- Determine the optimal number of clusters using the **Elbow Method (Inertia)**.
- Implement the **K-Means Algorithm** to group players.
- Visualize and interpret the resulting clusters to assign meaningful labels to player groups.

## Methods and Analysis

The project follows a comprehensive unsupervised learning workflow:

- **Data Cleaning and Feature Engineering**
  - Extracting player names and countries into separate columns.
  - Converting career spans into a "Years Played" numeric feature.
  - Scaling features to a mean of 0 and standard deviation of 1.

- **Identifying Optimal Clusters**
  - **The Elbow Method:** Plotting the Sum of Squared Distances (Inertia) against the number of clusters ($k$).
  - **Choice of K:** Identifying the "elbow" point where adding more clusters provides diminishing returns in variance explanation.



- **Clustering and Interpretation**
  - Training the K-Means model with $k=4$.
  - Appending cluster labels to the original data for qualitative analysis.
  - **Cluster 0:** High Strike Rate/High Average (Legendary Batsmen).
  - **Cluster 1:** High Strike Rate/Low Average (Aggressive Lower Order).
  - **Cluster 2:** Low Strike Rate/Low Average (Struggling/Defensive).
  - **Cluster 3:** Low Strike Rate/High Average (Stable Anchors).

- **Visualization**
  - Using **Seaborn** to create scatter plots color-coded by cluster.
  - Plotting Centroids to see the "average" profile of each player type.



## Tech Stack

- **Language:** Python 3
- **Libraries:**
  - `pandas` and `numpy`: Data manipulation.
  - `seaborn` and `matplotlib`: Data visualization.
  - `scikit-learn`: Standardizing data and K-Means implementation.
- **Environment:** Jupyter / Google Colab

## How to Run

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/cricket-player-clustering.git
   cd cricket-player-clustering

2. *Create and activate a virtual environment (optional but recommended):*
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate

3. *Install dependencies:*
   pip install pandas numpy seaborn matplotlib scikit-learn

4. Ensure the dataset is present: Place 22_Cricket.csv in the root folder.

5. *Open the notebook:*
   jupyter notebook 22_KMeans_Clustering_Handson.ipynb
