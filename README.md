# K-Means Clustering Mini Project

A complete K-Means clustering notebook built on a custom customer segmentation dataset (`customer_segments.csv`), following every phase and step of the mini-project guide.

## Files

- `k_means_clustering.ipynb` — Full Jupyter notebook 
- `customer_segments.csv` — 160-row retail customer dataset (`CustomerID`, `Region`, `Membership_Tier`, `Annual_Income_k`, `Spending_Score`)
- `graphs/` — Pre-generated high-resolution PNG charts from `customer_segments.csv`:
  - `1_raw_scatter_plot.png` — Raw `Annual_Income_k` vs. `Spending_Score` scatter plot (Step 2)
  - `2_elbow_method_sse.png` — Elbow Method SSE (`km.inertia_`) across `k = 1..10` (Step 4)
  - `3_kmeans_clusters_k4.png` — Final `k = 4` clusters with centroids and legend (Step 7)
  - `4_silhouette_score_comparison.png` — Silhouette Score comparison across `k = 2..10` (Bonus)

## How to Run

1. Open `k_means_clustering.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab (upload `customer_segments.csv` alongside the notebook).
2. Ensure the following Python packages are installed:
   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```
3. Run all cells from top to bottom.
