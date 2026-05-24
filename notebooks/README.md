# Customer Segmentation using K-Means Clustering and PCA

## Project Overview

This project applies unsupervised learning techniques to identify customer groups based on annual income and spending behavior.

## Dataset Information

The dataset contains customer information including:
- Gender
- Age
- Annual Income
- Spending Score

## Topics Covered

- K-Means Clustering
- PCA (Principal Component Analysis)
- Dimensionality Reduction
- Clustering Evaluation
- Customer Segmentation

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load and explore dataset
2. Scale numerical features
3. Apply the Elbow Method
4. Train K-Means clustering model
5. Visualize customer segments
6. Apply PCA for dimensionality reduction
7. Evaluate clusters using Silhouette Score

## Clustering Evaluation

The project used:
- WCSS (Within-Cluster Sum of Squares)
- Silhouette Score

to evaluate clustering quality and cluster separation.

## Why This Model Works

K-Means clustering works effectively because customer spending behavior naturally forms groups with similar characteristics.

Feature scaling improved clustering quality by preventing larger numerical values from dominating distance calculations.

PCA simplified visualization and helped reveal hidden patterns within the data.

Overall, the project demonstrated how unsupervised learning can identify meaningful customer segments without requiring labeled outputs.

## Results

The model successfully identified distinct customer groups and visualized them using clustering and dimensionality reduction techniques.

## Future Improvements

- Experiment with DBSCAN clustering
- Try hierarchical clustering
- Use additional customer features
- Improve visualization techniques