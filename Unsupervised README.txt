---

# USArrests Dataset Analysis and Clustering

This project performs exploratory data analysis (EDA), Principal Component Analysis (PCA), and clustering (KMeans and Hierarchical) on the classic USArrests dataset. The goal is to uncover underlying patterns in violent crime statistics across U.S. states in 1973.

---

## 📊 Dataset Overview

* Source: Built-in R `USArrests` dataset
* Each row = 1 U.S. state
* Features (per 100,000 residents):

  * Murder
  * Assault
  * UrbanPop – % living in urban areas
  * Rape

---

## 📁 Project Structure

| File                        | Description                                             |
| --------------------------- | ------------------------------------------------------- |
| `USarrests.csv`             | Input dataset                                           |
| `US_arrests_analysis.ipynb` | Notebook for full analysis pipeline                     |
| `plots`                     | Folder containing all saved visualisations (JPG format) |
| `Unsupervised README.txt`   | This readme document                                    |
| `Capstone Project -         | Analysis report on the USarrests dataset                |
| Unsupervised Learning`      |                                                         |

---

## 🧭 Workflow Summary

### ✅ 1. Data Loading & Cleaning

* Loaded CSV with state names as index
* Verified all data is numeric and contains no missing values

### 📈 2. EDA (Exploratory Data Analysis)

* Descriptive statistics (`mean`, `std`, `min`, `max`)
* Histograms of each variable
* Correlation heatmap

### 🧮 3. PCA (Principal Component Analysis)

* Unstandardized PCA showed dominance of high-variance features (e.g., Assault)
* Standardized PCA gave balanced component contributions
* Biplots visualized variance directions for each component
* Scree and cumulative variance plots showed:

  * 2 components explain ~87% of variance
  * 3 components explain ~96% of variance

### 📉 4. Clustering

#### a. K-Means Clustering

* Applied on 2D PCA-transformed data
* Tested `k = 2` to `5`, picked `k = 2` using silhouette scores
* Cluster centroids plotted and annotated by state
* Achieved a silhouette score of ~0.48

#### b. Hierarchical Clustering

* Compared `single`, `average`, and `complete` linkage
* Complete linkage chosen for best separation
* Dendrograms show strong visual clustering for `k = 2`

---

## 🔍 Key Findings

* High correlations between:

  * Murder & Assault (0.80)
  * Assault & Rape (0.67)

* UrbanPop had weak correlation with violent crimes
* Standardization is critical before PCA for balanced feature influence
* K-Means and Hierarchical Clustering gave near-identical groupings — indicating robustness
* PCA + Clustering revealed distinct state-level groupings by crime profile

---

## 📸 Visualisations

Saved to the `/plots/` folder:

| Plot Name                           | Description                             |
| ----------------------------------- | --------------------------------------- |
| `Histograms.jpg`                    | Distribution of each variable           |
| `Corr_analysis.jpg`                 | Correlation heatmap                     |
| `Biplot_Unstd.jpg`                  | PCA biplot (unstandardized data)        |
| `Biplot_Std.jpg`                    | PCA biplot (standardized data)          |
| `cumulative_explained_variance.jpg` | Cumulative variance from PCA            |
| `Scree.jpg`                         | Scree plot for PCA components           |
| `K-Means plot.jpg`                  | K-means clustering with PCA             |
| `Hierarch_method_choice.jpg`        | Dendrograms (single, average, complete) |
| `Complete_linkage.jpg`              | Final dendrogram using complete linkage |

---

## 🧪 Requirements

Install Python libraries via:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

---

## ▶️ How to Run

1. Download or clone this repository
2. Ensure `USarrests.csv` is in the same directory
3. Open and run `us_arrests_analysis.ipynb` in Jupyter or VS Code

---
