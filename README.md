# Netflix TV Show Catalogue Clustering

## Project Overview

This project uses Unsupervised Machine Learning to group TV shows from a Netflix catalogue based on their numerical characteristics.

The main objective is to identify similarities between TV shows and organise them into meaningful groups using KMeans and Hierarchical Clustering.

## Project Objectives

- Prepare and clean the Netflix dataset.
- Extract numerical features from TV show information.
- Apply feature scaling using StandardScaler.
- Find the suitable number of clusters using the Elbow Method.
- Perform KMeans clustering.
- Perform Hierarchical Clustering using Ward linkage.
- Compare both clustering methods.
- Analyse the effect of removing the country-count feature.

## Dataset

**Dataset:** `netflix_titles.csv`

- Total records: 7,787
- Total TV Shows: 2,410
- TV Shows retained after cleaning: 2,408

Two TV shows with missing maturity ratings were removed.

## Features Used

Five numerical features were used for clustering:

| Feature | Description |
|---|---|
| seasons | Number of seasons |
| release_year | Release year |
| maturity | Numerical maturity category |
| n_genres | Number of listed genres |
| n_countries | Number of production countries |

Genre tags were not used for clustering. The Kids' TV tag was used only after clustering to help interpret the groups.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Google Colab

## Machine Learning Methods

### 1. KMeans Clustering

The Elbow Method was used to compare different cluster counts. Six clusters were selected.

Final KMeans group sizes:

`[1059, 592, 511, 137, 66, 43]`

### 2. Hierarchical Clustering

Ward linkage was used to perform hierarchical clustering.

- Sample size for dendrogram: 40 TV Shows
- Last join height: 9.38
- Number of clusters: 6

Final hierarchical group sizes:

`[1167, 585, 424, 140, 65, 27]`

### 3. Feature Comparison

KMeans was repeated after removing the `n_countries` feature.

Group sizes without country count:

`[602, 594, 536, 487, 133, 56]`

This comparison showed that the country-count feature influences how TV shows are grouped.

## Key Findings

- The dataset contained 2,410 TV Shows.
- A total of 2,408 shows were retained for clustering.
- Six clusters were selected using the Elbow Method.
- Group 2 had 67.1% Kids' TV tags.
- Group 3 had an average of 6.7 seasons.
- Group 4 had an average of 3.5 production countries.
- KMeans and Hierarchical Clustering showed both similarities and differences.

## How to Run the Project

1. Open the notebook in Google Colab.
2. Upload `netflix_titles.csv` when prompted.
3. Run all cells from top to bottom.
4. Review the clustering outputs, elbow graph and dendrogram.

## Project Output

The notebook includes:

- Data cleaning and feature engineering
- Unscaled and scaled feature analysis
- Elbow Method visualisation
- KMeans clustering and group profiles
- Hierarchical clustering and dendrogram
- Comparison of clustering methods
- Feature impact analysis
- Final result dictionaries

## Conclusion

This project demonstrates how Unsupervised Machine Learning can identify patterns and similarities in a streaming catalogue.

KMeans and Hierarchical Clustering produced useful groups based on the selected numerical features. The comparison also demonstrated how feature selection can influence clustering results.
**Project Type:** Unsupervised Machine Learning  
**Environment:** Google Colab  
**Language:** Python
