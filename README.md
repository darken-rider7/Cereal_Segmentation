# Cereal Segmentation using Unsupervised Learning

## Overview

This project performs **nutritional segmentation of 74 cereals** using unsupervised machine learning. The goal is to discover natural groups of cereals based on their nutritional characteristics rather than using predefined labels.

The project compares **K-Means, Hierarchical Clustering, and DBSCAN**, evaluates their quality and stability, and selects the most suitable segmentation model.

---

## Dataset

The dataset contains **74 cereals × 7 original columns**:

- Cereal Name
- Manufacturer
- Calories
- Protein
- Fat
- Sugars
- Vitamins and Minerals

The data is loaded using **Pandas** and checked for missing values, duplicates, data types, ranges, and impossible values.

---

## Project Pipeline

```text
CSV Dataset
    ↓
Data Quality Audit
    ↓
Data Cleaning
    ↓
KNN Imputation
    ↓
Feature Engineering
    ↓
Feature Scaling
    ↓
Train/Test Split
    ↓
Clustering Model Comparison
    ├── K-Means
    ├── Hierarchical Clustering
    └── DBSCAN
    ↓
Cluster Evaluation & Stability Testing
    ↓
Final K-Means Segmentation
    ↓
Cluster Profiling & Naming
    ↓
PCA Visualization
    ↓
Business Insights
```

---

## 1. Data Cleaning

An invalid sugar value of `-1` is treated as a missing value.

**KNN Imputation** is then used to estimate the missing sugar value from nutritionally similar cereals.

The cleaned dataset contains **74 cereals × 8 columns**, including the brand group.

---

## 2. Feature Engineering

Additional nutritional features are created:

- **Sugar_Cal_Pct** — percentage of calories contributed by sugar
- **Protein_Cal_Pct** — percentage of calories contributed by protein
- **Fat_Cal_Pct** — percentage of calories contributed by fat
- **Fortification** — categorizes vitamin/mineral fortification
- **Wellness_Index** — a manually designed 0–100 heuristic score based on protein, vitamins, sugar, fat, and calories

These features provide more meaningful nutritional information than raw values alone.

---

## 3. Feature Sets

Three feature representations are compared:

### A — Core 5
```text
Calories, Protein, Fat, Sugars, Vitamins
```

### B — Core + Sugar%
```text
Core features + Sugar_Cal_Pct
```

### C — Energy Shares
```text
Calories, Protein_Cal_Pct,
Fat_Cal_Pct, Sugar_Cal_Pct, Vitamins
```

---

## 4. Feature Scaling

Different features have different numerical ranges, so scaling is required because clustering is distance-based.

The project evaluates different scalers, including:

- StandardScaler
- RobustScaler
- MinMaxScaler

Scaling prevents large-range features from dominating distance calculations.

---

## 5. Clustering Algorithms

### K-Means
Groups cereals around **K centroids** by minimizing within-cluster distances.

Different values of `K` are tested, and multiple initializations are used to improve reliability.

### Hierarchical Clustering
Starts with individual cereals and repeatedly merges similar groups to build a hierarchy.

Different linkage methods such as Ward, Complete, Average, and Single are evaluated.

### DBSCAN
Groups dense regions of cereals and can identify **noise/outliers** without requiring a fixed number of clusters.

---

## 6. Model Evaluation

The clustering solutions are compared using:

| Metric | Meaning | Better |
|---|---|---|
| Silhouette Score | Cluster compactness + separation | Higher |
| Davies-Bouldin | Cluster similarity/overlap | Lower |
| Calinski-Harabasz | Between-cluster vs within-cluster separation | Higher |
| Adjusted Rand Index | Stability/agreement between clusterings | Higher |
| NMI | Similarity between clustering assignments | Higher |

Stability is also tested using repeated subsets of the data.

---

## 7. Final Segmentation

After comparing feature sets, scalers, cluster counts, algorithms, and stability, **K-Means** is selected as the final segmentation model.

The resulting mathematical clusters are profiled using their nutritional characteristics and given human-readable segment names such as:

- **Light & Lean**
- **Everyday Balanced**
- **Sweet Treats**
- **Fortified Powerhouse**

These are **interpretations of the discovered clusters**, not predefined labels.

---

## 8. Visualization

### PCA

**Principal Component Analysis (PCA)** reduces the multi-dimensional nutritional feature space to two dimensions so that the discovered clusters can be visualized.

### Silhouette Plot

Shows how well individual cereals fit within their assigned clusters.

### Dendrogram

Visualizes the hierarchical relationships between cereals.

---

## 9. Business Insights

The final segmentation can be used to analyze:

- Nutritional characteristics of cereal segments
- Manufacturer/brand distribution across segments
- Health-oriented vs sugary product groups
- Product portfolio positioning
- Potential market/product gaps

---

## 10. Output

The project generates:

```text
outputs/
├── cereal_segments.csv
└── kmeans_segmenter.joblib

figures/
└── generated visualization plots
```

`cereal_segments.csv` contains the final segment assignment and important nutritional/engineered features.

`kmeans_segmenter.joblib` stores the trained segmentation components for reuse.

---

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

## Key Concepts

**Unsupervised Learning • Clustering • K-Means • Hierarchical Clustering • DBSCAN • KNN Imputation • Feature Engineering • Feature Scaling • PCA • Silhouette Score • ARI • NMI • Cluster Profiling**