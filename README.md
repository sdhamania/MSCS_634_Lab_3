# MSCS 634 — Lab 3: K-Means and K-Medoids Clustering

## Purpose

This lab applies **K-Means** and **K-Medoids** clustering to scikit-learn’s Wine dataset (3 classes, 13 chemical features). Features are standardized with z-score normalization, both algorithms are run with \(k = 3\), and cluster quality is assessed with the **Silhouette Score** and **Adjusted Rand Index (ARI)**. Results are compared visually in a 2D PCA projection with centroids/medoids marked.

## Key Insights

- **K-Means** produced better-defined clusters on this data: higher Silhouette Score (~0.285) and much higher ARI (~0.898) versus K-Medoids (~0.268 silhouette, ~0.741 ARI).
- Both methods recover three groups in PCA space, but centers differ: K-Means uses mean **centroids**; K-Medoids uses actual sample **medoids**, which can shift assignments near class boundaries.
- **Preference:** K-Means is a strong default for roughly spherical, scaled continuous data (as here). Prefer K-Medoids when robustness to outliers, interpretable real-sample centers, or non-Euclidean distances matter.

## Challenges and Decisions

- **Standardization:** Features were z-score scaled before clustering so large-magnitude variables (e.g., proline) do not dominate Euclidean distance.
- **K-Medoids library:** Used `sklearn_extra.cluster.KMedoids` with PAM (`method="pam"`) and `random_state=42` for reproducibility.
- **Visualization:** Because the data are 13-dimensional, clusters are plotted after PCA to 2 components; centroids/medoids are projected into the same PCA space for overlay.
- **Evaluation:** Silhouette measures internal cluster cohesion/separation; ARI compares cluster labels to the true wine classes (external validation).

## Files

| File | Description |
|------|-------------|
| `MSCS_634_Lab_3_Clustering.ipynb` | Jupyter notebook with prep, clustering, metrics, plots, and discussion |
| `README.md` | Lab summary and insights |

## How to Run

```bash
pip install scikit-learn scikit-learn-extra matplotlib pandas jupyter
jupyter notebook MSCS_634_Lab_3_Clustering.ipynb
```
