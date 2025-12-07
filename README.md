# MSCS_634_ProjectDeliverable_3
# Clustering Analysis Using K-Means and K-Medoids on the Wine Dataset

## Purpose
This lab investigates clustering techniques using the Wine Dataset from `sklearn`. The goal was to apply and compare two clustering algorithms—**K-Means** and **K-Medoids**—to evaluate how effectively they group wine samples based on their chemical attributes. Performance was assessed using the **Silhouette Score** and **Adjusted Rand Index (ARI)** to determine which method produced more meaningful and accurate clusters. Visualizations were also generated to compare the shapes and distribution of clusters produced by each algorithm.

## Key Insights
- **K-Means** formed more coherent and well-separated clusters compared to **K-Medoids**.  
  - Silhouette Score: K-Means (0.28) > K-Medoids (0.27)  
  - Adjusted Rand Index: K-Means (0.90) > K-Medoids (0.74)  
  This shows that K-Means aligned more closely with the actual wine classes.

- K-Means performed better because the dataset contains compact and distinguishable clusters. **K-Medoids**, while more robust to outliers, struggled to capture clear boundaries in this case.

- PCA visualizations revealed that **K-Means** produced spherical clusters, whereas **K-Medoids** generated more irregular shapes.

## Challenges and Decisions
- **Data Scaling**: Standardizing features with **z-score normalization** was essential so each attribute contributed equally during clustering.

- **Initial Medoid Selection**: Choosing starting medoids for K-Medoids was challenging. We selected them manually, but more advanced initialization techniques could improve clustering performance.

- **Cluster Evaluation**: Determining cluster quality required both metrics and visualization.  
  - Quantitative: Silhouette Score and ARI provided objective comparisons.  
  - Qualitative: PCA plots helped visually assess cluster separation and structure.

