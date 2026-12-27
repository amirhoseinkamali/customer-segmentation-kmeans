# Customer Segmentation with K-Means

A simple unsupervised learning project that groups customers into three clusters based on their purchasing behavior, using the K-Means algorithm.

## Overview

The notebook:

1. Loads customer data from `customer_data.xlsx`
2. Fits a K-Means model with 3 clusters
3. Assigns each customer to a cluster
4. Visualizes the clusters in a scatter plot (red, silver, gold)

Cluster numbers are arbitrary, so a color does not imply a customer rank. Check each cluster's averages before naming it.

## Data

Place `customer_data.xlsx` next to the notebook. The plot uses these columns:

| Column | Description |
| --- | --- |
| `orders_6m` | Number of orders in the last 6 months |
| `spend_6m_million_toman` | Spending in the last 6 months (million Toman) |

The model is fitted on **all columns** in the file, so they must all be numeric.

## Installation

```bash
pip install pandas scikit-learn matplotlib openpyxl notebook
```

## Usage

```bash
jupyter notebook K-means.ipynb
```

Then run the cells from top to bottom.

## Possible Improvements

- Scale features with `StandardScaler` before clustering
- Choose the number of clusters with the elbow method or silhouette score
- Set `random_state` for reproducible results
- Add axis labels and a legend to the plot

## Tech Stack

Python, pandas, scikit-learn, Matplotlib, Jupyter Notebook
