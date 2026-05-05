# 🚀 Customer Segmentation using RFM & Machine Learning

## 📌 Overview

Most businesses treat all customers the same — which leads to wasted marketing budget and missed revenue opportunities.

In this project, I built an end-to-end **customer segmentation pipeline** that transforms raw transaction data into actionable business strategies.

---

## 🎯 Business Objective

Segment customers into meaningful groups to:

* Improve retention
* Increase revenue through targeted upselling
* Reduce wasted marketing spend

---

## 🔍 Approach

### 1. Data Preparation

* Cleaned 500K+ transactions (removed cancellations & invalid entries)
* Engineered RFM features:

  * Recency
  * Frequency
  * Monetary
* Added:

  * Average Order Value
  * Customer Tenure

---

### 2. Feature Processing

* Applied `log1p` transformation to handle skewed data
* Standardized features using `StandardScaler`

---

### 3. Modeling

* Applied KMeans clustering
* Selected optimal clusters using:

  * Elbow Method
  * Silhouette Score
  * Davies-Bouldin Index
  * Calinski-Harabasz Score

---

### 4. Validation

* Stability tested using Adjusted Rand Index (ARI) across 20 runs
  👉 Result: ARI ≈ 1.0 → highly stable and reproducible clusters

---

### 5. Model Comparison

* Compared:

  * KMeans
  * Agglomerative Clustering
  * DBSCAN
    👉 KMeans provided the best balance of interpretability and performance

---

## 📊 Key Insights

* **Champions**: Small group, drives majority of revenue → needs retention strategy
* **Loyal Customers**: High frequency → strong upsell potential
* **Promising Customers**: Early-stage → needs onboarding journeys
* **At-Risk Customers**: Low activity → low-cost reactivation campaigns

---

## 💼 Business Impact

This project enables:

* Targeted marketing instead of mass campaigns
* Increased ROI from customer segmentation
* Data-driven decision making

---

## 🛠️ Tech Stack

Python · Pandas · NumPy · Scikit-learn · Plotly · Matplotlib

---

## 📁 Outputs

* Customer segments dataset
* Segment-level KPIs
* Model evaluation metrics
* Stability analysis

---

## 🔗 Project Links

* GitHub: [https://github.com/saad-dabour]
* LinkedIn: [https://www.linkedin.com/in/saad1333]

---

## 👨‍💻 About Me

Aspiring Data Scientist passionate about solving real-world business problems using data.

Currently focused on:

* Machine Learning
* Data Analysis
* Business-driven analytics

---
## 📸 Sample Visualizations

### 📊 Customer Segmentation (Clustering)
![Customer Segmentation Scatter Plot](images/scatter.png)

### 💰 Customer Segments Distribution
![Customer Segments](images/segments.png)

### 🔥 RFM Segment Heatmap
![RFM Heatmap](images/Heatmap.png)

### 🌐 3D Customer Distribution (Optional)
![3D Plot](images/rfm_3d_plot.png)