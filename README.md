# Customer Segmentation with RFM & K-Means

Customer segmentation analysis on an online retail dataset using RFM (Recency, Frequency, Monetary) modeling and K-Means clustering.

## What this project does

- Calculates RFM metrics for each customer from raw transaction data
- Removes outliers to prevent skewed clustering results
- Scales features and determines the optimal number of clusters using the Elbow Method and Silhouette Score
- Applies K-Means clustering (k=4) to group customers into segments
- Names each segment based on its behavior profile: **Loyal**, **High-Value**, **Churn-Risk**, and **New**
- Visualizes the clusters using PCA for dimensionality reduction

## Results

| Segment | Customers | Avg. Recency | Avg. Frequency | Avg. Monetary |
|---|---|---|---|---|
| New | 2,451 | 14 days | 48 | £762 |
| Churn-Risk | 1,043 | 252 days | 26 | £394 |
| Loyal | 689 | 28 days | 205 | £3,292 |
| High-Value | 145 | 13 days | 505 | £8,754 |

## Tools used

- Python (pandas, scikit-learn, matplotlib)
- Jupyter Notebook
- Power BI (for dashboard visualization)

## Files

- `ret2.ipynb` — full analysis notebook
- `rfm_clusters.csv` — final segmented customer data

## How to run

1. Place the `Onlineretail.xlsx` dataset in the same folder as the notebook
2. Run all cells in `ret2.ipynb` from top to bottom
3. The notebook will export `rfm_clusters.csv` with the final segments
