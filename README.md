# Project 4: Unsupervised Image Clustering and Visualization

**BIA – Data Analytics and Artificial Intelligence Project** · Willis College
**Student:** Meryulis Zambrano

*Versión en español: [README_ES.md](README_ES.md)*

## Overview

> **Can K-Means clustering discover meaningful groups of similar handwritten digits without being told which digit each image represents?**

In Project 3, I used **supervised learning**: the models learned from examples where the correct answer (Buy, Sell or Hold) was already known. In this project, I use **unsupervised learning**. K-Means receives only the pixel values of handwritten digit images, with no labels, and has to discover groups of similar images on its own. The real digit labels are used only **after** clustering, to interpret what the algorithm found.

```
Images (pixels only) → K-Means → Clusters → Compare with actual digits → Interpret
```

## Repository Contents

| File | Description |
|---|---|
| `Project4_MeryulisZambrano.ipynb` | Main notebook (English): code, outputs, charts and answers |
| `Project4_MeryulisZambrano_ES.ipynb` | Spanish version of the notebook |
| `Project4_MeryulisZambrano.pdf` | Report summarizing the methodology, results, visualizations, and conclusions in English and Spanish |
| `README.md` / `README_ES.md` | This file (English and Spanish) |

## Data

- **MNIST** handwritten digits: 70,000 grayscale images of the digits 0–9, each 28 × 28 pixels (784 features).
- Loaded directly with Scikit-learn's `fetch_openml("mnist_784")`. No manual download is needed.
- Source: [MNIST 784 on OpenML](https://www.openml.org/d/554)

## Methodology

### 1. Explore and prepare the images
- Checked the size, data type and pixel range (0–255) of the data
- Displayed sample images, including 10 examples of each digit, to see how differently people write
- Checked the distribution of digits and pixel values
- **Normalized** the pixels to the 0–1 range

### 2. K-Means clustering
- Used a random sample of **10,000 images** with a fixed seed (`random_state=42`)
- **Elbow method:** compared K = 5, 10 and 15 (as required) and every K from 2 to 15, with the **silhouette score** as an additional check
- Trained the final model with **K = 10** and checked the cluster sizes

### 3. Understand the clusters
- Displayed the **centroids** (the average image of each cluster)
- Displayed 10 random images from each cluster

### 4. Compare with the actual digits
- **Cross-table** and **heatmap** of clusters vs. real digits
- **Purity** of each cluster: the percentage of images that belong to its main digit

### 5. Visualization
- **PCA** to reduce the 784 features to 2 dimensions, coloured by cluster and, for comparison, by real digit
- **t-SNE** (optional extension) on 3,000 images, compared with PCA

### 6. Predict new images
- Assigned images **not used for training** to the existing clusters
- Validated the clusters on **5,000 new images**

## Key Findings

- **K = 10:** the elbow curve decreases smoothly, but the gain shrinks after K = 10 (−42,185 inertia from K = 5 to 10, only −24,818 from 10 to 15). Silhouette scores are very low for every K (0.05–0.09), so the groups overlap a lot.
- **Clear clusters:** five clusters are dominated by one digit: zeros (89% and 82%), twos (88%), sixes (84%) and ones (71%).
- **Writing styles:** K-Means split the **0** (slanted vs. round) and the **1** (straight vs. slanted) into two clusters each.
- **Confused digits:** **4, 7 and 9** were mixed in two clusters (one is 34% nines and 34% fours), and **3, 5 and 8** in two others. The **4 and 5 have no cluster of their own**.
- **Overall purity:** **59.1%** of the images belong to the main digit of their cluster, and **58.2%** on 5,000 new images, so the clusters generalize well.
- **Visualization:** PCA keeps only **16.9%** of the information and shows strong overlap; **t-SNE** separates the clusters into clear islands.

## Limitations
- K-Means compares images **pixel by pixel**, so it does not recognize shapes: the same digit written with a different slant or position can look very different to it.
- The number of clusters **must be chosen in advance**, and the elbow is not always clear.
- It assumes round clusters of similar size, while groups of handwritten digits can have irregular shapes.
- Clusters have no names: interpreting them was possible only because the labels were available afterwards.

## Supervised vs. Unsupervised

| | Project 3 (supervised) | Project 4 (unsupervised) |
|---|---|---|
| Target variable | Yes: Buy, Sell or Hold | No: labels are not used for training |
| Goal | Predict a known answer | Discover groups of similar images |
| Models | Logistic Regression, Random Forest, SVM | K-Means |
| Output | A predicted class | A cluster number that must be interpreted |

## Tools
Python · NumPy · Pandas · Matplotlib · scikit-learn (KMeans, PCA, t-SNE) · Google Colab · GitHub

## How to Run
1. Open the notebook in Google Colab.
2. Run all cells (**Runtime → Run all**). The dataset is downloaded automatically. The elbow method and t-SNE take a few minutes.

---
*AI tools (Claude) were used to support code development, code review, visualizations and report writing.*
