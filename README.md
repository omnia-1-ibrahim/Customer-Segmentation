# 🛍️ Customer Segmentation using K-Means & DBSCAN

This project is part of the **Elevvo Internship - Task 2** and focuses on customer segmentation using unsupervised machine learning techniques.  
By grouping customers into meaningful clusters, businesses can target them with more personalized marketing strategies.

---

## 📂 Dataset

- **Source:** Mall Customers Dataset  
- **Features used:**
  - `CustomerID`
  - `Gender`
  - `Age`
  - `Annual Income (k$)`
  - `Spending Score (1-100)`

---

## ⚙️ Tools & Libraries

- **Python** (3.x)
- **Pandas** — Data manipulation
- **NumPy** — Numerical operations
- **Matplotlib & Seaborn** — Data visualization
- **Scikit-learn** — Clustering (KMeans & DBSCAN), scaling, and metrics

---

## 🧠 Project Workflow

1. **Data Preprocessing**
   - Checked for missing values
   - Scaled features using `StandardScaler`

2. **Exploratory Data Analysis (EDA)**
   - Visualized distributions of income, spending score, and age
   - Analyzed relationships between features

3. **K-Means Clustering**
   - Used the **Elbow Method** and **Silhouette Score** to determine optimal number of clusters
   - Created visualizations for customer segments

4. **DBSCAN Clustering**
   - Implemented **automatic parameter tuning** over a range of `eps` values
   - Selected the best model based on silhouette score
   - Identified noise points and visualized results

5. **Cluster Analysis**
   - Generated summary statistics for each cluster
   - Compared results between KMeans and DBSCAN

---

## 📊 Results

- **K-Means** found clear and balanced customer segments
- **DBSCAN** automatically tuned for best `eps`, detected clusters and noise points
- Insights:
  - High-income & high-spending customers form a distinct group
  - Low-spending clusters have potential for targeted promotions
---

## 🚀 How to Run
# Run the notebook
jupyter notebook Customer_Segmentation.ipynb
